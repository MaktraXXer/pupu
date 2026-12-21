USE [ALM_TEST];
SET NOCOUNT ON;

/*
   Открытия MASS + PRIVATE. Выполнить целиком как один пакет.
   Основа — обе функции Weekly_PQ из выгрузки от 21.12.2026.
   Отчётный период один, даты включительны. Объекты базы не меняются.
   WeekStart и WeekEnd оставлены для совместимости с исходной выгрузкой.
*/
DECLARE @DateFrom date = '20261201';
DECLARE @DateTo   date = '20261216';

DECLARE @IncludeClosed bit = 1;   -- 0 для одних открытий, без расчёта закрытий
DECLARE @ShowSeparate  bit = 0;   -- 1 дополнительно выводит MASS и PRIVATE раздельно

DECLARE @BaseDate date = DATEADD(day, -1, @DateFrom);
DECLARE @MergePnsMpl bit = 1;     -- MASS, как при DEFAULT
DECLARE @ExcludeMP bit = 1;       -- PRIVATE, как при DEFAULT
DECLARE @Promo15From date = '20261001';
DECLARE @ClientBatchSize int = 3000;
DECLARE @BatchNo int, @BatchCount int;

IF @DateFrom IS NULL OR @DateTo IS NULL OR @DateFrom > @DateTo
    THROW 50101, N'Проверьте границы периода.', 1;

/* В PRIVATE нельзя молча обрезать начало запрошенного периода. */
DECLARE @FirstBaseDate date;
SELECT @FirstBaseDate = MIN(CAST(start_date AS date))
FROM ALM_TEST.alm_history.base_rates WITH (NOLOCK)
WHERE [customer segment] = 'private'
OPTION (MAXDOP 1);
IF @FirstBaseDate IS NULL OR @FirstBaseDate > @DateFrom
BEGIN
    DECLARE @Reason nvarchar(500) = CONCAT(
        N'Проверьте ALM_TEST.alm_history.base_rates для PRIVATE. Первая дата — ',
        COALESCE(CONVERT(nvarchar(10), @FirstBaseDate, 104), N'нет данных'),
        N'. Для полного отчёта нужна история с ', CONVERT(nvarchar(10), @DateFrom, 104),
        N' или раньше. Период не сокращён.');
    THROW 50102, @Reason, 1;
END;

/* Сохраняем исходные числители и знаменатели до округления в млрд. */
DECLARE @CloseTotals TABLE
(
    Business varchar(7) NOT NULL PRIMARY KEY,
    VolumeRub decimal(38,2) NOT NULL,
    WeightedRateSum decimal(38,10),
    RateVolume decimal(38,2),
    WeightedTermSum decimal(38,2)
);

/* ==================== MASS ==================== */
DECLARE @W3_Result TABLE
(
      WeekStart date
    , WeekEnd date
    , Segment nvarchar(100)
    , SegmentVolume decimal(18,6)
    , SegmentSharePct decimal(18,4)
    , ClientRate decimal(9,6)
    , WeightedTerm decimal(12,2)
);
/* =====================================================
   ТАБЛИЦЫ ПРИВЛЕЧЕНИЙ
  ===================================================== */
DECLARE @W3_Src TABLE (is_advance int NOT NULL,
    CON_ID decimal(18,0),
    CLI_ID decimal(18,0),
    OUT_RUB decimal(20,2),
    PROD_NAME_res nvarchar(300) COLLATE Cyrillic_General_CI_AS,
    termdays decimal(18,0),
    rate_con decimal(18,10),
    conv nvarchar(100) COLLATE Cyrillic_General_CI_AS,
    dt_open date,
    is_mp int,
    special_2m int
);
DECLARE @W3_Special TABLE
(
    CON_ID decimal(18,0) NOT NULL,
    CLI_ID decimal(18,0) NOT NULL,
    dt_open date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID, dt_open, CON_ID)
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
    CLI_ID numeric(19,0) NOT NULL PRIMARY KEY CLUSTERED,
    BatchNo int NOT NULL,
    INDEX IX_PriorBatch NONCLUSTERED (BatchNo, CLI_ID)
);
DECLARE @W3_Open TABLE
(
    CON_ID decimal(18,0) NOT NULL,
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
    month_start date,
    prev_start date,
    max_open date
);
DECLARE @W3_Allocation TABLE
(
    CON_ID decimal(18,0) NOT NULL,
    new_money_status int,
    INDEX IX_Allocation NONCLUSTERED
        (CON_ID, new_money_status)
);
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
/* =====================================================
   ТАБЛИЦЫ ДЛЯ ВЫХОДОВ
  ===================================================== */
DECLARE @W3_ExitBase TABLE
(
    CLI_ID decimal(18,0),
    CON_ID decimal(18,0),
    OUT_RUB decimal(20,2),
    rate_con decimal(18,10),
    Bucket decimal(18,0),
    dt_close_plan date,
    is_planned int,
    INDEX IX_ExitBase NONCLUSTERED (CLI_ID, CON_ID)
);
DECLARE @W3_ExitMissing TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    CON_ID decimal(18,0) NOT NULL,
    dt_close_plan date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID, CON_ID)
);
DECLARE @W3_Early TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    CON_ID decimal(18,0) NOT NULL,
    dt_close_fact date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID, CON_ID)
);

/* =================================================
   1. НОВЫЕ ПРИВЛЕЧЕНИЯ
  ================================================= */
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
)
INSERT INTO @W3_Src
SELECT
    CASE
        WHEN v.PROD_ID = 347
          OR v.PROD_NAME_res = N'Российский Капитал VIP'
          OR v.PROD_ID = 3459
          OR v.PROD_NAME_RES = N'Процент на старте'
        THEN 1 ELSE 0
    END AS is_advance,
      v.CON_ID
    , v.CLI_ID
    , v.OUT_RUB
    , v.PROD_NAME_res
    , v.termdays
    , v.rate_con
    , v.conv
    , CAST(v.dt_open AS date)
    , CASE
        WHEN mp.prod_name_res IS NOT NULL THEN 1
        ELSE 0
      END
    , CASE
        WHEN v.dt_open >= @Promo15From
         AND v.termdays BETWEEN 45 AND 70
         AND ISNULL(v.conv,'AT_THE_END') = 'AT_THE_END'
         AND ABS(v.rate_con - 0.1500) <= 0.0005
            THEN 1
        ELSE 0
      END
FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)
LEFT JOIN mp_list mp
    ON mp.prod_name_res = v.PROD_NAME_res
WHERE v.DT_REP = @DateTo
  AND v.dt_open >= @DateFrom
  AND v.dt_open < DATEADD(day,1,@DateTo)
  AND v.section_name = N'Срочные'
  AND v.block_name = N'Привлечение ФЛ'
  AND v.ap = N'Пассив'
  AND v.od_flag = 1
  AND v.cur = '810'
  AND v.OUT_RUB > 0
  AND ISNULL(v.is_floatrate,0) = 0
  AND v.rate_con IS NOT NULL
  AND v.termdays BETWEEN 28 AND 1830
  AND NOT EXISTS
  (
      SELECT 1
      FROM LIQUIDITY.liq.man_FloatContracts fc
          WITH (NOLOCK)
      WHERE fc.CON_ID = v.CON_ID
  )
  AND (
      v.TSegmentName IS NULL
      OR v.TSegmentName <> N'ДЧБО'
  )
  AND (
      v.PROD_NAME_res IS NULL
      OR v.PROD_NAME_res NOT IN (
          N'Классический',
          N'Привилегия',
          N'Достояние',
          N'Достояние без опций',
          N'Достояние с пополнением и снятием',
          N'Достояние (перем.ст.) без опций',
          N'Достояние (перем.ст.) с пополнением и снятием'
      )
  )
OPTION (MAXDOP 1, RECOMPILE);
/* =================================================
   2. ПРОМО 15% И ИСТОРИЯ КЛИЕНТОВ
  ================================================= */
INSERT INTO @W3_Special
SELECT DISTINCT
    CON_ID, CLI_ID, dt_open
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
    SELECT
        h.CLI_ID,
        h.CON_ID,
        MIN(CAST(h.DT_OPEN AS date))
    FROM LIQUIDITY.liq.DepositContract_all h
        WITH (NOLOCK)
    JOIN (
        SELECT DISTINCT CLI_ID
        FROM @W3_Special
    ) sc ON sc.CLI_ID = h.CLI_ID
    WHERE h.DT_OPEN IS NOT NULL
      AND h.DT_OPEN < DATEADD(day,1,@DateTo)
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
END;
INSERT INTO @W3_Prior
SELECT
    CLI_ID,
    CAST(
        (ROW_NUMBER() OVER (ORDER BY CLI_ID)-1)
        / @ClientBatchSize + 1
        AS int
    )
FROM @W3_History
WHERE dt_open < @DateFrom
GROUP BY CLI_ID
OPTION (MAXDOP 1, RECOMPILE);
SELECT @BatchCount = ISNULL(MAX(BatchNo),0)
FROM @W3_Prior;
SET @BatchNo = 1;
/* =================================================
   3. НОВЫЕ ДЕНЬГИ: ИСТОРИЧЕСКИЕ БАЛАНСЫ
  ================================================= */
WHILE @BatchNo <= @BatchCount
BEGIN
    INSERT INTO @W3_Open
    SELECT
        s.CON_ID,
        s.CLI_ID,
        s.dt_open,
        CAST(ISNULL(b.open_balance,0) AS decimal(28,6))
    FROM @W3_Special s
    JOIN @W3_Prior p
        ON p.CLI_ID = s.CLI_ID
       AND p.BatchNo = @BatchNo
    OUTER APPLY
    (
        SELECT
            SUM(CAST(b.OUT_RUB AS decimal(28,6)))
                AS open_balance
        FROM LIQUIDITY.liq.DepositContract_Saldo b
            WITH (NOLOCK)
        WHERE b.CON_ID = s.CON_ID
          AND b.DT_FROM < DATEADD(day,1,s.dt_open)
          AND (b.DT_TO IS NULL OR b.DT_TO >= s.dt_open)
          AND b.OUT_RUB IS NOT NULL
    ) b
    OPTION (MAXDOP 1, RECOMPILE);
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
        s.CON_ID,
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
DELETE FROM @W3_History;
DELETE FROM @W3_Special;
/* =================================================
   4. КЛАССИФИКАЦИЯ ПРИВЛЕЧЕНИЙ
  ================================================= */
;WITH joined AS
(
    SELECT
        s.*,
        d.dict_match,
        a.[Нов],
        a.[НДП],
        a.[НДМ],
        a.[Мпл],
        a.[Пнс],
        a.[От1],
        a.[Пк2],
        CASE
            WHEN s.special_2m = 1
             AND s.CLI_ID IS NOT NULL
             AND p.CLI_ID IS NULL
                THEN 1
            ELSE 0
        END AS is_new_client,
        ISNULL(sa.new_money_status,0)
            AS special_new_money_status
    FROM @W3_Src s
    LEFT JOIN @W3_Prior p
        ON p.CLI_ID = s.CLI_ID
    LEFT JOIN @W3_Allocation sa
        ON sa.CON_ID = s.CON_ID
    OUTER APPLY
    (
        SELECT TOP (1)
            a.[Нов],a.[НДП],a.[НДМ],
            a.[Мпл],a.[Пнс],a.[От1],a.[Пк2]
        FROM ALM.ehd.attr_DepoFLConditions a
            WITH (NOLOCK)
        WHERE a.CON_ID = s.CON_ID
          AND s.is_mp = 0
        ORDER BY a.DT_UPDATE DESC,a.loaddate DESC
    ) a
    OUTER APPLY
    (
        SELECT TOP (1) 1 AS dict_match
        FROM ALM_TEST.WORK.promo_new_money_rate_dict d
            WITH (NOLOCK)
        WHERE s.is_mp = 0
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
),
matched AS
(
    SELECT
        j.*,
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
    FROM joined j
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
DELETE FROM @W3_Src;
DELETE FROM @W3_Prior;
DELETE FROM @W3_Allocation;

-- Отдельная выгрузка повторяет округление исходной функции.
IF @ShowSeparate = 1
BEGIN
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
    /* =================================================
       6. МАППИНГ И АГРЕГАЦИЯ ЗА ПЕРИОД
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
END;

IF @IncludeClosed = 1
BEGIN
    /* =================================================
       7. ВКЛАДЫ НА НАЧАЛО ПЕРИОДА
       Плановые и потенциально досрочные выходы
      ================================================= */
    INSERT INTO @W3_ExitBase
    SELECT
        v.CLI_ID,
        v.CON_ID,
        v.OUT_RUB,
        v.rate_con,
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
        END,
        CAST(v.DT_CLOSE_PLAN AS date),
        CASE
            WHEN v.DT_CLOSE >= @DateFrom
             AND v.DT_CLOSE < DATEADD(day,1,@DateTo)
                THEN 1
            ELSE 0
        END AS is_planned
    FROM ALM.ALM.vw_balance_rest_all v
    WHERE v.DT_REP = @BaseDate
      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0
      AND ISNULL(v.is_floatrate,0) = 0
      AND v.rate_con IS NOT NULL
      AND v.termdays BETWEEN 28 AND 1830
      AND NOT EXISTS (
          SELECT 1
          FROM LIQUIDITY.liq.man_FloatContracts fc
          WHERE fc.CON_ID = v.CON_ID
      )
      AND (
          v.TSegmentName IS NULL
          OR v.TSegmentName <> N'ДЧБО'
      )
      AND (
          v.PROD_NAME_res IS NULL
          OR v.PROD_NAME_res NOT IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
      )
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       8. ДОГОВОРЫ, ИСЧЕЗНУВШИЕ С БАЛАНСА
       Сначала отбираем потенциальных досрочников.
       Историю LIQUIDITY читаем только по ним.
      ================================================= */
    ;WITH candidates AS
    (
        SELECT
            CLI_ID,
            CON_ID,
            MIN(dt_close_plan) AS dt_close_plan
        FROM @W3_ExitBase
        WHERE CLI_ID IS NOT NULL
          AND CON_ID IS NOT NULL
        GROUP BY CLI_ID,CON_ID
        HAVING MIN(dt_close_plan) > @DateFrom
           /* Исключаем неоднозначные плановые даты */
           AND MIN(dt_close_plan) = MAX(dt_close_plan)
           AND COUNT_BIG(dt_close_plan) = COUNT_BIG(*)
    )
    INSERT INTO @W3_ExitMissing
    SELECT
        c.CLI_ID,
        c.CON_ID,
        c.dt_close_plan
    FROM candidates c
    WHERE NOT EXISTS
    (
        SELECT 1
        FROM ALM.ALM.vw_balance_rest_all e
        WHERE e.DT_REP = @DateTo
          AND e.CLI_ID = c.CLI_ID
          AND e.CON_ID = c.CON_ID
          AND e.section_name = N'Срочные'
          AND e.block_name = N'Привлечение ФЛ'
          AND e.ap = N'Пассив'
          AND e.od_flag = 1
          AND e.cur = '810'
          AND e.OUT_RUB > 0
          /* Здесь намеренно нет фильтра MASS.
             Если договор перешел в PRIVATE,
             стал плавающим или изменил признаки,
             не считаем его закрытым. */
    )
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       9. ФАКТИЧЕСКИЕ ДОСРОЧНЫЕ ЗАКРЫТИЯ
      ================================================= */
    ;WITH history_dates AS
    (
        SELECT
            c.CLI_ID,
            c.CON_ID,
            c.dt_close_plan,
            MIN(CAST(h.DT_CLOSE AS date)) AS close_min,
            MAX(CAST(h.DT_CLOSE AS date)) AS close_max
        FROM @W3_ExitMissing c
        JOIN LIQUIDITY.liq.DepositContract_all h
            ON h.CLI_ID = c.CLI_ID
           AND h.CON_ID = c.CON_ID
        WHERE h.cli_short_name = N'ФЛ'
          AND h.cur = 'RUR'
          AND h.DT_CLOSE IS NOT NULL
        GROUP BY
            c.CLI_ID,
            c.CON_ID,
            c.dt_close_plan
    )
    INSERT INTO @W3_Early
    SELECT
        CLI_ID,
        CON_ID,
        close_max
    FROM history_dates
    WHERE close_min = close_max
      AND close_max BETWEEN @DateFrom AND @DateTo
      AND close_max < dt_close_plan
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       10. ПЛАНОВЫЕ И ДОСРОЧНЫЕ ВЫХОДЫ
       Досрочные имеют приоритет.
       Один договор не попадет в обе категории.
      ================================================= */
    INSERT INTO @CloseTotals
    SELECT
        'MASS',
        ISNULL(SUM(CAST(b.OUT_RUB AS decimal(24,2))),0),
        SUM(CAST(b.OUT_RUB AS decimal(24,2)) * CAST(b.rate_con AS decimal(12,8))),
        SUM(CASE WHEN b.rate_con IS NOT NULL
                 THEN CAST(b.OUT_RUB AS decimal(24,2)) ELSE 0 END),
        SUM(CAST(b.OUT_RUB AS decimal(24,2)) * CAST(b.Bucket AS decimal(10,0)))
    FROM @W3_ExitBase b
    WHERE b.is_planned = 1
       OR EXISTS (
           SELECT 1
           FROM @W3_Early e
           WHERE e.CLI_ID = b.CLI_ID
             AND e.CON_ID = b.CON_ID
       )
    OPTION (MAXDOP 1, RECOMPILE);
    DELETE FROM @W3_ExitBase;
    DELETE FROM @W3_ExitMissing;
    DELETE FROM @W3_Early;

    IF @ShowSeparate = 1
        INSERT INTO @W3_Result
        SELECT @DateFrom, @DateTo, N'Закрытые вклады',
               CAST(VolumeRub / 1000000000.0 AS decimal(18,6)),
               CAST(NULL AS decimal(18,4)),
               CAST(WeightedRateSum / NULLIF(RateVolume,0) AS decimal(9,6)),
               CAST(WeightedTermSum / NULLIF(VolumeRub,0) AS decimal(12,2))
        FROM @CloseTotals WHERE Business = 'MASS';
END;

/* ==================== PRIVATE ==================== */
DECLARE @PR_Result TABLE
(
      WeekStart date
    , WeekEnd date
    , Segment nvarchar(100)
    , SegmentVolume decimal(18,6)
    , SegmentSharePct decimal(18,4)
    , ClientRate decimal(9,6)
    , WeightedTerm decimal(12,2)
);
/* =====================================================
   СПРАВОЧНИК МАРКЕТПЛЕЙСОВ
  ===================================================== */
DECLARE @MP TABLE
(
    prod_name_res nvarchar(300)
        COLLATE Cyrillic_General_CI_AS PRIMARY KEY
);
INSERT INTO @MP
SELECT DISTINCT
    m.prod_name_res COLLATE Cyrillic_General_CI_AS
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
) m(prod_name_res);
/* =====================================================
   ТАБЛИЦЫ ПРИВЛЕЧЕНИЙ
   ===================================================== */
DECLARE @PR_Joined TABLE (is_advance int NOT NULL,
    CON_ID decimal(18,0),
    CLI_ID decimal(18,0),
    OUT_RUB decimal(20,2),
    termdays decimal(18,0),
    rate_con decimal(18,10),
    dt_open date,
    is_float int,
    is_promo int,
    base_rate numeric(24,13)
);
DECLARE @PR_Promo TABLE
(
    CON_ID decimal(18,0) NOT NULL,
    CLI_ID decimal(18,0) NOT NULL,
    dt_open date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID,dt_open,CON_ID)
);
DECLARE @PR_History TABLE
(
    CLI_ID numeric(19,0) NOT NULL,
    CON_ID numeric(19,0) NOT NULL,
    dt_open date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID,CON_ID)
);
DECLARE @PR_Prior TABLE
(
    CLI_ID numeric(19,0) NOT NULL PRIMARY KEY CLUSTERED,
    BatchNo int NOT NULL,
    INDEX IX_PR_PriorBatch NONCLUSTERED (BatchNo,CLI_ID)
);
DECLARE @PR_Open TABLE
(
    CON_ID decimal(18,0) NOT NULL,
    CLI_ID decimal(18,0) NOT NULL,
    dt_open date NOT NULL,
    open_amount decimal(28,6),
    PRIMARY KEY CLUSTERED (CLI_ID,dt_open,CON_ID)
);
DECLARE @PR_Days TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    dt_open date NOT NULL,
    total_open_amount decimal(38,6),
    PRIMARY KEY CLUSTERED (CLI_ID,dt_open)
);
DECLARE @PR_Windows TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    month_start date,
    prev_start date,
    max_open date
);
DECLARE @PR_Allocation TABLE
(
    CON_ID decimal(18,0) NOT NULL,
    new_money_status int,
    INDEX IX_PR_Allocation NONCLUSTERED
        (CON_ID,new_money_status)
);
DECLARE @PR_Agg TABLE
(
    bucket_code decimal(18,0),
    segment_name nvarchar(100) COLLATE DATABASE_DEFAULT,
    is_total tinyint,
    segment_vol decimal(38,2),
    weighted_rate_sum decimal(38,10),
    rate_volume decimal(38,2)
);
DECLARE @PR_Raw TABLE
(
    Bucket decimal(18,0),
    Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
    SegmentVolume decimal(18,6),
    SegmentSharePct decimal(18,4),
    ClientRate decimal(9,6)
);
DECLARE @PR_Mapped TABLE
(
    Bucket decimal(18,0),
    Segment nvarchar(100) COLLATE DATABASE_DEFAULT,
    SegmentVolume decimal(18,6),
    SegmentSharePct decimal(18,4),
    ClientRate decimal(9,6)
);
/* =====================================================
   ТАБЛИЦЫ ЗАКРЫВАЮЩИХСЯ ВКЛАДОВ
  ===================================================== */
DECLARE @PR_ExitBase TABLE
(
    CLI_ID decimal(18,0),
    CON_ID decimal(18,0),
    OUT_RUB decimal(20,2),
    rate_con decimal(18,10),
    Bucket decimal(18,0),
    dt_close_plan date,
    is_planned int,
    INDEX IX_PR_ExitBase NONCLUSTERED (CLI_ID,CON_ID)
);
DECLARE @PR_ExitMissing TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    CON_ID decimal(18,0) NOT NULL,
    dt_close_plan date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID,CON_ID)
);
DECLARE @PR_Early TABLE
(
    CLI_ID decimal(18,0) NOT NULL,
    CON_ID decimal(18,0) NOT NULL,
    dt_close_fact date NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID,CON_ID)
);

/* =================================================
   1. НОВЫЕ ПРИВЛЕЧЕНИЯ
   ================================================= */
;WITH src AS
(
    SELECT
        CASE
            WHEN v.PROD_ID = 347
              OR v.PROD_NAME_res = N'Российский Капитал VIP'
              OR v.PROD_ID = 3459
              OR v.PROD_NAME_RES = N'Процент на старте'
            THEN 1 ELSE 0
        END AS is_advance,
        v.CON_ID,
        v.CLI_ID,
        v.OUT_RUB,
        v.termdays,
        v.rate_con,
        v.conv,
        CAST(v.dt_open AS date) AS dt_open,
        CASE
            WHEN ISNULL(v.is_floatrate,0) = 1
              OR v.PROD_NAME_res LIKE N'Достояние (перем.ст.)%'
              OR EXISTS (
                  SELECT 1
                  FROM LIQUIDITY.liq.man_FloatContracts fc
                      WITH (NOLOCK)
                  WHERE fc.CON_ID = v.CON_ID
              )
            THEN 1 ELSE 0
        END AS is_float,
        CASE
            WHEN v.dt_open >= @Promo15From
             AND v.termdays BETWEEN 45 AND 70
             AND ISNULL(v.conv,'AT_THE_END') = 'AT_THE_END'
             AND ABS(v.rate_con - 0.1500) <= 0.0005
            THEN 1 ELSE 0
        END AS special_15,
        CASE
            WHEN v.termdays BETWEEN 26 AND 44 THEN 31
            WHEN v.termdays BETWEEN 45 AND 70 THEN 61
            WHEN v.termdays BETWEEN 85 AND 119 THEN 91
            WHEN v.termdays BETWEEN 120 AND 140 THEN 122
            WHEN v.termdays BETWEEN 141 AND 170 THEN 151
            WHEN v.termdays BETWEEN 175 AND 200 THEN 181
            WHEN v.termdays BETWEEN 201 AND 230 THEN 212
            WHEN v.termdays BETWEEN 231 AND 250 THEN 243
            WHEN v.termdays BETWEEN 251 AND 290 THEN 274
            WHEN v.termdays BETWEEN 340 AND 405 THEN 367
            WHEN v.termdays BETWEEN 540 AND 621 THEN 550
            WHEN v.termdays BETWEEN 720 AND 763 THEN 730
            WHEN v.termdays BETWEEN 1090 AND 1140 THEN 1100
            WHEN v.termdays BETWEEN 1450 AND 1475 THEN 1460
            WHEN v.termdays BETWEEN 1795 AND 1830 THEN 1825
            ELSE v.termdays
        END AS base_term
    FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)
    WHERE v.DT_REP = @DateTo
      AND v.dt_open >= @DateFrom
      AND v.dt_open < DATEADD(day,1,@DateTo)
      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0
      AND v.termdays BETWEEN 28 AND 1830
      AND (
          v.TSegmentName = N'ДЧБО'
          OR v.PROD_NAME_res IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
      )
      AND (
          @ExcludeMP = 0
          OR NOT EXISTS (
              SELECT 1
              FROM @MP mp
              WHERE mp.prod_name_res =
                  v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS
          )
      )
)
INSERT INTO @PR_Joined SELECT s.is_advance,
    s.CON_ID,
    s.CLI_ID,
    s.OUT_RUB,
    s.termdays,
    s.rate_con,
    s.dt_open,
    s.is_float,
    CASE
        WHEN s.special_15 = 1
          OR d.term_bucket IS NOT NULL
        THEN 1 ELSE 0
    END,
    CASE
        WHEN b.base_rate_raw > 1
            THEN b.base_rate_raw / 100.0
        ELSE b.base_rate_raw
    END
FROM src s
OUTER APPLY
(
    SELECT TOP (1) d.term_bucket
    FROM ALM_TEST.WORK.promo_new_money_rate_dict d
        WITH (NOLOCK)
    WHERE s.is_float = 0
      AND s.dt_open BETWEEN d.date_from AND d.date_to
      AND s.termdays BETWEEN d.term_min AND d.term_max
      AND d.conv_type =
          CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
               THEN 'AT_THE_END'
               ELSE 'NOT_AT_THE_END'
          END
      AND s.OUT_RUB BETWEEN d.amount_from AND d.amount_to
      AND ABS(s.rate_con - d.promo_rate) <= 0.0005
    ORDER BY d.id DESC
) d
OUTER APPLY
(
    SELECT TOP (1)
        TRY_CONVERT(decimal(18,8),b.[rate]) AS base_rate_raw
    FROM ALM_TEST.alm_history.base_rates b WITH (NOLOCK)
    WHERE s.is_float = 0
      AND b.[customer segment] = 'private'
      AND TRY_CONVERT(int,b.[term]) = s.base_term
      AND b.[convention] =
          CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
               THEN 'at the end'
               ELSE 'every month'
          END
      AND b.start_date <= s.dt_open
      AND (
          b.end_date IS NULL
          OR b.end_date >= s.dt_open
      )
    ORDER BY b.start_date DESC
) b
OPTION (MAXDOP 1, RECOMPILE);
IF EXISTS (
    SELECT 1 FROM @PR_Joined
    WHERE is_advance = 0 AND is_float = 0 AND is_promo = 0
      AND rate_con IS NOT NULL AND base_rate IS NULL
)
    PRINT N'Внимание. Для части вкладов PRIVATE нет сопоставимой базовой ставки. Как в Weekly_PQ, они отнесены к базовой ставке.';

/* =================================================
   2. ПРОМО И ИСТОРИЯ КЛИЕНТОВ
   ================================================= */
INSERT INTO @PR_Promo
SELECT DISTINCT
    CON_ID,
    CLI_ID,
    dt_open
FROM @PR_Joined
WHERE is_float = 0 AND is_promo = 1 AND is_advance = 0
  AND CLI_ID IS NOT NULL
  AND CON_ID IS NOT NULL
OPTION (MAXDOP 1, RECOMPILE);
IF EXISTS (SELECT 1 FROM @PR_Promo)
BEGIN
    INSERT INTO @PR_History
    SELECT
        h.CLI_ID,
        h.CON_ID,
        MIN(CAST(h.DT_OPEN AS date))
    FROM LIQUIDITY.liq.DepositContract_all h
        WITH (NOLOCK)
    INNER JOIN (
        SELECT DISTINCT CLI_ID
        FROM @PR_Promo
    ) pc
        ON pc.CLI_ID = h.CLI_ID
    WHERE h.DT_OPEN IS NOT NULL
      AND h.DT_OPEN < DATEADD(day,1,@DateTo)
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
    GROUP BY
        h.CLI_ID,
        h.CON_ID
    OPTION (MAXDOP 1, RECOMPILE);
END;
INSERT INTO @PR_Prior
SELECT
    CLI_ID,
    CAST(
        (ROW_NUMBER() OVER (ORDER BY CLI_ID)-1)
        / @ClientBatchSize + 1
        AS int
    ) AS BatchNo
FROM @PR_History
WHERE dt_open < @DateFrom
GROUP BY CLI_ID
OPTION (MAXDOP 1, RECOMPILE);
SELECT @BatchCount = ISNULL(MAX(BatchNo),0)
FROM @PR_Prior;
SET @BatchNo = 1;
/* =================================================
   3. ОПРЕДЕЛЕНИЕ НОВЫХ ДЕНЕГ
   ================================================= */
WHILE @BatchNo <= @BatchCount
BEGIN
    INSERT INTO @PR_Open
    SELECT
        p.CON_ID,
        p.CLI_ID,
        p.dt_open,
        CAST(
            ISNULL(s.open_balance,0)
            AS decimal(28,6)
        )
    FROM @PR_Promo p
    INNER JOIN @PR_Prior pc
        ON pc.CLI_ID = p.CLI_ID
       AND pc.BatchNo = @BatchNo
    OUTER APPLY
    (
        SELECT
            SUM(CAST(s.OUT_RUB AS decimal(28,6)))
                AS open_balance
       FROM LIQUIDITY.liq.DepositContract_Saldo s
            WITH (NOLOCK)
        WHERE s.CON_ID = p.CON_ID
          AND s.DT_FROM < DATEADD(day,1,p.dt_open)
          AND (
              s.DT_TO IS NULL
              OR s.DT_TO >= p.dt_open
          )
          AND s.OUT_RUB IS NOT NULL
    ) s
    OPTION (MAXDOP 1, RECOMPILE);
    INSERT INTO @PR_Days
    SELECT
        CLI_ID,
        dt_open,
        SUM(open_amount)
    FROM @PR_Open
    GROUP BY
        CLI_ID,
        dt_open
    OPTION (MAXDOP 1, RECOMPILE);
    INSERT INTO @PR_Windows
    SELECT
        CLI_ID,
        DATEFROMPARTS(
            YEAR(dt_open),
            MONTH(dt_open),
            1
        ),
        DATEADD(
            month,-1,
            DATEFROMPARTS(
                YEAR(dt_open),
                MONTH(dt_open),
                1
            )
        ),
        MAX(dt_open)
    FROM @PR_Days
    GROUP BY
        CLI_ID,
        YEAR(dt_open),
        MONTH(dt_open)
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
        FROM @PR_Windows w
        INNER JOIN @PR_History h
            ON h.CLI_ID = w.CLI_ID
           AND h.dt_open <= w.max_open
        INNER JOIN LIQUIDITY.liq.DepositContract_Saldo s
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
                        (
                            ISNULL(
                                CAST(s.DT_TO AS date),
                                w.max_open
                            )
                        ),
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
                        ELSE NULL
                    END,
                    -s.out_rub
                )
        ) e(event_date,delta)
        WHERE e.event_date IS NOT NULL
        UNION ALL
        SELECT
            CLI_ID,
            month_start,
            prev_start,
            CAST(0 AS decimal(28,6))
        FROM @PR_Windows
        UNION ALL
        SELECT
            CLI_ID,
            month_start,
            month_start,
            CAST(0 AS decimal(28,6))
        FROM @PR_Windows
        UNION ALL
        SELECT
            CLI_ID,
            DATEFROMPARTS(
                YEAR(dt_open),
                MONTH(dt_open),
                1
            ),
            dt_open,
            CAST(0 AS decimal(28,6))
        FROM @PR_Days
    ),
    event_agg AS
    (
        SELECT
            CLI_ID,
            month_start,
            event_date,
            SUM(delta) AS delta
        FROM saldo_events
        GROUP BY
            CLI_ID,
            month_start,
            event_date
    ),
    timeline AS
    (
        SELECT
            CLI_ID,
            month_start,
            event_date,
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
            CLI_ID,
            month_start,
            event_date,
            balance,
            MAX(
                CASE
                    WHEN event_date < month_start
                        THEN balance
                END
            ) OVER (
                PARTITION BY CLI_ID,month_start
            ) AS prev_month_peak,
            MAX(
                CASE
                    WHEN event_date >= month_start
                        THEN balance
                END
            ) OVER (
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
        FROM @PR_Days d
        LEFT JOIN timeline_stats t
            ON t.CLI_ID = d.CLI_ID
           AND t.month_start = DATEFROMPARTS(
               YEAR(d.dt_open),
               MONTH(d.dt_open),
               1
           )
           AND t.event_date = d.dt_open
    ),
    day_budget AS
    (
        SELECT
            CLI_ID,
            dt_open,
            total_open_amount,
            CASE
                WHEN total_open_amount <= 0
                    THEN 0
                WHEN balance_today <= comparison_peak
                    THEN 0
                WHEN balance_today - comparison_peak
                     >= total_open_amount
                    THEN total_open_amount
                ELSE balance_today - comparison_peak
            END AS new_money_budget
        FROM day_balances
    )
    INSERT INTO @PR_Allocation
    SELECT
        p.CON_ID,
        CASE
            WHEN p.open_amount <= 0
              OR d.total_open_amount <= 0
                THEN 0
            WHEN d.new_money_budget
                 >= d.total_open_amount - 0.01
                THEN 2
            WHEN d.new_money_budget > 0
                THEN 1
            ELSE 0
        END AS new_money_status
    FROM @PR_Open p
    INNER JOIN day_budget d
        ON d.CLI_ID = p.CLI_ID
       AND d.dt_open = p.dt_open
    OPTION (MAXDOP 1, RECOMPILE);
    DELETE FROM @PR_Open;
    DELETE FROM @PR_Days;
    DELETE FROM @PR_Windows;
    SET @BatchNo = @BatchNo + 1;
END;
DELETE FROM @PR_History;
DELETE FROM @PR_Promo;
/* =================================================
   4. КЛАССИФИКАЦИЯ PRIVATE
   ================================================= */
;WITH classified AS
(
    SELECT
        j.OUT_RUB,
        j.rate_con,
        CASE
            WHEN j.is_advance = 1 THEN N'Авансовый вклад'
            WHEN j.is_float = 1
                THEN N'Плавающая ставка'
            WHEN j.is_promo = 1
             AND j.CLI_ID IS NOT NULL
             AND pc.CLI_ID IS NULL
                THEN N'Новые клиенты'
            WHEN j.is_promo = 1
             AND a.new_money_status = 2
                THEN N'Новые деньги'
            WHEN j.is_promo = 1
             AND a.new_money_status = 1
                THEN N'Частично новые деньги'
            WHEN j.is_promo = 1
                THEN N'Промоставка на действующие деньги'
            WHEN j.rate_con > j.base_rate + 0.0000005
                THEN N'Выше базовой ставки'
            ELSE N'Базовая ставка или ниже'
        END AS segment_name,
        CASE
            WHEN j.termdays BETWEEN 26 AND 44 THEN 31
            WHEN j.termdays BETWEEN 45 AND 70 THEN 61
            WHEN j.termdays BETWEEN 85 AND 119 THEN 91
            WHEN j.termdays BETWEEN 120 AND 140 THEN 124
            WHEN j.termdays BETWEEN 141 AND 170 THEN 151
            WHEN j.termdays BETWEEN 175 AND 200 THEN 181
            WHEN j.termdays BETWEEN 201 AND 230 THEN 212
            WHEN j.termdays BETWEEN 231 AND 250 THEN 243
            WHEN j.termdays BETWEEN 251 AND 290 THEN 274
            WHEN j.termdays BETWEEN 340 AND 405 THEN 365
            WHEN j.termdays BETWEEN 540 AND 621 THEN 550
            WHEN j.termdays BETWEEN 720 AND 763 THEN 750
            WHEN j.termdays BETWEEN 1090 AND 1140 THEN 1100
            WHEN j.termdays BETWEEN 1450 AND 1475 THEN 1460
            WHEN j.termdays BETWEEN 1795 AND 1830 THEN 1825
            ELSE j.termdays
        END AS bucket_code
    FROM @PR_Joined j
    LEFT JOIN @PR_Prior pc
        ON pc.CLI_ID = j.CLI_ID
    LEFT JOIN @PR_Allocation a
        ON a.CON_ID = j.CON_ID
)
INSERT INTO @PR_Agg
SELECT
    bucket_code,
    CASE
        WHEN GROUPING(segment_name) = 1
            THEN N'Итого'
        ELSE segment_name
    END,
    GROUPING(segment_name),
    SUM(CAST(OUT_RUB AS decimal(24,2))),
    SUM(
        CASE
            WHEN rate_con IS NOT NULL
                THEN CAST(OUT_RUB AS decimal(24,2))
                   * CAST(rate_con AS decimal(12,8))
        END
    ),
    SUM(
        CASE
            WHEN rate_con IS NOT NULL
                THEN CAST(OUT_RUB AS decimal(24,2))
            ELSE 0
        END
    )
FROM classified
GROUP BY GROUPING SETS
(
    (bucket_code,segment_name),
    (bucket_code)
)
OPTION (MAXDOP 1, RECOMPILE);
DELETE FROM @PR_Joined;
DELETE FROM @PR_Prior;
DELETE FROM @PR_Allocation;

-- Отдельная выгрузка повторяет округление исходной функции.
IF @ShowSeparate = 1
BEGIN
    INSERT INTO @PR_Raw
    SELECT
        a.bucket_code,
        a.segment_name,
        CAST(
            a.segment_vol / 1000000000.0
            AS decimal(18,6)
        ),
        CAST(
            a.segment_vol * 1.0
            / NULLIF(t.grand_total,0)
            AS decimal(18,4)
        ),
        CAST(
            a.weighted_rate_sum
            / NULLIF(a.rate_volume,0)
            AS decimal(9,6)
        )
    FROM @PR_Agg a
    CROSS JOIN (
        SELECT SUM(segment_vol) AS grand_total
        FROM @PR_Agg
        WHERE is_total = 0
    ) t
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       6. ОБЪЕДИНЕНИЕ УДЕРЖАНИЯ И ИНДИВИДУАЛЬНЫХ
          СОГЛАСОВАНИЙ
       ================================================= */
    ;WITH mapped AS
    (
        SELECT
            Bucket,
            CASE
                WHEN Segment = N'Базовая ставка или ниже'
                    THEN N'Базовая ставка'
                WHEN Segment IN (
                    N'Выше базовой ставки',
                    N'Промоставка на действующие деньги'
                )
                    THEN N'Удержание'
                WHEN Segment IN (
                    N'Новые деньги',
                    N'Частично новые деньги'
                )
                    THEN N'Новые деньги'
                ELSE Segment
            END AS Segment,
            SegmentVolume,
            SegmentSharePct,
            ClientRate
        FROM @PR_Raw
    )
    INSERT INTO @PR_Mapped
    SELECT
        Bucket,
        Segment,
        CAST(
            SUM(SegmentVolume)
            AS decimal(18,6)
        ),
        CAST(
            SUM(SegmentSharePct)
            AS decimal(18,4)
        ),
        CAST(
            CASE
                WHEN COUNT(*) = 1
                    THEN MAX(ClientRate)
                ELSE SUM(SegmentVolume * ClientRate)
                     / NULLIF(SUM(SegmentVolume),0)
            END
            AS decimal(9,6)
        )
    FROM mapped
    GROUP BY
        Bucket,
        Segment
    OPTION (MAXDOP 1, RECOMPILE);
    INSERT INTO @PR_Result
    SELECT
        @DateFrom,
        @DateTo,
        Segment,
        CAST(
            SUM(SegmentVolume)
            AS decimal(18,6)
        ),
        CAST(
            SUM(SegmentSharePct)
            AS decimal(18,4)
        ),
        CAST(
            CAST(
                COALESCE(
                    SUM(SegmentVolume * ClientRate),0
                )
                AS decimal(30,12)
            )
            / NULLIF(
                CAST(SUM(SegmentVolume) AS decimal(28,6)),0
            )
            AS decimal(9,6)
        ),
        CAST(
            CAST(
                SUM(SegmentVolume * Bucket)
                AS decimal(30,10)
            )
            / NULLIF(
                CAST(SUM(SegmentVolume) AS decimal(28,6)),0
            )
            AS decimal(12,2)
        )
    FROM @PR_Mapped
    GROUP BY Segment
    OPTION (MAXDOP 1, RECOMPILE);
    DELETE FROM @PR_Raw;
    DELETE FROM @PR_Mapped;
END;

IF @IncludeClosed = 1
BEGIN
    /* =================================================
       7. БАЛАНС PRIVATE НА НАЧАЛО ПЕРИОДА
       ================================================= */
    INSERT INTO @PR_ExitBase
    SELECT
        v.CLI_ID,
        v.CON_ID,
        v.OUT_RUB,
        v.rate_con,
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
        END AS Bucket,
        CAST(v.DT_CLOSE_PLAN AS date),
        CASE
            WHEN v.DT_CLOSE >= @DateFrom
             AND v.DT_CLOSE < DATEADD(day,1,@DateTo)
                THEN 1 ELSE 0
        END AS is_planned
    FROM ALM.ALM.vw_balance_rest_all v
    WHERE v.DT_REP = @BaseDate
      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0
      AND v.termdays BETWEEN 28 AND 1830
      AND (
          v.TSegmentName = N'ДЧБО'
          OR v.PROD_NAME_res IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
      )
      AND (
          @ExcludeMP = 0
          OR NOT EXISTS (
              SELECT 1
              FROM @MP mp
              WHERE mp.prod_name_res =
                  v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS
          )
      )
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       8. ПОИСК ПОТЕНЦИАЛЬНЫХ ДОСРОЧНЫХ ЗАКРЫТИЙ
       ================================================= */
    ;WITH candidates AS
    (
        SELECT
            CLI_ID,
            CON_ID,
            MIN(dt_close_plan) AS dt_close_plan
        FROM @PR_ExitBase
        WHERE CLI_ID IS NOT NULL
          AND CON_ID IS NOT NULL
        GROUP BY
            CLI_ID,
            CON_ID
        HAVING MIN(dt_close_plan) > @DateFrom
           AND MIN(dt_close_plan) = MAX(dt_close_plan)
           AND COUNT_BIG(dt_close_plan) = COUNT_BIG(*)
    )
    INSERT INTO @PR_ExitMissing
    SELECT
        c.CLI_ID,
        c.CON_ID,
        c.dt_close_plan
    FROM candidates c
    WHERE NOT EXISTS
    (
        SELECT 1
        FROM ALM.ALM.vw_balance_rest_all e
        WHERE e.DT_REP = @DateTo
          AND e.CLI_ID = c.CLI_ID
          AND e.CON_ID = c.CON_ID
          AND e.section_name = N'Срочные'
          AND e.block_name = N'Привлечение ФЛ'
          AND e.ap = N'Пассив'
          AND e.od_flag = 1
          AND e.cur = '810'
          AND e.OUT_RUB > 0
          /* PRIVATE здесь намеренно не фильтруем:
             переход между сегментами не является закрытием. */
    )
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       9. ПРОВЕРКА ФАКТИЧЕСКОЙ ДАТЫ ЗАКРЫТИЯ
       ================================================= */
    ;WITH history_dates AS
    (
        SELECT
            c.CLI_ID,
            c.CON_ID,
            c.dt_close_plan,
            MIN(CAST(h.DT_CLOSE AS date)) AS close_min,
            MAX(CAST(h.DT_CLOSE AS date)) AS close_max
        FROM @PR_ExitMissing c
        INNER JOIN LIQUIDITY.liq.DepositContract_all h
            ON h.CLI_ID = c.CLI_ID
           AND h.CON_ID = c.CON_ID
        WHERE h.cli_short_name = N'ФЛ'
          AND h.cur = 'RUR'
          AND h.DT_CLOSE IS NOT NULL
        GROUP BY
            c.CLI_ID,
            c.CON_ID,
            c.dt_close_plan
    )
    INSERT INTO @PR_Early
    SELECT
        CLI_ID,
        CON_ID,
        close_max
    FROM history_dates
    WHERE close_min = close_max
      AND close_max BETWEEN @DateFrom AND @DateTo
      AND close_max < dt_close_plan
    OPTION (MAXDOP 1, RECOMPILE);
    /* =================================================
       10. ОБЩАЯ СТРОКА ЗАКРЫТЫХ ВКЛАДОВ
       Плановые + досрочные без задвоения.
       ================================================= */
    INSERT INTO @CloseTotals
    SELECT
        'PRIVATE',
        ISNULL(SUM(CAST(b.OUT_RUB AS decimal(24,2))),0),
        SUM(CAST(b.OUT_RUB AS decimal(24,2)) * CAST(b.rate_con AS decimal(12,8))),
        SUM(CASE WHEN b.rate_con IS NOT NULL
                 THEN CAST(b.OUT_RUB AS decimal(24,2)) ELSE 0 END),
        SUM(CAST(b.OUT_RUB AS decimal(24,2)) * CAST(b.Bucket AS decimal(10,0)))
    FROM @PR_ExitBase b
    WHERE b.is_planned = 1
       OR EXISTS (
           SELECT 1
           FROM @PR_Early e
           WHERE e.CLI_ID = b.CLI_ID
             AND e.CON_ID = b.CON_ID
       )
    OPTION (MAXDOP 1, RECOMPILE);
    DELETE FROM @PR_ExitBase;
    DELETE FROM @PR_ExitMissing;
    DELETE FROM @PR_Early;

    IF @ShowSeparate = 1
        INSERT INTO @PR_Result
        SELECT @DateFrom, @DateTo, N'Закрытые вклады',
               CAST(VolumeRub / 1000000000.0 AS decimal(18,6)),
               CAST(NULL AS decimal(18,4)),
               CAST(WeightedRateSum / NULLIF(RateVolume,0) AS decimal(9,6)),
               CAST(WeightedTermSum / NULLIF(VolumeRub,0) AS decimal(12,2))
        FROM @CloseTotals WHERE Business = 'PRIVATE';
END;

/* ==================== ОДИН ОБЩИЙ ОТЧЁТ ====================
   Категории берутся из двух CASE соответствующих Weekly_PQ.
   Строки Итого каждой функции исключены до сложения.
   Итог открытий и доли считаются по общему рублёвому объёму.
   Ставка взвешивается по объёму с известной ставкой, срок — по всему объёму.
*/
;WITH details AS
(
    SELECT
        a.bucket_code, a.segment_vol, a.weighted_rate_sum,
        a.segment_vol AS rate_volume,
        CASE
            WHEN a.segment_name = N'Остальные вклады'
                THEN N'Базовая ставка'
            WHEN a.segment_name IN (
                N'Автоматический механизм удержания',
                N'Другие вклады со ставкой новых денег',
                N'Новые деньги без справочника'
            )
                THEN N'Удержание'
            WHEN a.segment_name IN (
                N'Частично новые деньги',
                N'Новые деньги'
            )
                THEN N'Новые деньги'
            WHEN a.segment_name = N'Вклады ПНС и МПЛ'
             AND @MergePnsMpl = 1
                THEN N'Базовая ставка'
            WHEN a.segment_name = N'Вклады ПНС и МПЛ'
                THEN N'Пенсионеры и Маркетплейсы'
            ELSE a.segment_name
        END AS Segment
    FROM @W3_Agg AS a
    WHERE a.is_total = 0

    UNION ALL

    SELECT
        a.bucket_code, a.segment_vol, a.weighted_rate_sum,
        a.rate_volume,
        CASE
            WHEN a.segment_name = N'Базовая ставка или ниже'
                THEN N'Базовая ставка'
            WHEN a.segment_name IN (
                N'Выше базовой ставки',
                N'Промоставка на действующие деньги'
            )
                THEN N'Удержание'
            WHEN a.segment_name IN (
                N'Новые деньги',
                N'Частично новые деньги'
            )
                THEN N'Новые деньги'
            ELSE a.segment_name
        END AS Segment
    FROM @PR_Agg AS a
    WHERE a.is_total = 0
),
open_totals AS
(
    SELECT
        GROUPING(Segment) AS IsTotal,
        CASE WHEN GROUPING(Segment) = 1 THEN N'Итого Открытые'
             ELSE Segment END AS Segment,
        SUM(segment_vol) AS VolumeRub,
        SUM(weighted_rate_sum) AS WeightedRateSum,
        SUM(rate_volume) AS RateVolume,
        SUM(CAST(segment_vol AS decimal(24,2)) *
            CAST(bucket_code AS decimal(10,0))) AS WeightedTermSum
    FROM details
    GROUP BY ROLLUP(Segment)
    HAVING COUNT_BIG(*) > 0
),
report_rows AS
(
    SELECT
        IsTotal AS SortKey, Segment,
        CAST(VolumeRub / 1000000000.0 AS decimal(18,6)) AS SegmentVolume,
        CAST(VolumeRub / NULLIF(
            MAX(CASE WHEN IsTotal = 1 THEN VolumeRub END) OVER (), 0
        ) AS decimal(18,4)) AS SegmentSharePct,
        CAST(WeightedRateSum / NULLIF(RateVolume,0) AS decimal(9,6)) AS ClientRate,
        CAST(WeightedTermSum / NULLIF(VolumeRub,0) AS decimal(12,2)) AS WeightedTerm
    FROM open_totals

    UNION ALL

    SELECT
        2, N'Закрытые вклады',
        CAST(SUM(VolumeRub) / 1000000000.0 AS decimal(18,6)),
        CAST(NULL AS decimal(18,4)),
        CAST(SUM(WeightedRateSum) / NULLIF(SUM(RateVolume),0) AS decimal(9,6)),
        CAST(SUM(WeightedTermSum) / NULLIF(SUM(VolumeRub),0) AS decimal(12,2))
    FROM @CloseTotals
    HAVING COUNT_BIG(*) > 0
)
SELECT
    @DateFrom AS WeekStart, @DateTo AS WeekEnd,
    Segment, SegmentVolume, SegmentSharePct, ClientRate, WeightedTerm
FROM report_rows
ORDER BY SortKey, Segment
OPTION (MAXDOP 1, RECOMPILE);

IF @ShowSeparate = 1
BEGIN
    -- Вторая таблица — MASS, третья — PRIVATE. Заголовки итогов сохранены.
    SELECT WeekStart, WeekEnd, Segment, SegmentVolume,
           SegmentSharePct, ClientRate, WeightedTerm
    FROM @W3_Result ORDER BY WeekEnd DESC, Segment;

    SELECT WeekStart, WeekEnd, Segment, SegmentVolume,
           SegmentSharePct, ClientRate, WeightedTerm
    FROM @PR_Result ORDER BY WeekEnd DESC, Segment;
END;
