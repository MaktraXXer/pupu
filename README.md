USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @DateFrom date = '20251231';
DECLARE @DateTo date = '20261130';
DECLARE @YearStart date = '20260101';

DECLARE @dt date = @DateFrom;
DECLARE @Msg nvarchar(200);

DROP TABLE IF EXISTS #yr26_bal;
DROP TABLE IF EXISTS #yr26_raw;
DROP TABLE IF EXISTS #yr26_bonus;
DROP TABLE IF EXISTS #yr26_cohort;

DECLARE @Dates TABLE (
    dt_rep date PRIMARY KEY
);

DECLARE @Cohorts TABLE (
    cohort_code int PRIMARY KEY,
    client_group nvarchar(100)
);

INSERT INTO @Cohorts VALUES
    (1,N'Новые клиенты 2026'),
    (2,N'Старые клиенты'),
    (3,N'История не определена');

DECLARE @Bonuses TABLE (
    bonus_code int PRIMARY KEY,
    bonus_name nvarchar(100)
);

INSERT INTO @Bonuses VALUES
    (1,N'НОВ'),
    (2,N'НДМ / НДП'),
    (3,N'Остальные вклады');


/* =====================================================
   1. Временные таблицы
   ===================================================== */

CREATE TABLE #yr26_bal (
    dt_rep date NOT NULL,
    cli_id bigint NULL,
    product_type tinyint NOT NULL,
    bonus_code tinyint NOT NULL,
    first_open date NULL,
    out_rub decimal(28,2) NOT NULL
);

CREATE CLUSTERED INDEX IX_yr26_bal
ON #yr26_bal (dt_rep,cli_id);

CREATE TABLE #yr26_bonus (
    con_id bigint PRIMARY KEY,
    bonus_code tinyint NOT NULL
);


/* =====================================================
   2. Цикл по месяцам
   ===================================================== */

WHILE @dt <= @DateTo
BEGIN

    SET @Msg = CONCAT(
        N'Сбор баланса: ',
        CONVERT(varchar(10),@dt,120)
    );

    RAISERROR(N'%s',0,1,@Msg) WITH NOWAIT;

    DROP TABLE IF EXISTS #yr26_raw;

    SELECT
        v.cli_id,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN v.con_id
        END AS con_id,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN 1
            WHEN v.section_name = N'Накопительный счёт'
                THEN 2
            WHEN v.section_name = N'До востребования'
                THEN 3
        END AS product_type,

        MIN(CAST(v.dt_open AS date)) AS first_open,

        SUM(CAST(v.out_rub AS decimal(28,2)))
            AS out_rub

    INTO #yr26_raw

    FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)

    WHERE v.dt_rep = @dt
      AND v.block_name = N'Привлечение ФЛ'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.out_rub > 0

      AND v.section_name IN (
          N'Срочные',
          N'Накопительный счёт',
          N'До востребования'
      )

      AND (
          v.section_name <> N'Срочные'
          OR v.ap = N'Пассив'
      )

      AND (
          v.section_name <> N'Накопительный счёт'
          OR v.acc_role = N'LIAB'
      )

      AND ISNULL(v.TSegmentName,N'') <> N'ДЧБО'

      AND ISNULL(v.prod_name_res,N'') NOT IN (
          N'Классический',
          N'Привилегия',
          N'Достояние',
          N'Достояние без опций',
          N'Достояние с пополнением и снятием',
          N'Достояние (перем.ст.) без опций',
          N'Достояние (перем.ст.) с пополнением и снятием'
      )

    GROUP BY
        v.cli_id,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN v.con_id
        END,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN 1
            WHEN v.section_name = N'Накопительный счёт'
                THEN 2
            WHEN v.section_name = N'До востребования'
                THEN 3
        END

    OPTION (MAXDOP 1, RECOMPILE);


    IF NOT EXISTS (SELECT 1 FROM #yr26_raw)
        THROW 50001,N'Отсутствует баланс на отчетную дату',1;


    /* Надбавки только по еще не обработанным договорам */

    INSERT INTO #yr26_bonus

    SELECT
        c.con_id,

        CASE
            WHEN ISNULL(TRY_CAST(a.[Нов] AS int),0) = 1
                THEN 1

            WHEN ISNULL(TRY_CAST(a.[НДП] AS int),0) = 1
              OR ISNULL(TRY_CAST(a.[НДМ] AS int),0) = 1
                THEN 2

            ELSE 3
        END

    FROM (
        SELECT DISTINCT con_id
        FROM #yr26_raw
        WHERE product_type = 1
          AND con_id IS NOT NULL
    ) c

    OUTER APPLY (
        SELECT TOP (1)
            a.[Нов],
            a.[НДП],
            a.[НДМ]

        FROM ALM.ehd.attr_DepoFLConditions a
            WITH (NOLOCK)

        WHERE a.con_id = c.con_id

        ORDER BY
            a.DT_UPDATE DESC,
            a.loaddate DESC
    ) a

    WHERE NOT EXISTS (
        SELECT 1
        FROM #yr26_bonus b
        WHERE b.con_id = c.con_id
    )

    OPTION (MAXDOP 1, RECOMPILE);


    /* Сохраняем агрегированный баланс */

    INSERT INTO #yr26_bal

    SELECT
        @dt,
        r.cli_id,
        r.product_type,

        CASE
            WHEN r.product_type = 1
                THEN ISNULL(b.bonus_code,3)
            ELSE 0
        END,

        MIN(r.first_open),
        SUM(r.out_rub)

    FROM #yr26_raw r

    LEFT JOIN #yr26_bonus b
        ON b.con_id = r.con_id

    GROUP BY
        r.cli_id,
        r.product_type,

        CASE
            WHEN r.product_type = 1
                THEN ISNULL(b.bonus_code,3)
            ELSE 0
        END

    OPTION (MAXDOP 1);

    INSERT INTO @Dates VALUES (@dt);

    SET @dt = EOMONTH(@dt,1);

END;

DROP TABLE IF EXISTS #yr26_raw;
DROP TABLE IF EXISTS #yr26_bonus;


/* =====================================================
   3. Определение клиентских когорт
   ===================================================== */

RAISERROR(N'Определение клиентских когорт',0,1)
WITH NOWAIT;

SELECT
    cli_id,

    MIN(dt_rep) AS first_seen,
    MIN(first_open) AS first_open_balance,

    CAST(NULL AS date) AS first_open_history,

    CASE
        WHEN MIN(dt_rep) < @YearStart
          OR MIN(first_open) < @YearStart
            THEN 2
        ELSE 3
    END AS cohort_code

INTO #yr26_cohort

FROM #yr26_bal

WHERE cli_id IS NOT NULL

GROUP BY cli_id

OPTION (MAXDOP 1);

CREATE UNIQUE CLUSTERED INDEX IX_yr26_cohort
ON #yr26_cohort (cli_id);


/* Проверяем историю только потенциально новых клиентов */

;WITH history AS (

    SELECT
        h.cli_id,
        MIN(CAST(h.dt_open AS date)) AS first_open

    FROM LIQUIDITY.liq.DepositContract_all h
        WITH (NOLOCK)

    INNER JOIN #yr26_cohort c
        ON c.cli_id = h.cli_id
       AND c.cohort_code = 3

    WHERE h.dt_open IS NOT NULL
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

)

UPDATE c

SET
    c.first_open_history = h.first_open,

    c.cohort_code = CASE

        WHEN h.first_open < @YearStart
            THEN 2

        WHEN h.first_open >= @YearStart
         AND h.first_open <= c.first_seen
            THEN 1

        ELSE 3

    END

FROM #yr26_cohort c

INNER JOIN history h
    ON h.cli_id = c.cli_id

WHERE c.cohort_code = 3

OPTION (MAXDOP 1, RECOMPILE);



/* =====================================================
   SELECT 1. ПОРТФЕЛЬ НОВЫХ И СТАРЫХ КЛИЕНТОВ
   ===================================================== */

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

    FROM #yr26_bal b

    LEFT JOIN #yr26_cohort c
        ON c.cli_id = b.cli_id

    GROUP BY
        b.dt_rep,
        ISNULL(c.cohort_code,3)

),

base AS (

    SELECT
        d.dt_rep,
        g.cohort_code,
        g.client_group,

        ISNULL(a.deposits,0) AS deposits,
        ISNULL(a.ns,0) AS ns,
        ISNULL(a.dvs,0) AS dvs,
        ISNULL(a.portfolio,0) AS portfolio,
        ISNULL(a.clients_count,0) AS clients_count

    FROM @Dates d
    CROSS JOIN @Cohorts g

    LEFT JOIN aggr a
        ON a.dt_rep = d.dt_rep
       AND a.cohort_code = g.cohort_code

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

ORDER BY dt_rep,cohort_code

OPTION (MAXDOP 1);



/* =====================================================
   SELECT 2. ВКЛАДЫ ПО КОГОРТАМ И НАДБАВКАМ
   ===================================================== */

;WITH aggr AS (

    SELECT
        b.dt_rep,

        ISNULL(c.cohort_code,3) AS cohort_code,
        b.bonus_code,

        SUM(b.out_rub) AS portfolio,
        COUNT(DISTINCT b.cli_id) AS clients_count

    FROM #yr26_bal b

    LEFT JOIN #yr26_cohort c
        ON c.cli_id = b.cli_id

    WHERE b.product_type = 1

    GROUP BY
        b.dt_rep,
        ISNULL(c.cohort_code,3),
        b.bonus_code

),

base AS (

    SELECT
        d.dt_rep,
        g.cohort_code,
        g.client_group,
        b.bonus_code,
        b.bonus_name,

        ISNULL(a.portfolio,0) AS portfolio,
        ISNULL(a.clients_count,0) AS clients_count

    FROM @Dates d
    CROSS JOIN @Cohorts g
    CROSS JOIN @Bonuses b

    LEFT JOIN aggr a
        ON a.dt_rep = d.dt_rep
       AND a.cohort_code = g.cohort_code
       AND a.bonus_code = b.bonus_code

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
    bonus_code

OPTION (MAXDOP 1);
