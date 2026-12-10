WITH
params AS (
    SELECT
        DATE '2026-11-29' AS dt_rep,
        654 AS prod_id,
        810 AS cur
    FROM dual
),

contracts_as_of AS (
    SELECT
        c.cli_id,
        c.con_id,
        c.dt_open,

        CASE
            WHEN c.dt_open >= ADD_MONTHS(TRUNC(p.dt_rep, 'MM'), -1)
             AND c.dt_open < TRUNC(p.dt_rep, 'MM')
            THEN 1 ELSE 0
        END AS flag_con_prev_month,

        CASE
            WHEN c.dt_open >= TRUNC(p.dt_rep, 'MM')
             AND c.dt_open < p.dt_rep + 1
            THEN 1 ELSE 0
        END AS flag_con_curr_month

    FROM dds.contract c
    CROSS JOIN params p
    WHERE c.prod_id = p.prod_id
      AND c.cur = p.cur
      AND c.dt_open < p.dt_rep + 1
      AND c.dt_close_fact > p.dt_rep
),

client_flags AS (
    SELECT
        c.*,

        MAX(c.flag_con_prev_month)
            OVER (PARTITION BY c.cli_id) AS flag_prev_month,

        MAX(c.flag_con_curr_month)
            OVER (PARTITION BY c.cli_id) AS flag_curr_month

    FROM contracts_as_of c
),

base AS (
    SELECT
        c.cli_id,
        c.con_id,
        c.dt_open,
        s.out_rub,
        t.con_rate AS rate_balance,
        j.con_attr_val,
        c.flag_prev_month,
        c.flag_curr_month,
        c.flag_con_curr_month,
        c.flag_con_prev_month

    FROM client_flags c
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
)

SELECT
    b.cli_id,
    b.con_id,
    b.dt_open,
    b.out_rub,
    b.rate_balance,
    b.con_attr_val,
    b.flag_prev_month,
    b.flag_curr_month,

    NVL(b.rate_balance, 0) * NVL(b.out_rub, 0)
        AS "Rate*OUT",

    b.flag_con_curr_month
        AS "Вклад Открыт в Текущем месяце?",

    b.flag_con_prev_month
        AS "Вклад Открыт в предыдущем месяце?"

FROM base b
CROSS JOIN params p
WHERE b.dt_open < p.dt_rep + 1
ORDER BY b.cli_id, b.dt_open;
