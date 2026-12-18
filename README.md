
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
    OUTER APPLY (
        /* Intended ULTRA fallback: positive manual rate on day +1 or +2.
           Only needed in the legacy negative-rate cases. */
        SELECT MIN(CAST(t.rate_con AS decimal(9,4))) AS rate_pos
        FROM ALM.ALM.vw_balance_rest_all AS t
        WHERE b.con_id <> 32087877
          AND (b.is_ultra = 1 OR b.is_recent = 0)
          AND b.rate_balance < 0
          AND (b.rate_liq IS NULL OR b.rate_liq < 0)
          AND t.con_id = b.con_id
          AND t.dt_rep > b.rep_dt
          AND t.dt_rep <= DATEADD(day, 2, b.rep_dt)
          AND t.cur = b.cur
          AND t.section_name = N'Накопительный счёт'
          AND t.block_name = N'Привлечение ФЛ'
          AND t.od_flag = 1
          AND t.OUT_RUB IS NOT NULL
          AND t.rate_con_src = N'счет ультра,вручную'
          AND CAST(t.rate_con AS decimal(9,4)) > 0
    ) AS p
),
base AS (
    SELECT
        b.DT_OPEN,
        b.is_floatrate,
        b.OUT_RUB,
        b.rate_use,
        b.rate_trf,
        d.rate_trf_fix AS true_rate_trf,
        b.rep_dt,
        c1.date AS opn_dt_start,
        c2.date AS opn_dt_end
    FROM rate_calc AS b
    JOIN ALM.info.VW_calendar AS c1
      ON c1.date <= b.DT_OPEN
    JOIN ALM.info.VW_calendar AS c2
      ON c2.date >= b.DT_OPEN
    LEFT JOIN ALM_TEST.alm_report.trf_dvs_history AS d
      ON d.dt_rep = b.DT_OPEN
    WHERE c1.date BETWEEN '20200101' AND GETDATE()
)
SELECT
    DT_OPEN,
    is_floatrate,
    SUM(OUT_RUB) AS SUM_OUT_RUB,

    ROUND(
        SUM(OUT_RUB * rate_use)
        / NULLIF(SUM(OUT_RUB), 0), 7
    ) AS conrate_SRVZ,

    SUM(OUT_RUB * rate_trf)
        / NULLIF(SUM(OUT_RUB), 0) AS trf_SRVZ,

    SUM(OUT_RUB * COALESCE(true_rate_trf, rate_trf))
        / NULLIF(SUM(OUT_RUB), 0) AS true_trf_SRVZ,

    rep_dt,
    opn_dt_start,
    opn_dt_end
FROM base
GROUP BY
    is_floatrate,
    DT_OPEN,
    opn_dt_start,
    opn_dt_end,
    rep_dt;
GO
