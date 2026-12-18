SELECT *
FROM ALM_TEST.urep_ex.fn_report_FL_NewKopilki_Flt(
    '20261216', 0
)
WHERE opn_dt_start = '20261210'
  AND opn_dt_end = '20261216'
ORDER BY DT_OPEN
OPTION (RECOMPILE);
