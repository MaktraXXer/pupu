WITH
params AS (
    SELECT
        DATE '2026-11-29' AS dt_rep,
        654 AS prod_id,
        810 AS cur
    FROM dual
),

contracts_as_of AS (
    SELECT DISTINCT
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
      AND c.dt_close_fact > p.dt_rep
      AND c.dt_open < p.dt_rep + 1
),

rests AS (
    SELECT
        s.con_id,
        SUM(NVL(s.out_rub, 0)) AS out_rub,
        COUNT(s.out_rub) AS rest_count
    FROM dm_common.cdm_con_rest s
    CROSS JOIN params p
    WHERE s.dt_rep = p.dt_rep
      AND EXISTS (
          SELECT 1
          FROM contracts_as_of c
          WHERE c.con_id = s.con_id
      )
    GROUP BY s.con_id
),

rates AS (
    SELECT
        t.con_id,
        CASE
            WHEN COUNT(DISTINCT t.con_rate) = 1
            THEN MIN(t.con_rate)
        END AS rate_balance
    FROM dds.con_rate t
    CROSS JOIN params p
    WHERE p.dt_rep BETWEEN t.dt_from AND t.dt_to
      AND EXISTS (
          SELECT 1
          FROM contracts_as_of c
          WHERE c.con_id = t.con_id
      )
    GROUP BY t.con_id
),

base AS (
    SELECT
        c.*,
        NVL(s.out_rub, 0) AS out_rub,
        NVL(s.rest_count, 0) AS rest_count,
        r.rate_balance,

        MAX(c.flag_con_prev_month)
            OVER (PARTITION BY c.cli_id) AS flag_prev_month,

        MAX(c.flag_con_curr_month)
            OVER (PARTITION BY c.cli_id) AS flag_curr_month,

        MAX(
            CASE
                WHEN c.flag_con_curr_month = 1
                 AND NVL(s.out_rub, 0) > 0
                THEN 1 ELSE 0
            END
        ) OVER (PARTITION BY c.cli_id) AS curr_has_money

    FROM contracts_as_of c
    LEFT JOIN rests s ON c.con_id = s.con_id
    LEFT JOIN rates r ON c.con_id = r.con_id
),

data AS (
    SELECT
        b.*,

        CASE
            WHEN flag_prev_month = 0 AND flag_curr_month = 0 THEN 1
            WHEN flag_prev_month = 1 AND flag_curr_month = 0 THEN 2
            WHEN flag_prev_month = 1 AND flag_curr_month = 1 THEN 3
            WHEN flag_prev_month = 0 AND flag_curr_month = 1 THEN 4
        END AS client_group,

        CASE
            WHEN flag_con_prev_month = 1 THEN 1
            WHEN flag_con_curr_month = 1 THEN 2
            ELSE 0
        END AS con_group,

        out_rub * NVL(rate_balance, 0) AS rate_out,

        CASE
            WHEN rate_balance IS NULL THEN ABS(out_rub)
            ELSE 0
        END AS missing_rate_out

    FROM base b
),

report_groups AS (
    SELECT 0 AS sort_id, 'Итого НС' AS segment FROM dual
    UNION ALL
    SELECT 1, 'Нет НС прошлого и текущего месяца' FROM dual
    UNION ALL
    SELECT 2, 'НС только прошлого месяца' FROM dual
    UNION ALL
    SELECT 3, 'НС прошлого и текущего месяца' FROM dual
    UNION ALL
    SELECT 4, 'НС только текущего месяца' FROM dual
    UNION ALL
    SELECT 5, 'В т.ч. текущие НС без средств' FROM dual
    UNION ALL
    SELECT 6, 'В т.ч. текущие НС со средствами' FROM dual
),

agg AS (
    SELECT
        p.dt_rep,
        g.sort_id,
        g.segment,

        COUNT(DISTINCT b.cli_id) AS clients,
        COUNT(DISTINCT b.con_id) AS contracts,

        NVL(SUM(b.out_rub), 0) AS total_out,
        NVL(SUM(b.rate_out), 0) AS total_rate_out,
        NVL(SUM(b.missing_rate_out), 0) AS total_missing_rate,

        SUM(CASE WHEN b.con_group = 0
                 THEN b.out_rub ELSE 0 END) AS old_out,

        SUM(CASE WHEN b.con_group = 0
                 THEN b.rate_out ELSE 0 END) AS old_rate_out,

        SUM(CASE WHEN b.con_group = 0
                 THEN b.missing_rate_out ELSE 0 END) AS old_missing_rate,

        SUM(CASE WHEN b.con_group = 1
                 THEN b.out_rub ELSE 0 END) AS prev_out,

        SUM(CASE WHEN b.con_group = 1
                 THEN b.rate_out ELSE 0 END) AS prev_rate_out,

        SUM(CASE WHEN b.con_group = 1
                 THEN b.missing_rate_out ELSE 0 END) AS prev_missing_rate,

        SUM(CASE WHEN b.con_group = 2
                 THEN b.out_rub ELSE 0 END) AS curr_out,

        SUM(CASE WHEN b.con_group = 2
                 THEN b.rate_out ELSE 0 END) AS curr_rate_out,

        SUM(CASE WHEN b.con_group = 2
                 THEN b.missing_rate_out ELSE 0 END) AS curr_missing_rate,

        COUNT(DISTINCT CASE
            WHEN b.rest_count = 0 THEN b.con_id
        END) AS no_rest_count,

        MAX(b.dt_open) AS max_dt_open

    FROM report_groups g
    CROSS JOIN params p
    LEFT JOIN data b
           ON g.sort_id = 0
           OR g.sort_id = b.client_group
           OR (
               g.sort_id = 5
               AND b.client_group = 3
               AND b.curr_has_money = 0
           )
           OR (
               g.sort_id = 6
               AND b.client_group = 3
               AND b.curr_has_money = 1
           )

    GROUP BY p.dt_rep, g.sort_id, g.segment
)

SELECT
    dt_rep,
    segment,
    clients,
    contracts,

    ROUND(total_out / 1e6, 3) AS total_mln,

    CASE WHEN total_missing_rate = 0 THEN
        ROUND(100 * total_rate_out / NULLIF(total_out, 0), 4)
    END AS total_rate_pct,

    ROUND(old_out / 1e6, 3) AS old_ns_mln,

    CASE WHEN old_missing_rate = 0 THEN
        ROUND(100 * old_rate_out / NULLIF(old_out, 0), 4)
    END AS old_ns_rate_pct,

    ROUND(prev_out / 1e6, 3) AS prev_ns_mln,

    CASE WHEN prev_missing_rate = 0 THEN
        ROUND(100 * prev_rate_out / NULLIF(prev_out, 0), 4)
    END AS prev_ns_rate_pct,

    ROUND(curr_out / 1e6, 3) AS curr_ns_mln,

    CASE WHEN curr_missing_rate = 0 THEN
        ROUND(100 * curr_rate_out / NULLIF(curr_out, 0), 4)
    END AS curr_ns_rate_pct,

    ROUND(total_missing_rate / 1e6, 3) AS missing_rate_mln,
    no_rest_count,
    max_dt_open

FROM agg
ORDER BY sort_id;
