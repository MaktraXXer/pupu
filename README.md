CAST(
    SUM(
        CASE
            WHEN rate_con_src = 'M subsid'
            THEN (rate_con - rate_int) * out_rub
            ELSE 0
        END
    ) / NULLIF(SUM(out_rub), 0)
    AS decimal(18,6)
) AS Средневзв_Субсидия
