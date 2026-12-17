USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @YearStart date = '20260101';
DECLARE @DateTo date = '20261130';

IF OBJECT_ID('tempdb..#m26_bal') IS NULL
    THROW 50001,N'Сначала выполните скрипт 1',1;

IF NOT EXISTS (
    SELECT 1
    FROM #m26_done
    WHERE dt_rep = @DateTo
)
    THROW 50002,N'Сбор балансов не завершен',1;


DROP TABLE IF EXISTS #m26_clients;
DROP TABLE IF EXISTS #m26_history;
DROP TABLE IF EXISTS #m26_cohort;


/* 1. Клиенты, попавшие в портфель */

SELECT
    cli_id,
    MIN(dt_rep) AS first_seen,
    MIN(first_open) AS first_open_balance

INTO #m26_clients

FROM #m26_bal

WHERE cli_id IS NOT NULL
  AND dt_rep <= @DateTo

GROUP BY cli_id;

CREATE UNIQUE CLUSTERED INDEX IX_m26_clients
    ON #m26_clients (cli_id);


/* 2. История потенциально новых клиентов */

SELECT
    h.cli_id,
    MIN(CAST(h.dt_open AS date)) AS first_open_history

INTO #m26_history

FROM LIQUIDITY.liq.DepositContract_all h
    WITH (NOLOCK)

INNER JOIN #m26_clients c
    ON c.cli_id = h.cli_id

WHERE c.first_seen >= @YearStart

  AND (
      c.first_open_balance >= @YearStart
      OR c.first_open_balance IS NULL
  )

  AND h.dt_open IS NOT NULL
  AND h.dt_open < DATEADD(day,1,@DateTo)
  AND h.con_id IS NOT NULL

  AND h.cli_short_name = N'ФЛ'
  AND h.cur = 'RUR'

  AND ISNULL(h.prod_name,N'') NOT IN (
      N'Агентские эскроу ФЛ по ставке КС+спред',
      N'Спец. банк.счёт',
      N'Залоговый',
      N'Агентские эскроу ФЛ по ставке КС/2',
      N'Эскроу',
      N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'
  )

GROUP BY h.cli_id

OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_m26_history
    ON #m26_history (cli_id);


/* 3. Постоянная клиентская когорта */

SELECT
    c.cli_id,

    CASE

        WHEN c.first_seen < @YearStart
          OR c.first_open_balance < @YearStart
          OR h.first_open_history < @YearStart

            THEN 2

        WHEN h.first_open_history >= @YearStart
         AND h.first_open_history <= c.first_seen

            THEN 1

        ELSE 3

    END AS cohort_code

INTO #m26_cohort

FROM #m26_clients c

LEFT JOIN #m26_history h
    ON h.cli_id = c.cli_id;

CREATE UNIQUE CLUSTERED INDEX IX_m26_cohort
    ON #m26_cohort (cli_id);



/* ======================================================
   SELECT 1. ДИНАМИКА ПОРТФЕЛЯ ПО КЛИЕНТСКИМ КОГОРТАМ
   ====================================================== */

;WITH aggr AS (

    SELECT
        b.dt_rep,
        ISNULL(c.cohort_code,3) AS cohort_code,

        SUM(CASE WHEN b.product_type = 1
                 THEN b.out_rub ELSE 0 END) AS deposits,

        SUM(CASE WHEN b.product_type = 2
                 THEN b.out_rub ELSE 0 END) AS ns,

        SUM(CASE WHEN b.product_type = 3
                 THEN b.out_rub ELSE 0 END) AS dvs,

        SUM(b.out_rub) AS portfolio,

        COUNT(DISTINCT b.cli_id) AS clients_count

    FROM #m26_bal b

    LEFT JOIN #m26_cohort c
        ON c.cli_id = b.cli_id

    WHERE b.dt_rep <= @DateTo

    GROUP BY
        b.dt_rep,
        ISNULL(c.cohort_code,3)

),

frame AS (

    SELECT
        d.dt_rep,
        g.cohort_code,
        g.client_group

    FROM #m26_done d

    CROSS JOIN (VALUES
        (1,N'Новые клиенты 2026'),
        (2,N'Старые клиенты'),
        (3,N'История не определена')
    ) g(cohort_code,client_group)

    WHERE d.dt_rep <= @DateTo

),

base AS (

    SELECT
        f.*,

        ISNULL(a.deposits,0) AS deposits,
        ISNULL(a.ns,0) AS ns,
        ISNULL(a.dvs,0) AS dvs,
        ISNULL(a.portfolio,0) AS portfolio,
        ISNULL(a.clients_count,0) AS clients_count

    FROM frame f

    LEFT JOIN aggr a
        ON a.dt_rep = f.dt_rep
       AND a.cohort_code = f.cohort_code

),

calc AS (

    SELECT *,

        portfolio - LAG(portfolio) OVER (
            PARTITION BY cohort_code
            ORDER BY dt_rep
        ) AS delta_month,

        portfolio - FIRST_VALUE(portfolio) OVER (
            PARTITION BY cohort_code
            ORDER BY dt_rep
        ) AS delta_ytd,

        deposits - FIRST_VALUE(deposits) OVER (
            PARTITION BY cohort_code
            ORDER BY dt_rep
        ) AS delta_deposits_ytd,

        ns - FIRST_VALUE(ns) OVER (
            PARTITION BY cohort_code
            ORDER BY dt_rep
        ) AS delta_ns_ytd,

        dvs - FIRST_VALUE(dvs) OVER (
            PARTITION BY cohort_code
            ORDER BY dt_rep
        ) AS delta_dvs_ytd

    FROM base

)

SELECT

    dt_rep,
    client_group,
    clients_count,

    CAST(deposits/1e9 AS decimal(18,4))
        AS deposits_bln,

    CAST(ns/1e9 AS decimal(18,4))
        AS ns_bln,

    CAST(dvs/1e9 AS decimal(18,4))
        AS dvs_bln,

    CAST(portfolio/1e9 AS decimal(18,4))
        AS portfolio_bln,

    CAST(delta_month/1e9 AS decimal(18,4))
        AS delta_month_bln,

    CAST(delta_deposits_ytd/1e9 AS decimal(18,4))
        AS delta_deposits_ytd_bln,

    CAST(delta_ns_ytd/1e9 AS decimal(18,4))
        AS delta_ns_ytd_bln,

    CAST(delta_dvs_ytd/1e9 AS decimal(18,4))
        AS delta_dvs_ytd_bln,

    CAST(delta_ytd/1e9 AS decimal(18,4))
        AS delta_ytd_bln,

    CAST(
        100.0 * delta_ytd
        / NULLIF(
            SUM(delta_ytd) OVER (PARTITION BY dt_rep),
            0
        )
    AS decimal(12,2)) AS share_growth_ytd_pct

FROM calc

ORDER BY dt_rep,cohort_code;



/* ======================================================
   SELECT 2. ВКЛАДЫ: КОГОРТА КЛИЕНТА × НАДБАВКА
   ====================================================== */

;WITH aggr AS (

    SELECT
        b.dt_rep,
        ISNULL(c.cohort_code,3) AS cohort_code,
        b.bonus_code,

        SUM(b.out_rub) AS portfolio,

        COUNT(DISTINCT b.cli_id) AS clients_count

    FROM #m26_bal b

    LEFT JOIN #m26_cohort c
        ON c.cli_id = b.cli_id

    WHERE b.product_type = 1
      AND b.dt_rep <= @DateTo

    GROUP BY
        b.dt_rep,
        ISNULL(c.cohort_code,3),
        b.bonus_code

),

frame AS (

    SELECT
        d.dt_rep,
        g.cohort_code,
        g.client_group,
        b.bonus_code,
        b.bonus_name

    FROM #m26_done d

    CROSS JOIN (VALUES
        (1,N'Новые клиенты 2026'),
        (2,N'Старые клиенты'),
        (3,N'История не определена')
    ) g(cohort_code,client_group)

    CROSS JOIN (VALUES
        (1,N'НОВ'),
        (2,N'НДМ / НДП'),
        (3,N'Остальные вклады')
    ) b(bonus_code,bonus_name)

    WHERE d.dt_rep <= @DateTo

),

base AS (

    SELECT
        f.*,
        ISNULL(a.portfolio,0) AS portfolio,
        ISNULL(a.clients_count,0) AS clients_count

    FROM frame f

    LEFT JOIN aggr a
        ON a.dt_rep = f.dt_rep
       AND a.cohort_code = f.cohort_code
       AND a.bonus_code = f.bonus_code

),

calc AS (

    SELECT *,

        portfolio - LAG(portfolio) OVER (
            PARTITION BY cohort_code,bonus_code
            ORDER BY dt_rep
        ) AS delta_month,

        portfolio - FIRST_VALUE(portfolio) OVER (
            PARTITION BY cohort_code,bonus_code
            ORDER BY dt_rep
        ) AS delta_ytd

    FROM base

)

SELECT
    dt_rep,
    client_group,
    bonus_name,
    clients_count,

    CAST(portfolio/1e9 AS decimal(18,4))
        AS portfolio_bln,

    CAST(delta_month/1e9 AS decimal(18,4))
        AS delta_month_bln,

    CAST(delta_ytd/1e9 AS decimal(18,4))
        AS delta_ytd_bln

FROM calc

ORDER BY
    dt_rep,
    cohort_code,
    bonus_code;
