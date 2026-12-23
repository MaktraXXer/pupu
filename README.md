SELECT
    s.Business AS [Сегмент],

    CAST(
        SUM(t.OUT_RUB) / 1000000000.0
        AS decimal(18,6)
    ) AS [Остаток, млрд руб.]

FROM ALM.ALM.vw_balance_rest_all t

JOIN #pd_ns s
    ON s.CLI_ID = t.CLI_ID

WHERE t.dt_rep = '20261221'
  AND t.section_name = N'Накопительный счёт'
  AND t.block_name = N'Привлечение ФЛ'
  AND t.od_flag = 1
  AND t.cur = '810'
  AND t.OUT_RUB > 0
  AND t.PROD_ID = 654
  AND t.rate_con > 0.14

GROUP BY s.Business

ORDER BY s.Business

OPTION (MAXDOP 1, RECOMPILE);
