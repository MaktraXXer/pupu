SELECT
    s.con_id,
    s.dt_rep,
    s.out_rub
FROM dm_common.cdm_con_rest s
WHERE s.dt_rep = DATE '2026-11-10'
  AND s.con_id IN (
      SELECT r.con_id
      FROM dds.con_rel r
      JOIN dds.contract c
          ON c.con_id = r.con_id_rel
      WHERE r.con_rel_type = 'SECURITIZATION'
        AND c.bal_holder = 'DOM'
        AND c.dt_first_act >= DATE '2026-11-11'
        AND c.dt_first_act <  DATE '2026-11-12'
  );
