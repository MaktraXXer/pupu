USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @DateFrom date = '20260901';
DECLARE @DateTo date = '20261130';

DECLARE @LookbackDays int = 90;
DECLARE @DaysAfterClose int = 3;
DECLARE @DaysBeforeOpen int = 3;

DECLARE @MinShare decimal(9,4) = 0.80;

DECLARE @HistoryFrom date =
    DATEADD(day,-@LookbackDays,@DateFrom);

IF OBJECT_ID('tempdb..#yr26_cohort') IS NULL
    THROW 50001,N'Не найден реестр клиентских когорт',1;

DROP TABLE IF EXISTS #car_open;
DROP TABLE IF EXISTS #car_clients;
DROP TABLE IF EXISTS #car_close;
DROP TABLE IF EXISTS #car_pay;
DROP TABLE IF EXISTS #car_result;


/* 1. Вклады старых клиентов с НДМ/НДП */

;WITH base AS (

    SELECT
        v.cli_id,
        v.con_id,
        CAST(v.dt_open AS date) AS dt_open,
        SUM(v.out_rub) AS out_rub

    FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)

    INNER JOIN #yr26_cohort c
        ON c.cli_id = v.cli_id
       AND c.cohort_code = 2

    WHERE v.dt_rep IN (
        '20260930',
        '20261031',
        '20261130'
    )

      AND v.dt_open >= @DateFrom
      AND v.dt_open < DATEADD(day,1,@DateTo)
      AND v.dt_rep = EOMONTH(v.dt_open)

      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.od_flag = 1
      AND v.ap = N'Пассив'
      AND v.cur = '810'
      AND v.out_rub > 0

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
        v.con_id,
        CAST(v.dt_open AS date)

)

SELECT
    b.cli_id,
    b.con_id,
    b.dt_open,

    CASE
        WHEN TRY_CAST(a.START_DEPOSIT AS decimal(24,2)) > 0
            THEN TRY_CAST(a.START_DEPOSIT AS decimal(24,2))
        ELSE b.out_rub
    END AS open_amount

INTO #car_open

FROM base b

CROSS APPLY (
    SELECT TOP (1)
        a.[Нов],
        a.[НДМ],
        a.[НДП],
        a.START_DEPOSIT

    FROM ALM.ehd.attr_DepoFLConditions a WITH (NOLOCK)

    WHERE a.con_id = b.con_id

    ORDER BY a.DT_UPDATE DESC,a.loaddate DESC
) a

WHERE ISNULL(TRY_CAST(a.[Нов] AS int),0) <> 1

  AND (
      ISNULL(TRY_CAST(a.[НДМ] AS int),0) = 1
      OR ISNULL(TRY_CAST(a.[НДП] AS int),0) = 1
  )

OPTION (MAXDOP 1, RECOMPILE);


SELECT DISTINCT cli_id
INTO #car_clients
FROM #car_open;

CREATE UNIQUE CLUSTERED INDEX IX_car_clients
ON #car_clients(cli_id);


/* 2. Закрытые вклады этих клиентов */

;WITH ranked AS (

    SELECT
        a.cli_id,
        a.con_id,
        CAST(a.DT_CLOSE_FACT AS date) AS dt_close,

        ROW_NUMBER() OVER (
            PARTITION BY a.con_id
            ORDER BY a.DT_UPDATE DESC,a.loaddate DESC
        ) AS rn

    FROM ALM.ehd.attr_DepoFLConditions a WITH (NOLOCK)

    INNER JOIN #car_clients c
        ON c.cli_id = a.cli_id

    WHERE a.DT_CLOSE_FACT >= @HistoryFrom
      AND a.DT_CLOSE_FACT < DATEADD(day,1,@DateTo)

)

SELECT
    r.cli_id,
    r.con_id,
    r.dt_close,
    s.close_amount

INTO #car_close

FROM ranked r

CROSS APPLY (

    SELECT
        SUM(CAST(s.out_rub AS decimal(24,2)))
            AS close_amount

    FROM LIQUIDITY.liq.DepositContract_Saldo s
        WITH (NOLOCK)

    WHERE s.con_id = r.con_id

      AND DATEADD(day,-1,r.dt_close) >= s.dt_from

      AND (
          s.dt_to IS NULL
          OR DATEADD(day,-1,r.dt_close) <= s.dt_to
      )

) s

WHERE r.rn = 1
  AND s.close_amount > 0

OPTION (MAXDOP 1, RECOMPILE);

CREATE CLUSTERED INDEX IX_car_close
ON #car_close(cli_id,dt_close);


/* 3. Внешние переводы самому себе */

SELECT
    t.cli_id,
    t.dt_rep,

    SUM(CASE WHEN t.amount_in > 0
             THEN t.amount_in ELSE 0 END) AS incoming,

    SUM(CASE WHEN t.amount_out < 0
             THEN -t.amount_out ELSE 0 END) AS outgoing

INTO #car_pay

FROM ALM.ehd.VW_transfers_FL_det t WITH (NOLOCK)

INNER JOIN #car_clients c
    ON c.cli_id = t.cli_id

WHERE t.dt_rep >= @HistoryFrom
  AND t.dt_rep <= @DateTo

  AND t.direction_type = N'Переводы себе'
  AND t.transaction_type <> N'Внутренние переводы'
  AND t.spec_cat NOT IN ('BR','SR','FU')
  AND t.transit_max_id IS NULL

GROUP BY
    t.cli_id,
    t.dt_rep

OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_car_pay
ON #car_pay(cli_id,dt_rep);


/* 4. Последовательность событий */

;WITH openings AS (

    SELECT
        cli_id,
        dt_open,
        SUM(open_amount) AS open_amount

    FROM #car_open

    GROUP BY cli_id,dt_open

),

prev AS (

    SELECT *,

        LAG(dt_open) OVER (
            PARTITION BY cli_id
            ORDER BY dt_open
        ) AS prev_open

    FROM openings

),

windows AS (

    SELECT *,

        CASE
            WHEN DATEADD(day,1,prev_open)
                 > DATEADD(day,-@LookbackDays,dt_open)

                THEN DATEADD(day,1,prev_open)

            ELSE DATEADD(day,-@LookbackDays,dt_open)

        END AS window_from

    FROM prev

)

SELECT
    w.cli_id,
    w.dt_open,
    w.open_amount,

    ISNULL(c.closed_amount,0) AS closed_amount,

    ISNULL(o.outgoing,0) AS outgoing,

    ISNULL(i.incoming,0) AS incoming,

    o.last_out_date,

    m.matched_amount,

    CASE
        WHEN m.matched_amount >= w.open_amount * @MinShare
            THEN 1 ELSE 0
    END AS carousel_flag

INTO #car_result

FROM windows w

/* Закрытия, после которых был внешний перевод */

OUTER APPLY (

    SELECT
        SUM(c.close_amount) AS closed_amount

    FROM #car_close c

    WHERE c.cli_id = w.cli_id
      AND c.dt_close BETWEEN w.window_from AND w.dt_open

      AND EXISTS (
          SELECT 1
          FROM #car_pay p

          WHERE p.cli_id = w.cli_id
            AND p.outgoing > 0
            AND p.dt_rep >= c.dt_close
            AND p.dt_rep <= DATEADD(
                day,@DaysAfterClose,c.dt_close
            )
            AND p.dt_rep <= w.dt_open
      )

) c

/* Исходящие после закрытий */

OUTER APPLY (

    SELECT
        SUM(p.outgoing) AS outgoing,
        MAX(p.dt_rep) AS last_out_date

    FROM #car_pay p

    WHERE p.cli_id = w.cli_id
      AND p.dt_rep BETWEEN w.window_from AND w.dt_open
      AND p.outgoing > 0

      AND EXISTS (
          SELECT 1
          FROM #car_close c

          WHERE c.cli_id = w.cli_id
            AND c.dt_close >= w.window_from
            AND p.dt_rep BETWEEN c.dt_close
                AND DATEADD(day,@DaysAfterClose,c.dt_close)
      )

) o

/* Возврат денег перед новым открытием */

OUTER APPLY (

    SELECT
        SUM(p.incoming) AS incoming

    FROM #car_pay p

    WHERE p.cli_id = w.cli_id
      AND p.dt_rep > o.last_out_date

      AND p.dt_rep BETWEEN
          DATEADD(day,-@DaysBeforeOpen,w.dt_open)
          AND w.dt_open

) i

/* Максимальный сопоставимый объем */

CROSS APPLY (

    SELECT MIN(v.amount) AS matched_amount

    FROM (VALUES
        (CAST(w.open_amount AS decimal(28,2))),
        (CAST(ISNULL(c.closed_amount,0) AS decimal(28,2))),
        (CAST(ISNULL(o.outgoing,0) AS decimal(28,2))),
        (CAST(ISNULL(i.incoming,0) AS decimal(28,2)))
    ) v(amount)

) m

OPTION (MAXDOP 1, RECOMPILE);


/* =====================================================
   SELECT 1. МАСШТАБ ПОТЕНЦИАЛЬНОЙ КАРУСЕЛИ
   ===================================================== */

;WITH clients AS (

    SELECT
        cli_id,

        SUM(open_amount) AS open_amount,
        SUM(matched_amount) AS matched_amount,

        SUM(carousel_flag) AS cycles_count,

        SUM(
            CASE WHEN carousel_flag = 1
                 THEN matched_amount ELSE 0 END
        ) AS strict_matched_amount

    FROM #car_result

    GROUP BY cli_id

)

SELECT
    COUNT(*) AS clients_total,

    SUM(CASE WHEN cycles_count >= 1
             THEN 1 ELSE 0 END) AS carousel_clients,

    SUM(CASE WHEN cycles_count >= 2
             THEN 1 ELSE 0 END) AS repeated_carousel_clients,

    SUM(cycles_count) AS cycles_count,

    SUM(open_amount)/1e9 AS all_new_money_deposits_bln,

    SUM(matched_amount)/1e9 AS potential_carousel_bln,

    SUM(strict_matched_amount)/1e9 AS strict_carousel_bln,

    SUM(CASE WHEN cycles_count >= 2
             THEN strict_matched_amount ELSE 0 END)/1e9
        AS repeated_carousel_bln,

    100.0 * SUM(strict_matched_amount)
        / NULLIF(SUM(open_amount),0)
        AS carousel_share_pct

FROM clients;


/* =====================================================
   SELECT 2. Детализация потенциальных циклов
   ===================================================== */

;WITH detail AS (

    SELECT *,

        SUM(carousel_flag) OVER (
            PARTITION BY cli_id
        ) AS client_cycles_count

    FROM #car_result

)

SELECT *

FROM detail

WHERE carousel_flag = 1

ORDER BY
    client_cycles_count DESC,
    cli_id,
    dt_open;
