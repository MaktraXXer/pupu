USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @DateFrom date = '20260930';
DECLARE @DateTo date = '20261125';
DECLARE @DaysPerRun int = 2;
DECLARE @Done int = 0;
DECLARE @dt date;

IF OBJECT_ID('tempdb..#mc_bal') IS NULL
BEGIN
    CREATE TABLE #mc_bal (
        dt_rep date,
        cli_id bigint,
        con_id bigint,
        balance_all decimal(28,2),
        balance_mass decimal(28,2),
        opened decimal(28,2),
        closing decimal(28,2),
        close_plan date
    );

    CREATE UNIQUE CLUSTERED INDEX IX_mc_bal
        ON #mc_bal (dt_rep, cli_id, con_id);

    CREATE TABLE #mc_done (
        dt_rep date PRIMARY KEY
    );
END;

SELECT @dt = ISNULL(DATEADD(day,7,MAX(dt_rep)),@DateFrom)
FROM #mc_done;

WHILE @dt <= @DateTo AND @Done < @DaysPerRun
BEGIN

    DELETE FROM #mc_bal WHERE dt_rep = @dt;

    ;WITH src AS (
        SELECT
            v.cli_id,
            v.con_id,
            v.dt_open,
            v.dt_close,
            CAST(v.dt_close_plan AS date) AS close_plan,
            CAST(v.OUT_RUB AS decimal(20,2)) AS amt,

            CASE
                WHEN ISNULL(v.is_floatrate,0) = 0
                 AND v.rate_con IS NOT NULL
                 AND v.termdays BETWEEN 28 AND 1830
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
                 AND NOT EXISTS (
                     SELECT 1
                     FROM LIQUIDITY.liq.man_FloatContracts fc
                     WHERE fc.CON_ID = v.CON_ID
                 )
                THEN 1 ELSE 0
            END AS is_mass

        FROM ALM.ALM.vw_balance_rest_all v

        WHERE v.dt_rep = @dt
          AND v.section_name = N'Срочные'
          AND v.block_name = N'Привлечение ФЛ'
          AND v.ap = N'Пассив'
          AND v.od_flag = 1
          AND v.cur = '810'
          AND v.OUT_RUB > 0
    )

    INSERT INTO #mc_bal

    SELECT
        @dt,
        cli_id,
        con_id,

        SUM(amt),

        SUM(CASE WHEN is_mass = 1
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN is_mass = 1
                  AND dt_open >= DATEADD(day,-6,@dt)
                  AND dt_open < DATEADD(day,1,@dt)
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN is_mass = 1
                  AND dt_close >= DATEADD(day,1,@dt)
                  AND dt_close < DATEADD(day,8,@dt)
                 THEN amt ELSE 0 END),

        CASE
            WHEN MIN(CASE WHEN is_mass = 1
                          THEN close_plan END)
               = MAX(CASE WHEN is_mass = 1
                          THEN close_plan END)

             AND COUNT_BIG(CASE WHEN is_mass = 1 THEN 1 END)
               = COUNT_BIG(CASE WHEN is_mass = 1
                                 AND close_plan IS NOT NULL
                                THEN 1 END)

            THEN MIN(CASE WHEN is_mass = 1
                          THEN close_plan END)
        END

    FROM src

    GROUP BY cli_id, con_id

    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (
        SELECT 1 FROM #mc_bal WHERE dt_rep = @dt
    )
        THROW 50001, 'Balance snapshot not found', 1;

    INSERT INTO #mc_done VALUES (@dt);

    SET @dt = DATEADD(day,7,@dt);
    SET @Done += 1;

END;

SELECT
    COUNT(*) AS days_done,
    9 AS days_total,
    MAX(dt_rep) AS last_date
FROM #mc_done;






SET NOCOUNT ON;

IF (SELECT COUNT(*) FROM #mc_done) <> 9
    THROW 50001, 'Calculation not completed', 1;

DROP TABLE IF EXISTS #mc_pairs;
DROP TABLE IF EXISTS #mc_result;


/* Балансы каждого договора по неделям */

SELECT
    w.week_end,
    b.cli_id,
    b.con_id,

    CAST(SUM(CASE WHEN w.is_end = 0
             THEN b.balance_mass ELSE 0 END)
         AS decimal(28,2)) AS bal_start,

    CAST(SUM(CASE WHEN w.is_end = 1
             THEN b.balance_mass ELSE 0 END)
         AS decimal(28,2)) AS bal_end,

    CAST(SUM(CASE WHEN w.is_end = 1
             THEN b.balance_all ELSE 0 END)
         AS decimal(28,2)) AS all_end,

    CAST(SUM(CASE WHEN w.is_end = 1
             THEN b.opened ELSE 0 END)
         AS decimal(28,2)) AS opened,

    CAST(SUM(CASE WHEN w.is_end = 0
             THEN b.closing ELSE 0 END)
         AS decimal(28,2)) AS planned,

    MAX(CASE WHEN w.is_end = 0
             THEN b.close_plan END) AS close_plan

INTO #mc_pairs

FROM #mc_bal b

CROSS APPLY (
    VALUES
        (b.dt_rep,1),
        (DATEADD(day,7,b.dt_rep),0)
) w(week_end,is_end)

WHERE w.week_end BETWEEN '20261007' AND '20261125'

GROUP BY
    w.week_end,
    b.cli_id,
    b.con_id

HAVING SUM(b.balance_mass) > 0

OPTION (MAXDOP 1, RECOMPILE);


/* История досрочных закрытий */

;WITH candidates AS (

    SELECT DISTINCT cli_id, con_id
    FROM #mc_pairs
    WHERE bal_start > 0
      AND all_end = 0
      AND close_plan > DATEADD(day,-6,week_end)
      AND cli_id IS NOT NULL
      AND con_id IS NOT NULL

),

history AS (

    SELECT
        h.cli_id,
        h.con_id,
        MIN(CAST(h.DT_CLOSE AS date)) AS close_min,
        MAX(CAST(h.DT_CLOSE AS date)) AS close_max

    FROM LIQUIDITY.liq.DepositContract_all h

    JOIN candidates c
        ON c.cli_id = h.cli_id
       AND c.con_id = h.con_id

    WHERE h.cli_short_name = N'ФЛ'
      AND h.cur = 'RUR'
      AND h.DT_CLOSE IS NOT NULL

    GROUP BY h.cli_id,h.con_id

),

marked AS (

    SELECT
        p.*,
        h.close_max AS close_fact,

        CASE
            WHEN p.bal_start > 0
             AND p.all_end = 0
             AND h.close_min = h.close_max
             AND h.close_max BETWEEN
                 DATEADD(day,-6,p.week_end) AND p.week_end
             AND h.close_max < p.close_plan
            THEN 1 ELSE 0
        END AS is_early

    FROM #mc_pairs p

    LEFT JOIN history h
        ON h.cli_id = p.cli_id
       AND h.con_id = p.con_id

)

SELECT
    week_end,
    cli_id,
    con_id,
    bal_start,
    bal_end,
    opened,

    CASE WHEN is_early = 0
         THEN planned ELSE 0 END AS closed_plan,

    CASE WHEN is_early = 1
         THEN bal_start ELSE 0 END AS closed_early,

    CASE WHEN bal_start > 0
          AND bal_end > 0
          AND cli_id IS NOT NULL
          AND con_id IS NOT NULL
         THEN bal_end - bal_start
         ELSE 0
    END AS delta_active

INTO #mc_result

FROM marked

OPTION (MAXDOP 1, RECOMPILE);


/* Итоговая сверка */

;WITH agg AS (

    SELECT
        GROUPING(week_end) AS is_total,

        CASE WHEN GROUPING(week_end) = 1
             THEN CAST('20261001' AS date)
             ELSE DATEADD(day,-6,week_end)
        END AS WeekStart,

        ISNULL(week_end,CAST('20261125' AS date)) AS WeekEnd,

        CAST(
            CASE WHEN GROUPING(week_end) = 1
                 THEN SUM(CASE WHEN week_end = '20261007'
                               THEN bal_start ELSE 0 END)
                 ELSE SUM(bal_start)
            END AS decimal(28,2)
        ) AS balance_start,

        CAST(
            CASE WHEN GROUPING(week_end) = 1
                 THEN SUM(CASE WHEN week_end = '20261125'
                               THEN bal_end ELSE 0 END)
                 ELSE SUM(bal_end)
            END AS decimal(28,2)
        ) AS balance_end,

        CAST(SUM(opened) AS decimal(28,2)) AS opened,
        CAST(SUM(closed_plan) AS decimal(28,2)) AS closed_plan,
        CAST(SUM(closed_early) AS decimal(28,2)) AS closed_early,
        CAST(SUM(delta_active) AS decimal(28,2)) AS delta_active

    FROM #mc_result

    GROUP BY GROUPING SETS (
        (week_end),
        ()
    )

)

SELECT
    WeekStart,
    WeekEnd,

    CASE WHEN is_total = 1
         THEN N'ИТОГО' ELSE N'Неделя' END AS period_type,

    balance_start / 1e9 AS balance_start,
    balance_end / 1e9 AS balance_end,

    opened / 1e9 AS opened,
    closed_plan / 1e9 AS closed_plan,
    closed_early / 1e9 AS closed_early,
    delta_active / 1e9 AS delta_active,

    (opened - closed_plan - closed_early)
        / 1e9 AS net_weekly,

    (opened - closed_plan - closed_early + delta_active)
        / 1e9 AS net_with_active,

    (balance_end - balance_start)
        / 1e9 AS actual_delta,

    (balance_end - balance_start
        - opened + closed_plan + closed_early)
        / 1e9 AS difference_weekly,

    (balance_end - balance_start
        - opened + closed_plan + closed_early - delta_active)
        / 1e9 AS difference_final

FROM agg

ORDER BY is_total,WeekEnd

OPTION (MAXDOP 1, RECOMPILE);
