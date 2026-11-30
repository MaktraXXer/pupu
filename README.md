;WITH early_closed AS (

    SELECT *
    FROM #wm_close_check
    WHERE reason LIKE N'03.%'
       OR reason LIKE N'04.%'

),

attrs AS (

    SELECT
        e.week_end,
        e.cli_id,
        e.con_id,

        MAX(CAST(v.dt_open AS date)) AS dt_open,
        MAX(v.PROD_NAME_res) AS PROD_NAME_res,
        MAX(v.termdays) AS termdays,

        SUM(v.OUT_RUB * v.rate_con)
            / NULLIF(SUM(v.OUT_RUB), 0) AS rate_con

    FROM ALM.ALM.vw_balance_rest_all v

    JOIN early_closed e
        ON e.con_id = v.con_id
       AND e.cli_id = v.cli_id
       AND e.base_date = v.dt_rep

    WHERE v.dt_rep IN (
        '20260930',
        '20261007',
        '20261014',
        '20261021',
        '20261028'
    )

      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0
      AND v.rate_con IS NOT NULL
      AND ISNULL(v.is_floatrate, 0) = 0

    GROUP BY
        e.week_end,
        e.cli_id,
        e.con_id

)

SELECT
    e.cli_id,
    e.con_id,

    a.PROD_NAME_res,
    a.dt_open,

    e.close_plan AS dt_close_plan,
    e.close_history AS dt_close_fact,

    DATEDIFF(day, a.dt_open, e.close_history)
        AS actual_termdays,

    DATEDIFF(day, e.close_history, e.close_plan)
        AS days_closed_early,

    a.termdays,
    a.rate_con,

    e.bal_start AS out_rub,

    e.base_date AS balance_date,
    e.week_end,

    e.close_at_start AS dt_close_in_balance,

    e.reason

FROM early_closed e

LEFT JOIN attrs a
    ON a.cli_id = e.cli_id
   AND a.con_id = e.con_id
   AND a.week_end = e.week_end

ORDER BY e.bal_start DESC

OPTION (MAXDOP 1, RECOMPILE);
