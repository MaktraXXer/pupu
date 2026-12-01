SET NOCOUNT ON;

DROP TABLE IF EXISTS #mc_gap;

SELECT
    r.*,

    ISNULL(s.balance_all,0) AS all_start,
    ISNULL(e.balance_all,0) AS all_end,

    s.close_plan,

    x.residual,

    CASE
        WHEN x.residual = 0
            THEN N'00. Изменение действующих вкладов учтено'

        WHEN r.cli_id IS NULL OR r.con_id IS NULL
            THEN N'01. Отсутствует идентификатор'

        WHEN r.bal_start > 0 AND r.bal_end > 0
         AND r.closed_plan > 0
            THEN N'02. Плановый выход остался на балансе'

        WHEN r.bal_start > 0 AND r.bal_end > 0
         AND r.opened > 0
            THEN N'03. Открытие уже действующего вклада'

        WHEN r.bal_start > 0 AND r.bal_end = 0
         AND e.balance_all > 0
            THEN N'04. Выход из периметра MASS'

        WHEN r.bal_start > 0 AND r.bal_end = 0
            THEN N'05. Неучтенное выбытие вклада'

        WHEN r.bal_start = 0 AND r.bal_end > 0
         AND s.balance_all > 0
            THEN N'06. Вход в периметр MASS'

        WHEN r.bal_start = 0 AND r.bal_end > 0
            THEN N'07. Неучтенное появление вклада'

        ELSE N'08. Прочие расхождения'

    END AS reason

INTO #mc_gap

FROM #mc_result r

LEFT JOIN #mc_bal s
    ON s.cli_id = r.cli_id
   AND s.con_id = r.con_id
   AND s.dt_rep = DATEADD(day,-7,r.week_end)

LEFT JOIN #mc_bal e
    ON e.cli_id = r.cli_id
   AND e.con_id = r.con_id
   AND e.dt_rep = r.week_end

CROSS APPLY (
    VALUES (
        r.bal_end - r.bal_start
        - r.opened
        + r.closed_plan
        + r.closed_early
        - r.delta_active
    )
) x(residual)

WHERE x.residual <> 0
   OR r.delta_active <> 0

OPTION (MAXDOP 1, RECOMPILE);


/* Итоговое разложение расхождения */

SELECT
    ISNULL(reason,N'ИТОГО') AS reason,

    COUNT_BIG(*) AS contract_week_rows,
    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(CASE WHEN delta_active > 0
             THEN delta_active ELSE 0 END)/1e9
        AS active_increase,

    SUM(CASE WHEN delta_active < 0
             THEN delta_active ELSE 0 END)/1e9
        AS active_decrease,

    SUM(delta_active)/1e9 AS active_net,

    SUM(residual)/1e9 AS difference_final,

    SUM(ABS(residual))/1e9 AS absolute_difference,

    SUM(delta_active + residual)/1e9
        AS difference_weekly

FROM #mc_gap

GROUP BY GROUPING SETS (
    (reason),
    ()
)

ORDER BY GROUPING(reason), reason

OPTION (MAXDOP 1, RECOMPILE);
