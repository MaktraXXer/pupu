/* 5. НС за 29.11–21.12 без деления на участников выгрузки */

DECLARE @NSFrom date = '20261129';

;WITH src AS (
    SELECT
        t.CLI_ID,
        t.DT_REP,
        t.OUT_RUB,
        t.rate_con,
        CASE WHEN t.TSegmentName = N'ДЧБО'
             THEN 1 ELSE 0 END AS priv
    FROM ALM.ALM.vw_balance_rest_all t
    WHERE t.DT_REP IN (@NSFrom, @DateTo)
      AND t.section_name = N'Накопительный счёт'
      AND t.block_name = N'Привлечение ФЛ'
      AND t.od_flag = 1
      AND t.cur = '810'
      AND t.OUT_RUB > 0
      AND t.CLI_ID IS NOT NULL
),
cli AS (
    SELECT
        CLI_ID,

        COALESCE(
            MAX(CASE WHEN DT_REP = @DateTo THEN priv END),
            MAX(priv)
        ) AS priv,

        SUM(CASE WHEN DT_REP = @NSFrom
                 THEN OUT_RUB ELSE 0 END) AS v0,

        SUM(CASE WHEN DT_REP = @DateTo
                 THEN OUT_RUB ELSE 0 END) AS v1,

        SUM(CASE WHEN DT_REP = @NSFrom
                 THEN OUT_RUB * rate_con END) AS wr0,

        SUM(CASE WHEN DT_REP = @DateTo
                 THEN OUT_RUB * rate_con END) AS wr1,

        SUM(CASE WHEN DT_REP = @NSFrom AND rate_con IS NOT NULL
                 THEN OUT_RUB ELSE 0 END) AS w0,

        SUM(CASE WHEN DT_REP = @DateTo AND rate_con IS NOT NULL
                 THEN OUT_RUB ELSE 0 END) AS w1

    FROM src
    GROUP BY CLI_ID
),
agg AS (
    SELECT
        CASE
            WHEN COALESCE(c.is_private,s.priv) = 1 THEN 'PRIVATE'
            WHEN p.CLI_ID IS NOT NULL THEN 'PREMIUM'
            ELSE 'MASS'
        END AS Business,

        SUM(s.v0) AS v0,
        SUM(s.v1) AS v1,
        SUM(s.wr0) AS wr0,
        SUM(s.wr1) AS wr1,
        SUM(s.w0) AS w0,
        SUM(s.w1) AS w1

    FROM cli s
    LEFT JOIN #pd_clients c ON c.CLI_ID = s.CLI_ID
    LEFT JOIN #pd_prem p ON p.CLI_ID = s.CLI_ID

    GROUP BY
        CASE
            WHEN COALESCE(c.is_private,s.priv) = 1 THEN 'PRIVATE'
            WHEN p.CLI_ID IS NOT NULL THEN 'PREMIUM'
            ELSE 'MASS'
        END
)
SELECT
    Business AS [Сегмент],

    CAST(v0 / 1e9 AS decimal(18,6)) AS [НС 29.11],
    CAST(wr0 / NULLIF(w0,0) AS decimal(12,8)) AS [Ставка была],

    CAST(v1 / 1e9 AS decimal(18,6)) AS [НС 21.12],
    CAST(wr1 / NULLIF(w1,0) AS decimal(12,8)) AS [Ставка стала],

    CAST((v1-v0) / 1e9 AS decimal(18,6)) AS [Дельта НС],

    CAST(
        CASE WHEN v0=w0 AND v1=w1
             THEN (ISNULL(wr1,0)-ISNULL(wr0,0))
                  / NULLIF(v1-v0,0)
        END AS decimal(12,8)
    ) AS [Ставка прироста]

FROM agg
ORDER BY CASE Business
    WHEN 'MASS' THEN 1
    WHEN 'PREMIUM' THEN 2
    ELSE 3 END

OPTION (MAXDOP 1, RECOMPILE);
