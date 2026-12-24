USE [ALM_TEST];
GO
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;
GO

/*
    Обновляется только MASS. Выполнить целиком в одном окне SSMS.
    Вызов через семь DEFAULT и семь полей результата сохранены.
    24.12.2026 период заканчивается 22 декабря. Первый срез на начало — 16 декабря.
    При других датах запуска используется @DataLag. Неполная неделя входит в @Weeks.
    Пример вызова в конце файла оставлен внутри комментария.
*/
ALTER FUNCTION [reports].[fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ]
(
      @AsOfDate date = NULL
    , @Weeks int = 9
    , @MergePnsMpl bit = 1
    , @Promo15From date = '20261001'
    , @ClientBatchSize int = 3000
    , @DataLag int = 2
    , @VerifyFirstWeek bit = 0
)
RETURNS @W3_Result TABLE
(
      WeekStart date
    , WeekEnd date
    , Segment nvarchar(100)
    , SegmentVolume decimal(18,6)
    , SegmentSharePct decimal(18,4)
    , ClientRate decimal(9,6)
    , WeightedTerm decimal(12,2)
)
AS
BEGIN
    IF @DataLag IS NULL OR @DataLag < 0
       OR @ClientBatchSize IS NULL OR @ClientBatchSize <= 0
       OR @Promo15From IS NULL
       OR @VerifyFirstWeek IS NULL
       OR @MergePnsMpl IS NULL
       OR @Weeks IS NULL
       OR @Weeks NOT BETWEEN 1 AND 20
        RETURN;
    SET @AsOfDate = ISNULL(@AsOfDate, CAST(GETDATE() AS date));

    -- Разовое исключение до вычисления четверга и начального баланса.
    -- Для запуска 24 декабря берём готовую дату среза и не вычитаем лаг повторно.
    DECLARE @DateTo date =
        CASE WHEN @AsOfDate = '20261224' THEN CONVERT(date, '20261222', 112)
             ELSE DATEADD(day, -@DataLag, @AsOfDate)
        END;

    -- 04.01.1900 — четверг. Находим четверг на дату среза или перед ней.
    -- Расчёт не зависит от SET DATEFIRST и языка сеанса.
    DECLARE @DateFrom date = DATEADD(
        day, -((DATEDIFF(day, '19000104', @DateTo) % 7 + 7) % 7), @DateTo
    );
    DECLARE @BaseDate date;

    DECLARE @WeekNo int = 1;
    DECLARE @BatchNo int;
    DECLARE @BatchCount int;

    /* 1. Границы считаются один раз, начиная с последней неполной недели. */
    DECLARE @W3_Periods TABLE
    (
        WeekNo int NOT NULL PRIMARY KEY, StartDt date NOT NULL,
        EndDt date NOT NULL, BaseDt date NOT NULL
    );
    DECLARE @RangeEnd date = @DateTo, @RangeStart date;
    WHILE @WeekNo <= @Weeks
    BEGIN
        SET @BaseDate = DATEADD(day,-1,@DateFrom);
        INSERT INTO @W3_Periods VALUES (@WeekNo,@DateFrom,@DateTo,@BaseDate);
        SET @RangeStart = @DateFrom;
        SET @DateTo = @BaseDate;
        SET @DateFrom = DATEADD(day,-7,@DateFrom);
        SET @WeekNo += 1;
    END;

    /* 2. Чтобы договор закрылся досрочно, в LIQUIDITY обязательно должна быть
       дата закрытия внутри периода. Эта выборка только сокращает круг поиска.
       После сверки баланса проверяем все даты договора, в том числе вне диапазона. */
    DECLARE @W3_CloseKeys TABLE
    (
        WeekNo int NOT NULL, CLI_ID decimal(19,0) NOT NULL, CON_ID decimal(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (WeekNo,CLI_ID,CON_ID),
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
    INSERT INTO @W3_CloseKeys (WeekNo,CLI_ID,CON_ID)
    SELECT p.WeekNo,h.CLI_ID,h.CON_ID
    FROM close_dates h
    JOIN @W3_Periods p ON h.close_dt BETWEEN p.StartDt AND p.EndDt
    OPTION (MAXDOP 1, RECOMPILE);

    /* 3. Для N недель нужны N + 1 срезов. Промежуточная среда одновременно
       завершает один период и задаёт начальные остатки следующего периода.
       Сохраняем только открытия, плановые выходы, кандидатов в досрочные
       и признаки присутствия этих кандидатов на конец соответствующей недели. */
    DECLARE @W3_Cut TABLE
    (
        open_week int, exit_week int, present_week int,
        CON_ID decimal(19,0), CLI_ID decimal(19,0), OUT_RUB decimal(20,2),
        rate_con decimal(18,10), termdays decimal(18,0), exit_bucket decimal(18,0),
        dt_open date, dt_close_plan date, is_planned tinyint,
        PROD_NAME_res nvarchar(300) COLLATE Cyrillic_General_CI_AS,
        conv nvarchar(100) COLLATE Cyrillic_General_CI_AS,
        is_advance tinyint, is_mp tinyint, special_2m tinyint
    );
    DECLARE @ShotNo int = 1, @Shot date, @StartOpen date, @StartExit date, @EndExit date;

    WHILE @ShotNo <= @Weeks + 1
    BEGIN
        SET @StartOpen = (SELECT StartDt FROM @W3_Periods WHERE WeekNo=@ShotNo);
        SET @StartExit = (SELECT StartDt FROM @W3_Periods WHERE WeekNo=@ShotNo-1);
        SET @EndExit   = (SELECT EndDt   FROM @W3_Periods WHERE WeekNo=@ShotNo-1);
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
            SELECT WeekNo,CLI_ID,CON_ID FROM @W3_CloseKeys
            WHERE WeekNo BETWEEN @ShotNo-1 AND @ShotNo
        )
        INSERT INTO @W3_Cut
        (
            open_week,exit_week,present_week,CON_ID,CLI_ID,OUT_RUB,rate_con,
            termdays,exit_bucket,dt_open,dt_close_plan,is_planned,
            PROD_NAME_res,conv,is_advance,is_mp,special_2m
        )
        SELECT q.open_week,q.exit_week,q.present_week,v.CON_ID,v.CLI_ID,
               CASE WHEN f.mass_ok=1 THEN v.OUT_RUB END,
               CASE WHEN f.mass_ok=1 THEN v.rate_con END,
               CASE WHEN q.open_week IS NOT NULL THEN v.termdays END,
               CASE WHEN q.exit_week IS NOT NULL THEN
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
               CASE WHEN q.open_week IS NOT NULL THEN CAST(v.dt_open AS date) END,
               CASE WHEN q.exit_week IS NOT NULL THEN CAST(v.DT_CLOSE_PLAN AS date) END,
               f.planned,
               CASE WHEN q.open_week IS NOT NULL THEN v.PROD_NAME_res END,
               CASE WHEN q.open_week IS NOT NULL THEN v.conv END,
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
                        THEN @ShotNo END AS open_week,
                   CASE WHEN f.mass_ok=1 AND (f.planned=1 OR k.WeekNo=@ShotNo-1)
                        THEN @ShotNo-1 END AS exit_week,
                   -- Переход в другой сегмент и изменение ставки не означают закрытие.
                   CASE WHEN k.WeekNo=@ShotNo THEN @ShotNo END AS present_week
        ) q
        WHERE v.DT_REP=@Shot
          AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
          AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
          AND (q.open_week IS NOT NULL OR q.exit_week IS NOT NULL OR q.present_week IS NOT NULL)
        OPTION (MAXDOP 1, RECOMPILE);

        SET @ShotNo += 1;
    END;

    /* 4. Справочник плавающих проверяется только на нужных строках.
       Для признака присутствия на конец периода он не применяется. */
    DECLARE @W3_Src TABLE
    (
        WeekNo int NOT NULL, is_advance int NOT NULL,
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
        INDEX IX_OpenWeek CLUSTERED (WeekNo,CON_ID)
    );
    DECLARE @W3_ExitBase TABLE
    (
        WeekNo int NOT NULL, CLI_ID decimal(18,0), CON_ID decimal(18,0),
        OUT_RUB decimal(20,2), rate_con decimal(18,10), Bucket decimal(18,0),
        dt_close_plan date, is_planned int,
        INDEX IX_Exits CLUSTERED (WeekNo,CLI_ID,CON_ID)
    );
    DECLARE @W3_ExitMissing TABLE
    (
        WeekNo int NOT NULL, CLI_ID decimal(18,0) NOT NULL, CON_ID decimal(18,0) NOT NULL,
        dt_close_plan date NOT NULL,
        PRIMARY KEY CLUSTERED (WeekNo,CLI_ID,CON_ID)
    );
    DECLARE @W3_Early TABLE
    (
        WeekNo int NOT NULL, CLI_ID decimal(18,0) NOT NULL, CON_ID decimal(18,0) NOT NULL,
        PRIMARY KEY CLUSTERED (WeekNo,CLI_ID,CON_ID)
    );

    INSERT INTO @W3_Src
    SELECT c.open_week,c.is_advance,c.CON_ID,c.CLI_ID,c.OUT_RUB,c.PROD_NAME_res,
           c.termdays,c.rate_con,c.conv,c.dt_open,c.is_mp,c.special_2m
    FROM @W3_Cut c
    WHERE c.open_week IS NOT NULL
      AND NOT EXISTS (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f WITH (NOLOCK)
                      WHERE f.CON_ID=c.CON_ID)
    OPTION (MAXDOP 1, RECOMPILE);

    INSERT INTO @W3_ExitBase
    SELECT c.exit_week,c.CLI_ID,c.CON_ID,c.OUT_RUB,c.rate_con,c.exit_bucket,c.dt_close_plan,c.is_planned
    FROM @W3_Cut c
    WHERE c.exit_week IS NOT NULL
      AND NOT EXISTS (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f WHERE f.CON_ID=c.CON_ID)
    OPTION (MAXDOP 1, RECOMPILE);

    DECLARE @W3_Present TABLE
    (
        WeekNo int NOT NULL, CLI_ID decimal(19,0) NOT NULL, CON_ID decimal(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (WeekNo,CLI_ID,CON_ID)
    );
    INSERT INTO @W3_Present
    SELECT DISTINCT present_week,CLI_ID,CON_ID
    FROM @W3_Cut WHERE present_week IS NOT NULL
    OPTION (MAXDOP 1, RECOMPILE);

    /* Если все строки договора уже учтены как плановые, досрочка суммы не изменит.
       Для остальных сохраняем исходную проверку единственной плановой даты. */
    ;WITH candidates AS
    (
        SELECT b.WeekNo,b.CLI_ID,b.CON_ID,MIN(b.dt_close_plan) AS plan_dt
        FROM @W3_ExitBase b
        JOIN @W3_Periods p ON p.WeekNo=b.WeekNo
        WHERE b.CLI_ID IS NOT NULL AND b.CON_ID IS NOT NULL
        GROUP BY b.WeekNo,b.CLI_ID,b.CON_ID,p.StartDt
        HAVING MIN(b.is_planned)=0
           AND MIN(b.dt_close_plan)>p.StartDt
           AND MIN(b.dt_close_plan)=MAX(b.dt_close_plan)
           AND COUNT_BIG(b.dt_close_plan)=COUNT_BIG(*)
    )
    INSERT INTO @W3_ExitMissing
    SELECT c.WeekNo,c.CLI_ID,c.CON_ID,c.plan_dt
    FROM candidates c
    WHERE NOT EXISTS (
        SELECT 1 FROM @W3_Present z
        WHERE z.WeekNo=c.WeekNo AND z.CLI_ID=c.CLI_ID AND z.CON_ID=c.CON_ID
    )
    OPTION (MAXDOP 1, RECOMPILE);

    IF EXISTS (SELECT 1 FROM @W3_ExitMissing)
    BEGIN
        INSERT INTO @W3_Early
        SELECT c.WeekNo,c.CLI_ID,c.CON_ID
        FROM @W3_ExitMissing c
        JOIN @W3_Periods p ON p.WeekNo=c.WeekNo
        JOIN LIQUIDITY.liq.DepositContract_all h ON h.CLI_ID=c.CLI_ID AND h.CON_ID=c.CON_ID
        WHERE h.cli_short_name=N'ФЛ' AND h.cur='RUR' AND h.DT_CLOSE IS NOT NULL
        GROUP BY c.WeekNo,c.CLI_ID,c.CON_ID,c.dt_close_plan,p.StartDt,p.EndDt
        HAVING MIN(CAST(h.DT_CLOSE AS date))=MAX(CAST(h.DT_CLOSE AS date))
           AND MAX(CAST(h.DT_CLOSE AS date)) BETWEEN p.StartDt AND p.EndDt
           AND MAX(CAST(h.DT_CLOSE AS date))<c.dt_close_plan
        OPTION (MAXDOP 1, RECOMPILE);
    END;

    /* 5. Сведения о надбавках влияют только на обычные открытия.
       Одна актуальная запись на договор за весь расчёт. */
    DECLARE @W3_Attr TABLE
    (
        CON_ID decimal(18,0) NOT NULL PRIMARY KEY CLUSTERED,
        is_nov tinyint, is_ndp_ndm tinyint, is_pns_mpl tinyint, retention tinyint
    );
    ;WITH needed AS
    (
        SELECT DISTINCT s.CON_ID
        FROM @W3_Src s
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
    INSERT INTO @W3_Attr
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
       Признак нового клиента рассчитывается отдельно для каждой недели. */
    DECLARE @W3_Special TABLE
    (
        WeekNo int NOT NULL, CON_ID decimal(18,0) NOT NULL,
        CLI_ID decimal(18,0) NOT NULL, dt_open date NOT NULL,
        PRIMARY KEY CLUSTERED (CLI_ID,dt_open,CON_ID)
    );
    DECLARE @W3_History TABLE
    (
        CLI_ID numeric(19,0) NOT NULL,
        CON_ID numeric(19,0) NOT NULL,
        dt_open date NOT NULL,
        PRIMARY KEY CLUSTERED (CLI_ID, CON_ID)
    );
    DECLARE @W3_Prior TABLE
    (
        WeekNo int NOT NULL, CLI_ID numeric(19,0) NOT NULL,
        PRIMARY KEY CLUSTERED (WeekNo,CLI_ID)
    );
    DECLARE @W3_Batch TABLE
    (
        CLI_ID numeric(19,0) NOT NULL PRIMARY KEY CLUSTERED,
        BatchNo int NOT NULL,
        INDEX IX_Batch NONCLUSTERED (BatchNo,CLI_ID)
    );
    DECLARE @W3_Open TABLE
    (
        WeekNo int NOT NULL, CON_ID decimal(18,0) NOT NULL,
        CLI_ID decimal(18,0) NOT NULL,
        dt_open date NOT NULL,
        open_amount decimal(28,6),
        PRIMARY KEY CLUSTERED (CLI_ID, dt_open, CON_ID)
    );
    DECLARE @W3_Days TABLE
    (
        CLI_ID decimal(18,0) NOT NULL,
        dt_open date NOT NULL,
        total_open_amount decimal(38,6),
        PRIMARY KEY CLUSTERED (CLI_ID, dt_open)
    );
    DECLARE @W3_Windows TABLE
    (
        CLI_ID decimal(18,0) NOT NULL,
        month_start date NOT NULL,
        prev_start date,
        max_open date,
        PRIMARY KEY CLUSTERED (CLI_ID,month_start)
    );
    DECLARE @W3_Allocation TABLE
    (
        WeekNo int NOT NULL, CON_ID decimal(18,0) NOT NULL, new_money_status int,
        INDEX IX_Allocation CLUSTERED (WeekNo,CON_ID)
    );
    INSERT INTO @W3_Special
    SELECT DISTINCT
        WeekNo, CON_ID, CLI_ID, dt_open
    FROM @W3_Src
    WHERE special_2m = 1 AND is_mp = 0 AND is_advance = 0
      AND (
          PROD_NAME_res IS NULL
          OR PROD_NAME_res <> N'Активный процент'
      )
      AND CLI_ID IS NOT NULL
      AND CON_ID IS NOT NULL
    OPTION (MAXDOP 1, RECOMPILE);
    IF EXISTS (SELECT 1 FROM @W3_Special)
    BEGIN
        INSERT INTO @W3_History
        SELECT h.CLI_ID,h.CON_ID,MIN(CAST(h.DT_OPEN AS date))
        FROM LIQUIDITY.liq.DepositContract_all h WITH (NOLOCK)
        JOIN (SELECT CLI_ID, MAX(dt_open) AS last_open FROM @W3_Special GROUP BY CLI_ID) sc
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
            SELECT CLI_ID,MIN(dt_open) AS since_dt FROM @W3_History GROUP BY CLI_ID
        )
        INSERT INTO @W3_Prior
        SELECT DISTINCT s.WeekNo,s.CLI_ID
        FROM @W3_Special s
        JOIN @W3_Periods p ON p.WeekNo=s.WeekNo
        JOIN first_seen f ON f.CLI_ID=s.CLI_ID AND f.since_dt<p.StartDt
        OPTION (MAXDOP 1, RECOMPILE);

        INSERT INTO @W3_Batch
        SELECT CLI_ID, CAST((ROW_NUMBER() OVER (ORDER BY CLI_ID)-1)/@ClientBatchSize+1 AS int)
        FROM @W3_Prior GROUP BY CLI_ID
        OPTION (MAXDOP 1, RECOMPILE);
    END;

    SELECT @BatchCount=ISNULL(MAX(BatchNo),0) FROM @W3_Batch;
    SET @BatchNo=1;
    WHILE @BatchNo<=@BatchCount
    BEGIN
        INSERT INTO @W3_Open
        SELECT s.WeekNo,s.CON_ID,s.CLI_ID,s.dt_open,
               CAST(ISNULL(SUM(CAST(b.OUT_RUB AS decimal(28,6))),0) AS decimal(28,6))
        FROM @W3_Special s
        JOIN @W3_Prior p ON p.WeekNo=s.WeekNo AND p.CLI_ID=s.CLI_ID
        JOIN @W3_Batch pc ON pc.CLI_ID=s.CLI_ID AND pc.BatchNo=@BatchNo
        LEFT JOIN LIQUIDITY.liq.DepositContract_Saldo b WITH (NOLOCK)
          ON b.CON_ID=s.CON_ID AND b.DT_FROM<DATEADD(day,1,s.dt_open)
         AND (b.DT_TO IS NULL OR b.DT_TO>=s.dt_open) AND b.OUT_RUB IS NOT NULL
        GROUP BY s.WeekNo,s.CON_ID,s.CLI_ID,s.dt_open
        OPTION (MAXDOP 1, RECOMPILE);

        -- Недели не пересекаются. Сумма за день и максимум до даты открытия
        -- считаются по клиенту. Будущие даты не влияют на максимум до открытия.
        INSERT INTO @W3_Days
        SELECT
            CLI_ID,
            dt_open,
            SUM(open_amount)
        FROM @W3_Open
        GROUP BY CLI_ID, dt_open
        OPTION (MAXDOP 1, RECOMPILE);
        INSERT INTO @W3_Windows
        SELECT
            CLI_ID,
            DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),
            DATEADD(month,-1,
                DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1)),
            MAX(dt_open)
        FROM @W3_Days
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
            FROM @W3_Windows w
            JOIN @W3_History h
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
            FROM @W3_Windows
            UNION ALL
            SELECT
                CLI_ID,month_start,month_start,
                CAST(0 AS decimal(28,6))
            FROM @W3_Windows
            UNION ALL
            SELECT
                CLI_ID,
                DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),
                dt_open,
                CAST(0 AS decimal(28,6))
            FROM @W3_Days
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
            FROM @W3_Days d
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
        INSERT INTO @W3_Allocation
        SELECT
            s.WeekNo,s.CON_ID,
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
        FROM @W3_Open s
        JOIN day_budget d
            ON d.CLI_ID = s.CLI_ID
           AND d.dt_open = s.dt_open
        OPTION (MAXDOP 1, RECOMPILE);
        DELETE FROM @W3_Open;
        DELETE FROM @W3_Days;
        DELETE FROM @W3_Windows;
        SET @BatchNo += 1;
    END;

    /* 7. Итоги по срокам и округление для каждой недели. */
    DECLARE @W3_Agg TABLE
    (
        bucket_code decimal(18,0),
        segment_name nvarchar(100) COLLATE DATABASE_DEFAULT,
        is_total tinyint,
        segment_vol decimal(38,2),
        weighted_rate_sum decimal(38,10)
    );
    DECLARE @W3_Raw TABLE
    (
        Bucket decimal(18,0),
        Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
        SegmentVolume decimal(18,6),
        SegmentSharePct decimal(18,4),
        ClientRate decimal(9,6)
    );
    DECLARE @W3_Mapped TABLE
    (
        Bucket decimal(18,0),
        Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
        SegmentVolume decimal(18,6),
        SegmentSharePct decimal(18,4),
        ClientRate decimal(9,6)
    );
    DECLARE @W3_Reference TABLE
    (
        Bucket decimal(18,0),
        Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
        SegmentVolume decimal(18,6),
        SegmentSharePct decimal(18,4),
        ClientRate decimal(9,6)
    );

    SET @WeekNo=1;
    WHILE @WeekNo<=@Weeks
    BEGIN
        SELECT @DateFrom=StartDt,@DateTo=EndDt
        FROM @W3_Periods WHERE WeekNo=@WeekNo;

        ;WITH matched AS
        (
            SELECT s.*,
                   ISNULL(a.is_nov,0) AS is_nov, ISNULL(a.is_ndp_ndm,0) AS is_ndp_ndm,
                   ISNULL(a.is_pns_mpl,0) AS is_pns_mpl, ISNULL(a.retention,0) AS retention,
                   d.dict_match,
                   CASE WHEN s.special_2m=1 AND s.CLI_ID IS NOT NULL AND p.CLI_ID IS NULL
                        THEN 1 ELSE 0 END AS is_new_client,
                   ISNULL(sa.new_money_status,0) AS special_new_money_status
            FROM @W3_Src s
            LEFT JOIN @W3_Prior p ON p.WeekNo=s.WeekNo AND p.CLI_ID=s.CLI_ID
            LEFT JOIN @W3_Allocation sa ON sa.WeekNo=s.WeekNo AND sa.CON_ID=s.CON_ID
            LEFT JOIN @W3_Attr a ON a.CON_ID=s.CON_ID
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
            WHERE s.WeekNo=@WeekNo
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
        INSERT INTO @W3_Agg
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
        INSERT INTO @W3_Raw
        SELECT
            a.bucket_code,
            a.segment_name,
            CAST(a.segment_vol / 1000000000.0 AS decimal(18,6)),
            CAST(a.segment_vol * 1.0 / NULLIF(t.grand_total,0)
                 AS decimal(18,4)),
            CAST(a.weighted_rate_sum / NULLIF(a.segment_vol,0)
                 AS decimal(9,6))
        FROM @W3_Agg a
        CROSS JOIN (
            SELECT SUM(segment_vol) AS grand_total
            FROM @W3_Agg
            WHERE is_total = 0
        ) t;
        DELETE FROM @W3_Agg;

        /* =================================================
           7.1. ПРОВЕРКА ЧЕРЕЗ v1.6
           ================================================= */
        IF @VerifyFirstWeek = 1
           AND @WeekNo = 1
           AND @DateFrom >= @Promo15From
        BEGIN
            INSERT INTO @W3_Reference
            SELECT
                Bucket,
                Segment,
                SegmentVolume,
                SegmentSharePct,
                ClientRate
            FROM ALM_TEST.reports.
                [fn_NewAttractionVolumes_forDimaMASS_v1.6]
                (@DateTo,@DateFrom,@DateTo,0)
            OPTION (MAXDOP 1, RECOMPILE);
            IF EXISTS (
                SELECT r.* FROM @W3_Raw r
                WHERE r.Segment = N'Итого'
                   OR NOT EXISTS (
                       SELECT 1
                       FROM @W3_Raw a
                       WHERE a.Bucket = r.Bucket
                         AND a.Segment = N'Авансовый вклад'
                   )
                EXCEPT
                SELECT r.* FROM @W3_Reference r
                WHERE r.Segment = N'Итого'
                   OR NOT EXISTS (
                       SELECT 1
                       FROM @W3_Raw a
                       WHERE a.Bucket = r.Bucket
                         AND a.Segment = N'Авансовый вклад'
                   )
            )
            OR EXISTS (
                SELECT r.* FROM @W3_Reference r
                WHERE r.Segment = N'Итого'
                   OR NOT EXISTS (
                       SELECT 1
                       FROM @W3_Raw a
                       WHERE a.Bucket = r.Bucket
                         AND a.Segment = N'Авансовый вклад'
                   )
                EXCEPT
                SELECT r.* FROM @W3_Raw r
                WHERE r.Segment = N'Итого'
                   OR NOT EXISTS (
                       SELECT 1
                       FROM @W3_Raw a
                       WHERE a.Bucket = r.Bucket
                         AND a.Segment = N'Авансовый вклад'
                   )
            )
            BEGIN
                DELETE FROM @W3_Result;
                RETURN;
            END;
            DELETE FROM @W3_Reference;
        END;

        /* =================================================
           7.2. ОБЪЕДИНЕНИЕ КАТЕГОРИЙ ЗА НЕДЕЛЮ
           ================================================= */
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
            FROM @W3_Raw
        )
        INSERT INTO @W3_Mapped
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
        INSERT INTO @W3_Result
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
        FROM @W3_Mapped
        GROUP BY Segment
        OPTION (MAXDOP 1, RECOMPILE);
        DELETE FROM @W3_Raw;
        DELETE FROM @W3_Mapped;

        -- Плановые и досрочные объединяются без задвоения.
        INSERT INTO @W3_Result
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
        FROM @W3_ExitBase b
        WHERE b.WeekNo=@WeekNo AND (b.is_planned = 1
           OR EXISTS (
               SELECT 1
               FROM @W3_Early e
               WHERE e.WeekNo=b.WeekNo AND e.CLI_ID = b.CLI_ID
                 AND e.CON_ID = b.CON_ID
           ))
        OPTION (MAXDOP 1, RECOMPILE);
        SET @WeekNo += 1;
    END;
    RETURN;
END;

GO

/*
    Отдельный вызов для Power Query или SSMS после обновления.

SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ
     (DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT)
ORDER BY WeekEnd DESC, Segment;
*/
