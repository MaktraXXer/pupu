WITH params AS (
    SELECT
        DATE '2026-01-01' AS dt_from,
        DATE '2026-12-31' AS dt_to
    FROM dual
),
sec AS (
    SELECT DISTINCT
        r.con_id,
        TRUNC(c.dt_first_act) AS dt
    FROM dds.con_rel r
    JOIN dds.contract c
        ON c.con_id = r.con_id_rel
    CROSS JOIN params p
    WHERE r.con_rel_type = 'SECURITIZATION'
      AND c.bal_holder = 'DOM'
      AND c.dt_first_act >= p.dt_from
      AND c.dt_first_act < p.dt_to + 1
)
SELECT
    c.dt AS "Дата",
    SUM(s.out_rub) / 1e9 AS "Объем"
FROM sec c
JOIN dm_common.cdm_con_rest s
    ON s.con_id = c.con_id
   AND s.dt_rep = c.dt - 1
GROUP BY c.dt
ORDER BY c.dt;



SELECT
    s.con_id,
    s.dt_rep,
    s.out_rub
FROM dm_common.cdm_con_rest s
WHERE s.dt_rep = DATE '2026-11-09'
  AND s.con_id IN (
      SELECT r.con_id
      FROM dds.con_rel r
      JOIN dds.contract c
          ON c.con_id = r.con_id_rel
      WHERE r.con_rel_type = 'SECURITIZATION'
        AND c.bal_holder = 'DOM'
        AND c.dt_first_act >= DATE '2026-11-10'
        AND c.dt_first_act <  DATE '2026-11-11'
  );
