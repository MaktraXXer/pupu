USE [ALM_TEST];
GO
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;
GO

/*
    Отчёт MASS за календарные месяцы. Функции Weekly_PQ остаются без изменений.
    Выполните весь файл в SSMS для установки и первого расчёта.
    Для повторных запусков достаточно последнего SELECT.

    @FirstMonth       Первый отчётный месяц. Дата приводится к первому числу.
    @BalanceDate      Последний срез включительно. Указанная дата используется без лага.
                      NULL выбирает последний имеющийся срез по рублёвым вкладам ФЛ
                      не позже даты запуска минус 2 дня, как в недельном отчёте.
    @MergePnsMpl      1 включает ПНС и МПЛ в базовую ставку, 0 выводит их отдельно.
    @Promo15From      Дата начала отдельной логики для промо 15% на 45–70 дней.
    @ClientBatchSize  Число клиентов за один проход по истории остатков.

    Открытия берутся с конечного среза месяца по DT_OPEN внутри периода.
    Закрытия берутся с предыдущего конца месяца. Плановые и досрочные
    включены в общую строку без повторения. Доля закрытий равна NULL.
    Вклады, открытые и закрытые между срезами, в этот отчёт не попадают.
    При полном отсутствии одного из срезов соответствующий месяц пропускается.
    Наличие среза не гарантирует, что в источнике уже загрузили все ставки.

    SegmentVolume в млрд руб. SegmentSharePct и ClientRate в долях единицы.
    WeightedTerm в днях по тем же группам сроков, что в Weekly_PQ.
*/
CREATE OR ALTER FUNCTION [reports].[fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ]
(
      @FirstMonth      date = '20260101'
    , @BalanceDate     date = NULL
    , @MergePnsMpl     bit  = 1
    , @Promo15From     date = '20261001'
    , @ClientBatchSize int  = 3000
)
RETURNS @M_Result TABLE
(
      MonthStart date
    , MonthEnd date
    , Segment nvarchar(100)
    , SegmentVolume decimal(18,6)
    , SegmentSharePct decimal(18,4)
    , ClientRate decimal(9,6)
    , WeightedTerm decimal(12,2)
)
AS
BEGIN

    IF @FirstMonth IS NULL OR @FirstMonth < '00010201'
       OR @BalanceDate = '99991231'
       OR @MergePnsMpl IS NULL OR @Promo15From IS NULL
       OR @ClientBatchSize IS NULL OR @ClientBatchSize <= 0
        RETURN;

    DECLARE @RangeStart date = DATEFROMPARTS(YEAR(@FirstMonth),MONTH(@FirstMonth),1);
    DECLARE @RangeEnd date = @BalanceDate;
    DECLARE @AutoLimit date = DATEADD(day,-2,CAST(GETDATE() AS date));

    IF @RangeEnd IS NULL
    BEGIN
        IF @AutoLimit < @RangeStart RETURN;
        -- Обычно достаточно найти первую строку за известную дату.
        IF EXISTS
        (
            SELECT 1
            FROM ALM.ALM.vw_balance_rest_all v
            WHERE v.DT_REP=@AutoLimit
              AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
              AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
        )
            SET @RangeEnd=@AutoLimit;
        ELSE
        BEGIN
            SELECT TOP (1) @RangeEnd=CAST(v.DT_REP AS date)
            FROM ALM.ALM.vw_balance_rest_all v
            WHERE v.DT_REP>=@RangeStart AND v.DT_REP<@AutoLimit
              AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
              AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
            ORDER BY v.DT_REP DESC
            OPTION (MAXDOP 1, RECOMPILE);
        END;
    END;
    IF @RangeEnd IS NULL OR @RangeEnd < @RangeStart RETURN;

    /* 1. Месяц с номером 1 самый свежий. Для него допустим неполный период.
       Каждый более ранний месяц заканчивается в последний календарный день. */
    DECLARE @Months int = DATEDIFF(month,@RangeStart,@RangeEnd)+1;
    DECLARE @DateTo date = @RangeEnd;
    DECLARE @DateFrom date = DATEFROMPARTS(YEAR(@DateTo),MONTH(@DateTo),1);
    DECLARE @BaseDate date, @MonthNo int = 1, @BatchNo int, @BatchCount int;

    DECLARE @M_Periods TABLE
    (
        MonthNo int NOT NULL PRIMARY KEY,
        StartDt date NOT NULL, EndDt date NOT NULL, BaseDt date NOT NULL,
        HasBoth bit NOT NULL
    );
    WHILE @MonthNo<=@Months
    BEGIN
        SET @BaseDate = DATEADD(day,-1,@DateFrom);
        INSERT INTO @M_Periods (MonthNo,StartDt,EndDt,BaseDt,HasBoth)
        VALUES (@MonthNo,@DateFrom,@DateTo,@BaseDate,1);
        SET @DateTo = @BaseDate;
        SET @DateFrom = DATEADD(month,-1,@DateFrom);
        SET @MonthNo += 1;
    END;

    /* 2. Чтобы договор закрылся досрочно, в LIQUIDITY обязательно должна быть
       дата закрытия внутри периода. Эта выборка только сокращает круг поиска.
       После сверки баланса проверяем все даты договора, в том числе вне диапазона. */
    DECLARE @M_CloseKeys TABLE
    (
        MonthNo int NOT NULL, CLI_ID decimal(19,0) NOT NULL, CON_ID decimal(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (MonthNo,CLI_ID,CON_ID),
        UNIQUE NONCLUSTERED (CLI_ID,CON_ID)
    );

    ;WITH close_dates AS
    (
        SELECT h.CLI_ID,h.CON_ID,MIN(CAST(h.DT_CLOSE AS date)) AS close_dt
        FROM LIQUIDITY.liq.DepositContract_all h
        WHERE h.cli_short_name=N'ФЛ' AND h.cur='RUR'
          AND h.DT_CLOSE >= @RangeStart AND h.DT_CLOSE < DATEADD(day,1,@RangeEnd)
          AND h.CLI_ID IS NOT NULL AND h.CON_ID IS NOT NULL
        GROUP BY h.CLI_ID,h.CON_ID
        HAVING MIN(CAST(h.DT_CLOSE AS date)) = MAX(CAST(h.DT_CLOSE AS date))
    )
    INSERT INTO @M_CloseKeys (MonthNo,CLI_ID,CON_ID)
    SELECT DATEDIFF(month,h.close_dt,@RangeEnd)+1,h.CLI_ID,h.CON_ID
    FROM close_dates h
    OPTION (MAXDOP 1, RECOMPILE);


    /* 3. Для N месяцев нужен N + 1 срез. Каждый срез читаем для расчёта один раз.
       Конец прошлого месяца одновременно даёт остатки для текущих закрытий.
       На конец месяца для потенциальной досрочки проверяем наличие договора
       в любом сегменте, в том числе при изменении ставки. */
    DECLARE @M_Cut TABLE
    (
        open_month int, exit_month int, present_month int,
        CON_ID decimal(19,0), CLI_ID decimal(19,0), OUT_RUB decimal(20,2),
        rate_con decimal(18,10), termdays decimal(18,0), exit_bucket decimal(18,0),
        dt_open date, dt_close_plan date, is_planned tinyint,
        PROD_NAME_res nvarchar(300) COLLATE Cyrillic_General_CI_AS,
        conv nvarchar(100) COLLATE Cyrillic_General_CI_AS,
        is_advance tinyint, is_mp tinyint, special_2m tinyint
    );
    DECLARE @ShotNo int = 1, @Shot date, @StartOpen date, @StartExit date, @EndExit date;

    WHILE @ShotNo <= @Months + 1
    BEGIN
        SET @StartOpen = (SELECT StartDt FROM @M_Periods WHERE MonthNo=@ShotNo);
        SET @StartExit = (SELECT StartDt FROM @M_Periods WHERE MonthNo=@ShotNo-1);
        SET @EndExit   = (SELECT EndDt   FROM @M_Periods WHERE MonthNo=@ShotNo-1);
        SET @Shot = CASE WHEN @ShotNo=1 THEN @RangeEnd ELSE DATEADD(day,-1,@StartExit) END;

        ;WITH mp_list AS
        (
            SELECT DISTINCT prod_name_res
            FROM (VALUES
                  (N'ДОМа надёжно')
                , (N'Всё в ДОМ')
                , (N'Надёжный')
                , (N'Надёжный VIP')
                , (N'Надёжный премиум')
                , (N'Надёжныйпромо')
                , (N'Надёжный промо')
                , (N'Надёжный старт')
                , (N'Надёжный T2')
                , (N'Надёжный Т2')
                , (N'Надёжный Мегафон')
                , (N'Надёжныйпрайм')
                , (N'Надёжный прайм')
                , (N'Надёжный процент')
                , (N'Надёжныйпроцент')
                , (N'Могучий')
            ) m(prod_name_res)
        ),
        active_keys AS
        (
            SELECT MonthNo,CLI_ID,CON_ID FROM @M_CloseKeys
            WHERE MonthNo BETWEEN @ShotNo-1 AND @ShotNo
        )
        INSERT INTO @M_Cut
        (
            open_month,exit_month,present_month,CON_ID,CLI_ID,OUT_RUB,rate_con,
            termdays,exit_bucket,dt_open,dt_close_plan,is_planned,
            PROD_NAME_res,conv,is_advance,is_mp,special_2m
        )
        SELECT q.open_month,q.exit_month,q.present_month,v.CON_ID,v.CLI_ID,
               CASE WHEN f.mass_ok=1 THEN v.OUT_RUB END,
               CASE WHEN f.mass_ok=1 THEN v.rate_con END,
               CASE WHEN q.open_month IS NOT NULL THEN v.termdays END,
               CASE WHEN q.exit_month IS NOT NULL THEN
                   CASE
                       WHEN v.termdays BETWEEN 26 AND 44 THEN 31
                       WHEN v.termdays BETWEEN 45 AND 70 THEN 61
                       WHEN v.termdays BETWEEN 85 AND 119 THEN 91
                       WHEN v.termdays BETWEEN 120 AND 140 THEN 124
                       WHEN v.termdays BETWEEN 141 AND 170 THEN 151
                       WHEN v.termdays BETWEEN 175 AND 200 THEN 181
                       WHEN v.termdays BETWEEN 201 AND 230 THEN 212
                       WHEN v.termdays BETWEEN 231 AND 250 THEN 243
                       WHEN v.termdays BETWEEN 251 AND 290 THEN 274
                       WHEN v.termdays BETWEEN 340 AND 405 THEN 365
                       WHEN v.termdays BETWEEN 540 AND 621 THEN 550
                       WHEN v.termdays BETWEEN 720 AND 763 THEN 750
                       WHEN v.termdays BETWEEN 1090 AND 1140 THEN 1100
                       WHEN v.termdays BETWEEN 1450 AND 1475 THEN 1460
                       WHEN v.termdays BETWEEN 1795 AND 1830 THEN 1825
                       ELSE v.termdays
                   END
               END,
               CASE WHEN q.open_month IS NOT NULL THEN CAST(v.dt_open AS date) END,
               CASE WHEN q.exit_month IS NOT NULL THEN CAST(v.DT_CLOSE_PLAN AS date) END,
               f.planned,
               CASE WHEN q.open_month IS NOT NULL THEN v.PROD_NAME_res END,
               CASE WHEN q.open_month IS NOT NULL THEN v.conv END,
               CASE WHEN v.PROD_ID=347 OR v.PROD_NAME_res=N'Российский Капитал VIP'
                       OR v.PROD_ID=3459 OR v.PROD_NAME_RES=N'Процент на старте'
                    THEN 1 ELSE 0 END,
               CASE WHEN mp.prod_name_res IS NOT NULL THEN 1 ELSE 0 END,
               CASE WHEN v.dt_open >= @Promo15From
                          AND v.termdays BETWEEN 45 AND 70
                          AND ISNULL(v.conv,'AT_THE_END')='AT_THE_END'
                          AND ABS(v.rate_con-0.1500)<=0.0005
                    THEN 1 ELSE 0 END
        FROM ALM.ALM.vw_balance_rest_all v
        LEFT JOIN active_keys k ON k.CLI_ID=v.CLI_ID AND k.CON_ID=v.CON_ID
        LEFT JOIN mp_list mp ON mp.prod_name_res=v.PROD_NAME_res
                            AND v.dt_open>=@StartOpen AND v.dt_open<DATEADD(day,1,@Shot)
        CROSS APPLY
        (
            SELECT CASE WHEN ISNULL(v.is_floatrate,0)=0
                         AND v.rate_con IS NOT NULL
                         AND v.termdays BETWEEN 28 AND 1830
                         AND (v.TSegmentName IS NULL OR v.TSegmentName<>N'ДЧБО')
                         AND (v.PROD_NAME_res IS NULL OR v.PROD_NAME_res NOT IN (
                             N'Классический', N'Привилегия', N'Достояние',
                             N'Достояние без опций', N'Достояние с пополнением и снятием',
                             N'Достояние (перем.ст.) без опций',
                             N'Достояние (перем.ст.) с пополнением и снятием'
                         )) THEN 1 ELSE 0 END AS mass_ok,
                   CASE WHEN v.DT_CLOSE>=@StartExit AND v.DT_CLOSE<DATEADD(day,1,@EndExit)
                        THEN 1 ELSE 0 END AS planned
        ) f
        CROSS APPLY
        (
            SELECT CASE WHEN f.mass_ok=1 AND v.dt_open>=@StartOpen
                              AND v.dt_open<DATEADD(day,1,@Shot)
                        THEN @ShotNo END AS open_month,
                   CASE WHEN f.mass_ok=1 AND (f.planned=1 OR k.MonthNo=@ShotNo-1)
                        THEN @ShotNo-1 END AS exit_month,
                   -- Переход в другой сегмент и изменение ставки не означают закрытие.
                   CASE WHEN k.MonthNo=@ShotNo THEN @ShotNo END AS present_month
        ) q
        WHERE v.DT_REP=@Shot
          AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
          AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
          AND (q.open_month IS NOT NULL OR q.exit_month IS NOT NULL OR q.present_month IS NOT NULL)
        OPTION (MAXDOP 1, RECOMPILE);

        -- Пустой отбор сделок возможен и при наличии баланса.
        -- Только в этом случае дополнительно проверяем существование самого среза.
        IF @@ROWCOUNT = 0
        BEGIN
            IF NOT EXISTS
            (
                SELECT 1
                FROM ALM.ALM.vw_balance_rest_all v
                WHERE v.DT_REP=@Shot
                  AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
                  AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
            )
            BEGIN
                UPDATE @M_Periods SET HasBoth=0 WHERE EndDt=@Shot OR BaseDt=@Shot;
            END;
        END;

        SET @ShotNo += 1;
    END;

    /* 4. Справочник плавающих проверяется только на нужных строках.
       Для признака присутствия на конец периода он не применяется. */
    DECLARE @M_Src TABLE
    (
        MonthNo int NOT NULL, is_advance int NOT NULL,
        CON_ID decimal(18,0),
        CLI_ID decimal(18,0),
        OUT_RUB decimal(20,2),
        PROD_NAME_res nvarchar(300) COLLATE Cyrillic_General_CI_AS,
        termdays decimal(18,0),
        rate_con decimal(18,10),
        conv nvarchar(100) COLLATE Cyrillic_General_CI_AS,
        dt_open date,
        is_mp int,
        special_2m int,
        INDEX IX_OpenMonth CLUSTERED (MonthNo,CON_ID)
    );
    DECLARE @M_ExitBase TABLE
    (
        MonthNo int NOT NULL, CLI_ID decimal(18,0), CON_ID decimal(18,0),
        OUT_RUB decimal(20,2), rate_con decimal(18,10), Bucket decimal(18,0),
        dt_close_plan date, is_planned int,
        INDEX IX_Exits CLUSTERED (MonthNo,CLI_ID,CON_ID)
    );
    DECLARE @M_ExitMissing TABLE
    (
        MonthNo int NOT NULL, CLI_ID decimal(18,0) NOT NULL, CON_ID decimal(18,0) NOT NULL,
        dt_close_plan date NOT NULL,
        PRIMARY KEY CLUSTERED (MonthNo,CLI_ID,CON_ID)
    );
    DECLARE @M_Early TABLE
    (
        MonthNo int NOT NULL, CLI_ID decimal(18,0) NOT NULL, CON_ID decimal(18,0) NOT NULL,
        PRIMARY KEY CLUSTERED (MonthNo,CLI_ID,CON_ID)
    );

    INSERT INTO @M_Src
    SELECT c.open_month,c.is_advance,c.CON_ID,c.CLI_ID,c.OUT_RUB,c.PROD_NAME_res,
           c.termdays,c.rate_con,c.conv,c.dt_open,c.is_mp,c.special_2m
    FROM @M_Cut c
    JOIN @M_Periods p ON p.MonthNo=c.open_month AND p.HasBoth=1
    WHERE c.open_month IS NOT NULL
      AND NOT EXISTS (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f WITH (NOLOCK)
                      WHERE f.CON_ID=c.CON_ID)
    OPTION (MAXDOP 1, RECOMPILE);

    INSERT INTO @M_ExitBase
    SELECT c.exit_month,c.CLI_ID,c.CON_ID,c.OUT_RUB,c.rate_con,c.exit_bucket,c.dt_close_plan,c.is_planned
    FROM @M_Cut c
    JOIN @M_Periods p ON p.MonthNo=c.exit_month AND p.HasBoth=1
    WHERE c.exit_month IS NOT NULL
      AND NOT EXISTS (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f WHERE f.CON_ID=c.CON_ID)
    OPTION (MAXDOP 1, RECOMPILE);

    DECLARE @M_Present TABLE
    (
        MonthNo int NOT NULL, CLI_ID decimal(19,0) NOT NULL, CON_ID decimal(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (MonthNo,CLI_ID,CON_ID)
    );
    INSERT INTO @M_Present
    SELECT DISTINCT present_month,CLI_ID,CON_ID
    FROM @M_Cut WHERE present_month IS NOT NULL
    OPTION (MAXDOP 1, RECOMPILE);

    /* Если все строки договора уже учтены как плановые, досрочка суммы не изменит.
       Для остальных сохраняем исходную проверку единственной плановой даты. */
    ;WITH candidates AS
    (
        SELECT b.MonthNo,b.CLI_ID,b.CON_ID,MIN(b.dt_close_plan) AS plan_dt
        FROM @M_ExitBase b
        JOIN @M_Periods p ON p.MonthNo=b.MonthNo
        WHERE b.CLI_ID IS NOT NULL AND b.CON_ID IS NOT NULL
        GROUP BY b.MonthNo,b.CLI_ID,b.CON_ID,p.StartDt
        HAVING MIN(b.is_planned)=0
           AND MIN(b.dt_close_plan)>p.StartDt
           AND MIN(b.dt_close_plan)=MAX(b.dt_close_plan)
           AND COUNT_BIG(b.dt_close_plan)=COUNT_BIG(*)
    )
    INSERT INTO @M_ExitMissing
    SELECT c.MonthNo,c.CLI_ID,c.CON_ID,c.plan_dt
    FROM candidates c
    WHERE NOT EXISTS (
        SELECT 1 FROM @M_Present z
        WHERE z.MonthNo=c.MonthNo AND z.CLI_ID=c.CLI_ID AND z.CON_ID=c.CON_ID
    )
    OPTION (MAXDOP 1, RECOMPILE);

    IF EXISTS (SELECT 1 FROM @M_ExitMissing)
    BEGIN
        INSERT INTO @M_Early
        SELECT c.MonthNo,c.CLI_ID,c.CON_ID
        FROM @M_ExitMissing c
        JOIN @M_Periods p ON p.MonthNo=c.MonthNo
        JOIN LIQUIDITY.liq.DepositContract_all h ON h.CLI_ID=c.CLI_ID AND h.CON_ID=c.CON_ID
        WHERE h.cli_short_name=N'ФЛ' AND h.cur='RUR' AND h.DT_CLOSE IS NOT NULL
        GROUP BY c.MonthNo,c.CLI_ID,c.CON_ID,c.dt_close_plan,p.StartDt,p.EndDt
        HAVING MIN(CAST(h.DT_CLOSE AS date))=MAX(CAST(h.DT_CLOSE AS date))
           AND MAX(CAST(h.DT_CLOSE AS date)) BETWEEN p.StartDt AND p.EndDt
           AND MAX(CAST(h.DT_CLOSE AS date))<c.dt_close_plan
        OPTION (MAXDOP 1, RECOMPILE);
    END;

    /* 5. Сведения о надбавках влияют только на обычные открытия.
       Одна актуальная запись на договор за весь расчёт. */
    DECLARE @M_Attr TABLE
    (
        CON_ID decimal(18,0) NOT NULL PRIMARY KEY CLUSTERED,
        is_nov tinyint, is_ndp_ndm tinyint, is_pns_mpl tinyint, retention tinyint
    );
    ;WITH needed AS
    (
        SELECT DISTINCT s.CON_ID
        FROM @M_Src s
        WHERE s.CON_ID IS NOT NULL AND s.is_mp=0 AND s.is_advance=0 AND s.special_2m=0
          AND (s.PROD_NAME_res IS NULL OR s.PROD_NAME_res<>N'Активный процент')
    ),
    ranked AS
    (
        SELECT n.CON_ID,a.[Нов],a.[НДП],a.[НДМ],a.[Мпл],a.[Пнс],a.[От1],a.[Пк2],
               ROW_NUMBER() OVER (PARTITION BY n.CON_ID ORDER BY a.DT_UPDATE DESC,a.loaddate DESC) AS rn
        FROM needed n
        JOIN ALM.ehd.attr_DepoFLConditions a WITH (NOLOCK) ON a.CON_ID=n.CON_ID
    )
    INSERT INTO @M_Attr
    SELECT j.CON_ID,
           CASE
               WHEN ISNULL(TRY_CAST(j.[Нов] AS int),0) = 1
               THEN 1 ELSE 0
           END AS is_nov,
           CASE
               WHEN ISNULL(TRY_CAST(j.[НДП] AS int),0) = 1
                 OR ISNULL(TRY_CAST(j.[НДМ] AS int),0) = 1
               THEN 1 ELSE 0
           END AS is_ndp_ndm,
           CASE
               WHEN ISNULL(TRY_CAST(j.[Пнс] AS int),0) = 1
                 OR ISNULL(TRY_CAST(j.[Мпл] AS int),0) = 1
               THEN 1 ELSE 0
           END AS is_pns_mpl,
           CASE
               WHEN ISNULL(TRY_CAST(j.[От1] AS int),0) = 1
                 OR ISNULL(TRY_CAST(j.[Пк2] AS int),0) = 1
               THEN 1 ELSE 0
           END AS retention
    FROM ranked j WHERE j.rn=1
    OPTION (MAXDOP 1, RECOMPILE);

    /* 6. Для 15% история договоров собирается один раз на клиента.
       Признак нового клиента рассчитывается отдельно на начало каждого месяца. */
    DECLARE @M_Special TABLE
    (
        MonthNo int NOT NULL, CON_ID decimal(18,0) NOT NULL,
        CLI_ID decimal(18,0) NOT NULL, dt_open date NOT NULL,
        PRIMARY KEY CLUSTERED (CLI_ID,dt_open,CON_ID)
    );
    DECLARE @M_History TABLE
    (
        CLI_ID numeric(19,0) NOT NULL,
        CON_ID numeric(19,0) NOT NULL,
        dt_open date NOT NULL,
        PRIMARY KEY CLUSTERED (CLI_ID, CON_ID)
    );
    DECLARE @M_Prior TABLE
    (
        MonthNo int NOT NULL, CLI_ID numeric(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (MonthNo,CLI_ID)
    );
    DECLARE @M_Batch TABLE
    (
        CLI_ID numeric(19,0) NOT NULL PRIMARY KEY CLUSTERED,
        BatchNo int NOT NULL,
        INDEX IX_Batch NONCLUSTERED (BatchNo,CLI_ID)
    );
    DECLARE @M_Open TABLE
    (
        MonthNo int NOT NULL, CON_ID decimal(18,0) NOT NULL,
        CLI_ID decimal(18,0) NOT NULL,
        dt_open date NOT NULL,
        open_amount decimal(28,6),
        PRIMARY KEY CLUSTERED (CLI_ID, dt_open, CON_ID)
    );
    DECLARE @M_Days TABLE
    (
        CLI_ID decimal(18,0) NOT NULL,
        dt_open date NOT NULL,
        total_open_amount decimal(38,6),
        PRIMARY KEY CLUSTERED (CLI_ID, dt_open)
    );
    DECLARE @M_Windows TABLE
    (
        CLI_ID decimal(18,0) NOT NULL,
        month_start date NOT NULL,
        prev_start date,
        max_open date,
        PRIMARY KEY CLUSTERED (CLI_ID,month_start)
    );
    DECLARE @M_Allocation TABLE
    (
        MonthNo int NOT NULL, CON_ID decimal(18,0) NOT NULL, new_money_status int,
        INDEX IX_Allocation CLUSTERED (MonthNo,CON_ID)
    );
    INSERT INTO @M_Special
    SELECT DISTINCT
        MonthNo, CON_ID, CLI_ID, dt_open
    FROM @M_Src
    WHERE special_2m = 1 AND is_mp = 0 AND is_advance = 0
      AND (
          PROD_NAME_res IS NULL
          OR PROD_NAME_res <> N'Активный процент'
      )
      AND CLI_ID IS NOT NULL
      AND CON_ID IS NOT NULL
    OPTION (MAXDOP 1, RECOMPILE);
    IF EXISTS (SELECT 1 FROM @M_Special)
    BEGIN
        INSERT INTO @M_History
        SELECT h.CLI_ID,h.CON_ID,MIN(CAST(h.DT_OPEN AS date))
        FROM LIQUIDITY.liq.DepositContract_all h WITH (NOLOCK)
        JOIN (SELECT CLI_ID, MAX(dt_open) AS last_open FROM @M_Special GROUP BY CLI_ID) sc
          ON sc.CLI_ID=h.CLI_ID
        WHERE h.DT_OPEN IS NOT NULL AND h.DT_OPEN<DATEADD(day,1,sc.last_open)
          AND h.CON_ID IS NOT NULL
          AND h.cli_short_name = N'ФЛ'
          AND h.cur = 'RUR'
          AND (
              h.PROD_NAME IS NULL
              OR h.PROD_NAME NOT IN (
                  N'Агентские эскроу ФЛ по ставке КС+спред',
                  N'Спец. банк.счёт',
                  N'Залоговый',
                  N'Агентские эскроу ФЛ по ставке КС/2',
                  N'Эскроу',
                  N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'
              )
          )
        GROUP BY h.CLI_ID, h.CON_ID
        OPTION (MAXDOP 1, RECOMPILE);

        ;WITH first_seen AS
        (
            SELECT CLI_ID,MIN(dt_open) AS since_dt FROM @M_History GROUP BY CLI_ID
        )
        INSERT INTO @M_Prior
        SELECT DISTINCT s.MonthNo,s.CLI_ID
        FROM @M_Special s
        JOIN @M_Periods p ON p.MonthNo=s.MonthNo
        JOIN first_seen f ON f.CLI_ID=s.CLI_ID AND f.since_dt<p.StartDt
        OPTION (MAXDOP 1, RECOMPILE);

        INSERT INTO @M_Batch
        SELECT CLI_ID, CAST((ROW_NUMBER() OVER (ORDER BY CLI_ID)-1)/@ClientBatchSize+1 AS int)
        FROM @M_Prior GROUP BY CLI_ID
        OPTION (MAXDOP 1, RECOMPILE);
    END;

    SELECT @BatchCount=ISNULL(MAX(BatchNo),0) FROM @M_Batch;
    SET @BatchNo=1;
    WHILE @BatchNo<=@BatchCount
    BEGIN
        INSERT INTO @M_Open
        SELECT s.MonthNo,s.CON_ID,s.CLI_ID,s.dt_open,
               CAST(ISNULL(SUM(CAST(b.OUT_RUB AS decimal(28,6))),0) AS decimal(28,6))
        FROM @M_Special s
        JOIN @M_Prior p ON p.MonthNo=s.MonthNo AND p.CLI_ID=s.CLI_ID
        JOIN @M_Batch pc ON pc.CLI_ID=s.CLI_ID AND pc.BatchNo=@BatchNo
        LEFT JOIN LIQUIDITY.liq.DepositContract_Saldo b WITH (NOLOCK)
          ON b.CON_ID=s.CON_ID AND b.DT_FROM<DATEADD(day,1,s.dt_open)
         AND (b.DT_TO IS NULL OR b.DT_TO>=s.dt_open) AND b.OUT_RUB IS NOT NULL
        GROUP BY s.MonthNo,s.CON_ID,s.CLI_ID,s.dt_open
        OPTION (MAXDOP 1, RECOMPILE);

        -- Месяцы не пересекаются. Сумма за день и максимум до даты открытия
        -- считаются по клиенту. Будущие даты не влияют на максимум до открытия.
        INSERT INTO @M_Days
        SELECT
            CLI_ID,
            dt_open,
            SUM(open_amount)
        FROM @M_Open
        GROUP BY CLI_ID, dt_open
        OPTION (MAXDOP 1, RECOMPILE);
        INSERT INTO @M_Windows
        SELECT
            CLI_ID,
            DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),
            DATEADD(month,-1,
                DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1)),
            MAX(dt_open)
        FROM @M_Days
        GROUP BY CLI_ID,YEAR(dt_open),MONTH(dt_open)
        OPTION (MAXDOP 1, RECOMPILE);
        ;WITH saldo_clipped AS
        (
            SELECT
                w.CLI_ID,
                w.month_start,
                w.prev_start,
                w.max_open,
                CAST(s.OUT_RUB AS decimal(28,6)) AS out_rub,
                bounds.effective_from,
                bounds.effective_to
            FROM @M_Windows w
            JOIN @M_History h
                ON h.CLI_ID = w.CLI_ID
               AND h.dt_open <= w.max_open
            JOIN LIQUIDITY.liq.DepositContract_Saldo s
                WITH (NOLOCK)
                ON s.CON_ID = h.CON_ID
               AND s.DT_FROM < DATEADD(day,1,w.max_open)
               AND (
                   s.DT_TO IS NULL
                   OR s.DT_TO >= w.prev_start
               )
            CROSS APPLY
            (
                SELECT
                    (
                        SELECT MAX(v.dt)
                        FROM (VALUES
                            (CAST(s.DT_FROM AS date)),
                            (h.dt_open),
                            (w.prev_start)
                        ) v(dt)
                    ) AS effective_from,
                    (
                        SELECT MIN(v.dt)
                        FROM (VALUES
                            (ISNULL(CAST(s.DT_TO AS date),
                                    w.max_open)),
                            (w.max_open)
                        ) v(dt)
                    ) AS effective_to
            ) bounds
            WHERE s.OUT_RUB IS NOT NULL
              AND bounds.effective_from <= bounds.effective_to
        ),
        saldo_events AS
        (
            SELECT
                s.CLI_ID,
                s.month_start,
                e.event_date,
                e.delta
            FROM saldo_clipped s
            CROSS APPLY
            (
                VALUES
                    (s.effective_from,s.out_rub),
                    (
                        CASE
                            WHEN s.effective_to < s.max_open
                            THEN DATEADD(day,1,s.effective_to)
                        END,
                        -s.out_rub
                    )
            ) e(event_date,delta)
            WHERE e.event_date IS NOT NULL
            UNION ALL
            SELECT
                CLI_ID,month_start,prev_start,
                CAST(0 AS decimal(28,6))
            FROM @M_Windows
            UNION ALL
            SELECT
                CLI_ID,month_start,month_start,
                CAST(0 AS decimal(28,6))
            FROM @M_Windows
            UNION ALL
            SELECT
                CLI_ID,
                DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),
                dt_open,
                CAST(0 AS decimal(28,6))
            FROM @M_Days
        ),
        event_agg AS
        (
            SELECT
                CLI_ID,month_start,event_date,
                SUM(delta) AS delta
            FROM saldo_events
            GROUP BY CLI_ID,month_start,event_date
        ),
        timeline AS
        (
            SELECT
                CLI_ID,month_start,event_date,
                SUM(delta) OVER
                (
                    PARTITION BY CLI_ID,month_start
                    ORDER BY event_date
                    ROWS BETWEEN UNBOUNDED PRECEDING
                             AND CURRENT ROW
                ) AS balance
            FROM event_agg
        ),
        timeline_stats AS
        (
            SELECT
                CLI_ID,month_start,event_date,balance,
                MAX(CASE WHEN event_date < month_start
                         THEN balance END)
                OVER (
                    PARTITION BY CLI_ID,month_start
                ) AS prev_month_peak,
                MAX(CASE WHEN event_date >= month_start
                         THEN balance END)
                OVER (
                    PARTITION BY CLI_ID,month_start
                    ORDER BY event_date
                    ROWS BETWEEN UNBOUNDED PRECEDING
                             AND 1 PRECEDING
                ) AS current_month_peak_before
            FROM timeline
        ),
        day_balances AS
        (
            SELECT
                d.CLI_ID,
                d.dt_open,
                d.total_open_amount,
                ISNULL(t.balance,0) AS balance_today,
                CASE
                    WHEN ISNULL(t.prev_month_peak,0)
                         >= ISNULL(t.current_month_peak_before,0)
                    THEN ISNULL(t.prev_month_peak,0)
                    ELSE ISNULL(t.current_month_peak_before,0)
                END AS comparison_peak
            FROM @M_Days d
            LEFT JOIN timeline_stats t
                ON t.CLI_ID = d.CLI_ID
               AND t.month_start =
                   DATEFROMPARTS(YEAR(d.dt_open),MONTH(d.dt_open),1)
               AND t.event_date = d.dt_open
        ),
        day_budget AS
        (
            SELECT
                CLI_ID,
                dt_open,
                total_open_amount,
                CASE
                    WHEN total_open_amount <= 0 THEN 0
                    WHEN balance_today <= comparison_peak THEN 0
                    WHEN balance_today - comparison_peak
                         >= total_open_amount
                        THEN total_open_amount
                    ELSE balance_today - comparison_peak
                END AS new_money_budget
            FROM day_balances
        )
        INSERT INTO @M_Allocation
        SELECT
            s.MonthNo,s.CON_ID,
            CASE
                WHEN s.open_amount <= 0
                  OR d.total_open_amount <= 0
                    THEN 0
                WHEN d.new_money_budget
                     >= d.total_open_amount - 0.01
                    THEN 2
                WHEN d.new_money_budget > 0
                    THEN 1
                ELSE 0
            END
        FROM @M_Open s
        JOIN day_budget d
            ON d.CLI_ID = s.CLI_ID
           AND d.dt_open = s.dt_open
        OPTION (MAXDOP 1, RECOMPILE);
        DELETE FROM @M_Open;
        DELETE FROM @M_Days;
        DELETE FROM @M_Windows;
        SET @BatchNo += 1;
    END;

    /* 7. Итоги по срокам и округление для каждого месяца. */
    DECLARE @M_Agg TABLE
    (
        bucket_code decimal(18,0),
        segment_name nvarchar(100) COLLATE DATABASE_DEFAULT,
        is_total tinyint,
        segment_vol decimal(38,2),
        weighted_rate_sum decimal(38,10)
    );
    DECLARE @M_Raw TABLE
    (
        Bucket decimal(18,0),
        Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
        SegmentVolume decimal(18,6),
        SegmentSharePct decimal(18,4),
        ClientRate decimal(9,6)
    );
    DECLARE @M_Mapped TABLE
    (
        Bucket decimal(18,0),
        Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
        SegmentVolume decimal(18,6),
        SegmentSharePct decimal(18,4),
        ClientRate decimal(9,6)
    );
    SET @MonthNo=1;
    WHILE @MonthNo<=@Months
    BEGIN
        IF EXISTS (SELECT 1 FROM @M_Periods WHERE MonthNo=@MonthNo AND HasBoth=0)
        BEGIN
            SET @MonthNo += 1;
            CONTINUE;
        END;
        SELECT @DateFrom=StartDt,@DateTo=EndDt
        FROM @M_Periods WHERE MonthNo=@MonthNo;

        ;WITH matched AS
        (
            SELECT s.*,
                   ISNULL(a.is_nov,0) AS is_nov, ISNULL(a.is_ndp_ndm,0) AS is_ndp_ndm,
                   ISNULL(a.is_pns_mpl,0) AS is_pns_mpl, ISNULL(a.retention,0) AS retention,
                   d.dict_match,
                   CASE WHEN s.special_2m=1 AND s.CLI_ID IS NOT NULL AND p.CLI_ID IS NULL
                        THEN 1 ELSE 0 END AS is_new_client,
                   ISNULL(sa.new_money_status,0) AS special_new_money_status
            FROM @M_Src s
            LEFT JOIN @M_Prior p ON p.MonthNo=s.MonthNo AND p.CLI_ID=s.CLI_ID
            LEFT JOIN @M_Allocation sa ON sa.MonthNo=s.MonthNo AND sa.CON_ID=s.CON_ID
            LEFT JOIN @M_Attr a ON a.CON_ID=s.CON_ID
            OUTER APPLY
            (
                SELECT TOP (1) 1 AS dict_match
                FROM ALM_TEST.WORK.promo_new_money_rate_dict d
                    WITH (NOLOCK)
                WHERE s.is_mp=0 AND s.is_advance=0 AND s.special_2m=0
                  AND (s.PROD_NAME_res IS NULL OR s.PROD_NAME_res<>N'Активный процент')
                  AND ISNULL(a.is_pns_mpl,0)=0 AND ISNULL(a.retention,0)=0
                  AND s.dt_open BETWEEN d.date_from AND d.date_to
                  AND s.termdays BETWEEN d.term_min AND d.term_max
                  AND d.conv_type =
                      CASE
                          WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
                          THEN 'AT_THE_END'
                          ELSE 'NOT_AT_THE_END'
                      END
                  AND s.OUT_RUB BETWEEN d.amount_from AND d.amount_to
                  AND ABS(s.rate_con - d.promo_rate) <= 0.0005
            ) d
            WHERE s.MonthNo=@MonthNo
        ),
        classified AS
        (
            SELECT
                m.OUT_RUB,
                m.rate_con,
                CASE
                    WHEN m.is_advance = 1 THEN N'Авансовый вклад'
                    WHEN m.is_mp = 1
                        THEN N'Маркетплейсы'
                    WHEN m.PROD_NAME_res = N'Активный процент'
                        THEN N'Активный процент'
                    WHEN m.special_2m = 1 AND m.is_new_client = 1
                        THEN N'Новые клиенты'
                    WHEN m.special_2m = 1
                     AND m.special_new_money_status = 2
                        THEN N'Новые деньги'
                    WHEN m.special_2m = 1
                     AND m.special_new_money_status = 1
                        THEN N'Частично новые деньги'
                    WHEN m.special_2m = 1
                        THEN N'Другие вклады со ставкой новых денег'
                    WHEN m.retention = 1
                        THEN N'Автоматический механизм удержания'
                    WHEN m.is_nov = 1
                     AND m.dict_match = 1 AND m.is_pns_mpl = 0
                        THEN N'Новые клиенты'
                    WHEN m.is_ndp_ndm = 1
                     AND m.dict_match = 1 AND m.is_pns_mpl = 0
                        THEN N'Новые деньги'
                    WHEN (m.is_nov = 1 OR m.is_ndp_ndm = 1)
                     AND m.dict_match IS NULL
                     AND m.is_pns_mpl = 0
                        THEN N'Новые деньги без справочника'
                    WHEN m.dict_match = 1 AND m.is_pns_mpl = 0
                        THEN N'Другие вклады со ставкой новых денег'
                    WHEN m.is_pns_mpl = 1
                        THEN N'Вклады ПНС и МПЛ'
                    ELSE N'Остальные вклады'
                END AS segment_name,
                CASE
                    WHEN m.termdays BETWEEN 26 AND 44 THEN 31
                    WHEN m.termdays BETWEEN 45 AND 70 THEN 61
                    WHEN m.termdays BETWEEN 85 AND 119 THEN 91
                    WHEN m.termdays BETWEEN 120 AND 140 THEN 124
                    WHEN m.termdays BETWEEN 141 AND 170 THEN 151
                    WHEN m.termdays BETWEEN 175 AND 200 THEN 181
                    WHEN m.termdays BETWEEN 201 AND 230 THEN 212
                    WHEN m.termdays BETWEEN 231 AND 250 THEN 243
                    WHEN m.termdays BETWEEN 251 AND 290 THEN 274
                    WHEN m.termdays BETWEEN 340 AND 405 THEN 365
                    WHEN m.termdays BETWEEN 540 AND 621 THEN 550
                    WHEN m.termdays BETWEEN 720 AND 763 THEN 750
                    WHEN m.termdays BETWEEN 1090 AND 1140 THEN 1100
                    WHEN m.termdays BETWEEN 1450 AND 1475 THEN 1460
                    WHEN m.termdays BETWEEN 1795 AND 1830 THEN 1825
                    ELSE m.termdays
                END AS bucket_code
            FROM matched m
        )
        INSERT INTO @M_Agg
        SELECT
            bucket_code,
            CASE WHEN GROUPING(segment_name) = 1
                 THEN N'Итого Открытые'
                 ELSE segment_name
            END,
            GROUPING(segment_name),
            SUM(CAST(OUT_RUB AS decimal(24,2))),
            SUM(
                CAST(OUT_RUB AS decimal(24,2))
                * CAST(rate_con AS decimal(12,8))
            )
        FROM classified
        GROUP BY GROUPING SETS
        (
            (bucket_code,segment_name),
            (bucket_code)
        )
        OPTION (MAXDOP 1, RECOMPILE);
        INSERT INTO @M_Raw
        SELECT
            a.bucket_code,
            a.segment_name,
            CAST(a.segment_vol / 1000000000.0 AS decimal(18,6)),
            CAST(a.segment_vol * 1.0 / NULLIF(t.grand_total,0)
                 AS decimal(18,4)),
            CAST(a.weighted_rate_sum / NULLIF(a.segment_vol,0)
                 AS decimal(9,6))
        FROM @M_Agg a
        CROSS JOIN (
            SELECT SUM(segment_vol) AS grand_total
            FROM @M_Agg
            WHERE is_total = 0
        ) t;
        DELETE FROM @M_Agg;


        /* Объединение категорий за месяц и расчёт итоговых показателей. */
        ;WITH mapped AS
        (
            SELECT
                Bucket,
                CASE
                    WHEN Segment = N'Остальные вклады'
                        THEN N'Базовая ставка'
                    WHEN Segment IN (
                        N'Автоматический механизм удержания',
                        N'Другие вклады со ставкой новых денег',
                        N'Новые деньги без справочника'
                    )
                        THEN N'Удержание'
                    WHEN Segment IN (
                        N'Частично новые деньги',
                        N'Новые деньги'
                    )
                        THEN N'Новые деньги'
                    WHEN Segment = N'Вклады ПНС и МПЛ'
                     AND @MergePnsMpl = 1
                        THEN N'Базовая ставка'
                    WHEN Segment = N'Вклады ПНС и МПЛ'
                        THEN N'Пенсионеры и Маркетплейсы'
                    ELSE Segment
                END AS Segment,
                SegmentVolume,
                SegmentSharePct,
                ClientRate
            FROM @M_Raw
        )
        INSERT INTO @M_Mapped
        SELECT
            Bucket,
            Segment,
            CAST(SUM(SegmentVolume) AS decimal(18,6)),
            CAST(SUM(SegmentSharePct) AS decimal(18,4)),
            CAST(
                CASE
                    WHEN COUNT(*) = 1 THEN MAX(ClientRate)
                    ELSE SUM(SegmentVolume * ClientRate)
                         / NULLIF(SUM(SegmentVolume),0)
                END
                AS decimal(9,6)
            )
        FROM mapped
        GROUP BY Bucket,Segment
        OPTION (MAXDOP 1, RECOMPILE);
        INSERT INTO @M_Result
        SELECT
            @DateFrom,
            @DateTo,
            Segment,
            CAST(SUM(SegmentVolume) AS decimal(18,6)),
            CAST(SUM(SegmentSharePct) AS decimal(18,4)),
            CAST(
                CAST(SUM(SegmentVolume * ClientRate)
                     AS decimal(30,12))
                / NULLIF(CAST(SUM(SegmentVolume) AS decimal(28,6)),0)
                AS decimal(9,6)
            ),
            CAST(
                CAST(SUM(SegmentVolume * Bucket)
                     AS decimal(30,10))
                / NULLIF(CAST(SUM(SegmentVolume) AS decimal(28,6)),0)
                AS decimal(12,2)
            )
        FROM @M_Mapped
        GROUP BY Segment
        OPTION (MAXDOP 1, RECOMPILE);
        DELETE FROM @M_Raw;
        DELETE FROM @M_Mapped;

        -- Плановые и досрочные объединяются без задвоения.
        INSERT INTO @M_Result
        SELECT
            @DateFrom,
            @DateTo,
            N'Закрытые вклады',
            CAST(
                ISNULL(SUM(CAST(b.OUT_RUB AS decimal(24,2))),0)
                / 1000000000.0
                AS decimal(18,6)
            ),
            CAST(NULL AS decimal(18,4)),
            CAST(
                SUM(
                    CAST(b.OUT_RUB AS decimal(24,2))
                    * CAST(b.rate_con AS decimal(12,8))
                )
                / NULLIF(SUM(b.OUT_RUB),0)
                AS decimal(9,6)
            ),
            CAST(
                SUM(
                    CAST(b.OUT_RUB AS decimal(24,2))
                    * CAST(b.Bucket AS decimal(10,0))
                )
                / NULLIF(SUM(b.OUT_RUB),0)
                AS decimal(12,2)
            )
        FROM @M_ExitBase b
        WHERE b.MonthNo=@MonthNo AND (b.is_planned = 1
           OR EXISTS (
               SELECT 1
               FROM @M_Early e
               WHERE e.MonthNo=b.MonthNo AND e.CLI_ID = b.CLI_ID
                 AND e.CON_ID = b.CON_ID
           ))
        OPTION (MAXDOP 1, RECOMPILE);
        SET @MonthNo += 1;
    END;
    RETURN;
END;
GO

-- Основной вызов для SSMS. В Power Query копируется только SELECT без GO.
SELECT MonthStart, MonthEnd, Segment, SegmentVolume, SegmentSharePct, ClientRate, WeightedTerm
FROM [ALM_TEST].[reports].[fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ]
     (DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT)
ORDER BY MonthStart, Segment;
GO

/*
-- За январь – ноябрь полностью и за декабрь по 22.12.2026 включительно
SELECT *
FROM [ALM_TEST].[reports].[fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ]
     ('20260101', '20261222', DEFAULT, DEFAULT, DEFAULT)
ORDER BY MonthStart, Segment;

-- Для быстрой проверки только декабря
SELECT *
FROM [ALM_TEST].[reports].[fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ]
     ('20261201', '20261222', DEFAULT, DEFAULT, DEFAULT)
ORDER BY Segment;

-- Для полного 2026 года после загрузки заключительного баланса
SELECT *
FROM [ALM_TEST].[reports].[fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ]
     ('20260101', '20261231', DEFAULT, DEFAULT, DEFAULT)
ORDER BY MonthStart, Segment;
*/
