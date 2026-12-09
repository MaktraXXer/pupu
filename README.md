WITH params AS (
    SELECT
        DATE '2026-11-29' AS dt_rep,
        654 AS prod_id,
        810 AS cur
    FROM dual
),

contracts AS (
    SELECT
        c.cli_id,
        c.prod_id,
        c.con_id,
        c.dt_open
    FROM dds.contract c
    CROSS JOIN params p
    WHERE c.prod_id = p.prod_id
      AND c.cur = p.cur
      AND c.dt_open < p.dt_rep + 1
      AND c.dt_close_fact > p.dt_rep
),

flags AS (
    SELECT
        c.cli_id,
        MAX(
            CASE
                WHEN c.dt_open >= TRUNC(ADD_MONTHS(p.dt_rep, -1), 'MM')
                 AND c.dt_open < TRUNC(p.dt_rep, 'MM')
                THEN 1 ELSE 0
            END
        ) AS flag_prev_month,
        MAX(
            CASE
                WHEN c.dt_open >= TRUNC(p.dt_rep, 'MM')
                 AND c.dt_open < p.dt_rep + 1
                THEN 1 ELSE 0
            END
        ) AS flag_curr_month
    FROM contracts c
    CROSS JOIN params p
    GROUP BY c.cli_id
)

SELECT
    c.cli_id,
    c.con_id,
    c.dt_open,
    s.out_rub,
    t.con_rate AS rate_balance,
    j.con_attr_val,
    NVL(f.flag_prev_month, 0) AS flag_prev_month,
    NVL(f.flag_curr_month, 0) AS flag_curr_month
FROM contracts c
CROSS JOIN params p

LEFT JOIN dds.con_rate t
       ON c.con_id = t.con_id
      AND p.dt_rep BETWEEN t.dt_from AND t.dt_to

LEFT JOIN dm_common.cdm_con_rest s
       ON c.con_id = s.con_id
      AND s.dt_rep = p.dt_rep

LEFT JOIN dds.con_attr j
       ON c.con_id = j.con_id
      AND j.con_attr_code = 'CLI_BIZ'
      AND p.dt_rep BETWEEN j.dt_from AND j.dt_to

LEFT JOIN flags f
       ON c.cli_id = f.cli_id

ORDER BY c.cli_id, c.dt_open;
