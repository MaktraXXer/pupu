USE [ALM_TEST];
GO

SET ANSI_NULLS ON;
GO
SET QUOTED_IDENTIFIER ON;
GO

ALTER FUNCTION [urep_ex].[fn_report_FL_NewKopilki_Flt]
(
      @rep_dt DATE = NULL
    , @incl_float BIT = 0
)
RETURNS TABLE
AS
RETURN
WITH rep_dt AS (
    SELECT COALESCE(
        @rep_dt,
        (SELECT MAX(dt_rep) FROM ALM.ALM.balance_rest_all_AGG)
    ) AS dt
),
balance_src AS (
    SELECT
        rdt.dt AS rep_dt,
        t.con_id,
        t.DT_OPEN,
        t.OUT_RUB,
        t.cur,
        CAST(t.rate_con AS decimal(9,4)) AS rate_balance,
        t.rate_trf,
        ISNULL(t.is_floatrate, 0) AS is_floatrate,

        CASE
            WHEN LOWER(t.PROD_NAME_res) LIKE N'%ультра%'
              OR t.rate_con_src = N'счет ультра,вручную'
                THEN 1 ELSE 0
        END AS is_ultra,

        CASE
            WHEN t.dt_open >= DATEADD(day, 1, EOMONTH(
                t.dt_rep,
                CASE WHEN CAST(t.dt_rep AS date) = EOMONTH(t.dt_rep)
                     THEN -1 ELSE -2 END
            ))
             AND t.dt_open < DATEADD(day, 1, t.dt_rep)
                THEN 1 ELSE 0
        END AS is_recent,

        CASE WHEN t.dt_open = t.dt_rep
             THEN DATEADD(day, 1, t.dt_rep)
             ELSE t.dt_rep
        END AS eff_dt

    FROM rep_dt AS rdt
    JOIN ALM.ALM.vw_balance_rest_all AS t
      ON t.dt_rep = rdt.dt
    WHERE t.acc_role = N'LIAB'
      AND t.block_name = N'Привлечение ФЛ'
      AND t.section_name = N'Накопительный счёт'
      AND t.od_flag = 1
      AND t.OUT_RUB IS NOT NULL
      AND (@incl_float = 1 OR ISNULL(t.is_floatrate, 0) = 0)
),
joined AS (
    SELECT b.*, r.rate AS rate_liq
    FROM balance_src AS b
    OUTER APPLY (
        SELECT TOP (1) r.rate
        FROM LIQUIDITY.liq.DepositContract_Rate AS r
        WHERE r.con_id = b.con_id
          AND b.eff_dt BETWEEN r.dt_from AND r.dt_to
        ORDER BY r.dt_from DESC, r.dt_to DESC
    ) AS r
),
future_rates AS (
    /* One set-based pass over the two next balance dates. */
    SELECT
        t.con_id,
        t.cur,
        MIN(CAST(t.rate_con AS decimal(9,4))) AS rate_pos
    FROM rep_dt AS rdt
    JOIN ALM.ALM.vw_balance_rest_all AS t
      ON t.dt_rep > rdt.dt
     AND t.dt_rep <= DATEADD(day, 2, rdt.dt)
    WHERE t.section_name = N'Накопительный счёт'
      AND t.block_name = N'Привлечение ФЛ'
      AND t.od_flag = 1
      AND t.OUT_RUB IS NOT NULL
      AND t.rate_con_src = N'счет ультра,вручную'
      AND CAST(t.rate_con AS decimal(9,4)) > 0
    GROUP BY t.con_id, t.cur
),
rate_calc AS (
    SELECT
        b.*,
        CAST(
            CASE
                WHEN b.con_id = 32087877 THEN 0.1450

                WHEN b.is_ultra = 0 AND b.is_recent = 1 THEN
                    CASE
                        WHEN b.rate_liq IS NULL THEN b.rate_balance
                        WHEN b.rate_balance IS NULL THEN b.rate_liq
                        WHEN b.rate_balance >= b.rate_liq THEN b.rate_balance
                        ELSE b.rate_liq
                    END

                WHEN b.rate_liq IS NULL THEN
                    CASE
                        WHEN b.rate_balance < 0
                            THEN COALESCE(p.rate_pos, b.rate_balance)
                        ELSE b.rate_balance
                    END

                WHEN b.rate_liq < 0 AND b.rate_balance > 0
                    THEN b.rate_balance

                WHEN b.rate_liq < 0 AND b.rate_balance < 0
                    THEN COALESCE(p.rate_pos, b.rate_balance)

                WHEN b.rate_liq >= 0 AND b.rate_balance >= 0
                    THEN b.rate_liq

                WHEN b.rate_liq > 0 AND b.rate_balance < 0
                    THEN b.rate_liq

                ELSE b.rate_liq
            END AS decimal(9,4)
        ) AS rate_use

    FROM joined AS b
    LEFT JOIN future_rates AS p
      ON p.con_id = b.con_id
     AND p.cur = b.cur
     AND b.con_id <> 32087877
     AND (b.is_ultra = 1 OR b.is_recent = 0)
     AND b.rate_balance < 0
     AND (b.rate_liq IS NULL OR b.rate_liq < 0)
),
daily_agg AS (
    /* Compress account rows before expanding opening-date intervals. */
    SELECT
        b.DT_OPEN,
        b.is_floatrate,
        b.rep_dt,
        SUM(b.OUT_RUB) AS SUM_OUT_RUB,
        SUM(b.OUT_RUB * b.rate_use) AS weighted_rate,
        SUM(b.OUT_RUB * b.rate_trf) AS weighted_trf,
        SUM(b.OUT_RUB * COALESCE(d.rate_trf_fix, b.rate_trf))
            AS weighted_true_trf
    FROM rate_calc AS b
    LEFT JOIN ALM_TEST.alm_report.trf_dvs_history AS d
      ON d.dt_rep = b.DT_OPEN
    GROUP BY b.DT_OPEN, b.is_floatrate, b.rep_dt
)
SELECT
    a.DT_OPEN,
    a.is_floatrate,
    SUM(a.SUM_OUT_RUB) AS SUM_OUT_RUB,

    ROUND(
        SUM(a.weighted_rate)
        / NULLIF(SUM(a.SUM_OUT_RUB), 0), 7
    ) AS conrate_SRVZ,

    SUM(a.weighted_trf)
        / NULLIF(SUM(a.SUM_OUT_RUB), 0) AS trf_SRVZ,

    SUM(a.weighted_true_trf)
        / NULLIF(SUM(a.SUM_OUT_RUB), 0) AS true_trf_SRVZ,

    a.rep_dt,
    c1.date AS opn_dt_start,
    c2.date AS opn_dt_end
FROM daily_agg AS a
JOIN ALM.info.VW_calendar AS c1
  ON c1.date <= a.DT_OPEN
JOIN ALM.info.VW_calendar AS c2
  ON c2.date >= a.DT_OPEN
WHERE c1.date BETWEEN '20200101' AND GETDATE()
GROUP BY
    a.is_floatrate,
    a.DT_OPEN,
    c1.date,
    c2.date,
    a.rep_dt;
GO
