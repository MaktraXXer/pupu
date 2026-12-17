, AvansSource AS (
    SELECT
        dt_from,
        dt_to,
        term,
        CAST(rate AS decimal(18,8)) AS rate
    FROM [ALM_TEST].[alm_history].[avans_transfert_rates]
    WHERE cur = 810
      AND IS_AVANCE = 1
      AND convention = 'at the end'
),
AvansSegments AS (
    SELECT
        dt_from,
        dt_to,
        term,
        rate,
        LEAD(term) OVER (
            PARTITION BY dt_from, dt_to
            ORDER BY term
        ) AS term_next,
        LEAD(rate) OVER (
            PARTITION BY dt_from, dt_to
            ORDER BY term
        ) AS rate_next
    FROM AvansSource
),
AvansInterpolated AS (
    SELECT
        s.dt_from,
        s.dt_to,
        t.val_ AS term,
        CAST(
            CASE
                WHEN t.val_ = s.term THEN s.rate
                ELSE s.rate
                    + (t.val_ - s.term) * 1.0
                    * (s.rate_next - s.rate)
                    / NULLIF(s.term_next - s.term, 0)
            END AS decimal(18,8)
        ) AS rate
    FROM AvansSegments s
    INNER JOIN ALM.info.vw_counter t
        ON t.val_ >= s.term
       AND t.val_ < ISNULL(s.term_next, s.term + 1)
)

--------------
CASE
    WHEN dep.[PROD_NAME] = 'Российский Капитал VIP'
         AND dep.[DT_OPEN] >= '20261207'
    THEN ISNULL(av.rate, dep.[MonthlyCONV_ALM_TransfertRate])

    WHEN ISNULL(dep.[ALM_LiquidityRate], 0) <> 0
    THEN dep.[MonthlyCONV_ALM_TransfertRate]
    ELSE
    CASE
----------

LEFT JOIN AvansInterpolated av
    ON dep.[DT_OPEN] >= av.dt_from
   AND dep.[DT_OPEN] < av.dt_to
   AND dep.[MATUR] = av.term
   AND dep.[PROD_NAME] = 'Российский Капитал VIP'
   AND dep.[DT_OPEN] >= '20261207'
