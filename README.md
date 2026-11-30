SET NOCOUNT ON;

DECLARE @BaseDate date = '20260930';
DECLARE @FinalDate date = '20261104';

IF (SELECT COUNT(*) FROM #wm_done) <> 6
    THROW 50001, 'Calculation not completed', 1;

DROP TABLE IF EXISTS #wm_clients;
DROP TABLE IF EXISTS #wm_bridge;


/* 1. Фиксированная когорта клиентов */

SELECT DISTINCT cli_id
INTO #wm_clients

FROM #wm_bal

WHERE cli_id IS NOT NULL
  AND (
      (dt_rep > @BaseDate AND opened > 0)
      OR
      (dt_rep < @FinalDate AND closing > 0)
  );

CREATE UNIQUE CLUSTERED INDEX IX_wm_clients
ON #wm_clients (cli_id);


/* 2. Остатки и движения по договорам */

;WITH contract_week AS (

    SELECT
        v.week_end,
        s.cli_id,
        s.con_id,

        CAST(SUM(CASE WHEN v.is_end = 0
                 THEN s.balance_mass ELSE 0 END)
             AS decimal(28,2)) AS bal_start,

        CAST(SUM(CASE WHEN v.is_end = 1
                 THEN s.balance_mass ELSE 0 END)
             AS decimal(28,2)) AS bal_end,

        CAST(SUM(CASE WHEN v.is_end = 1
                 THEN s.opened ELSE 0 END)
             AS decimal(28,2)) AS opened,

        CAST(SUM(CASE WHEN v.is_end = 0
                 THEN s.closing ELSE 0 END)
             AS decimal(28,2)) AS closed,

        CAST(SUM(CASE WHEN v.is_end = 0
                 THEN s.balance_all ELSE 0 END)
             AS decimal(28,2)) AS all_start,

        CAST(SUM(CASE WHEN v.is_end = 1
                 THEN s.balance_all ELSE 0 END)
             AS decimal(28,2)) AS all_end

    FROM #wm_bal s

    JOIN #wm_clients c
        ON c.cli_id = s.cli_id

    CROSS APPLY (
        VALUES
            (s.dt_rep, 1),
            (DATEADD(day,7,s.dt_rep), 0)
    ) v(week_end, is_end)

    WHERE v.week_end > @BaseDate
      AND v.week_end <= @FinalDate

    GROUP BY
        v.week_end,
        s.cli_id,
        s.con_id

),

calc AS (

    SELECT
        *,

        bal_end - bal_start AS balance_delta,

        opened - closed AS flow_delta,

        bal_end - bal_start - opened + closed AS residual

    FROM contract_week

)

SELECT
    *,

    CASE

        WHEN residual = 0
            THEN N'00. Расхождения нет'

        WHEN con_id IS NULL
            THEN N'01. Не определен CON_ID'

        WHEN closed > 0 AND bal_end > 0
            THEN N'02. Вклад к выходу сохранился на балансе'

        WHEN bal_start > 0 AND bal_end = 0
         AND all_end > 0
            THEN N'03. Вклад вышел из периметра MASS'

        WHEN bal_start > 0 AND bal_end = 0
            THEN N'04. Вклад выбыл без полного учета в выходах'

        WHEN bal_start = 0 AND bal_end > 0
         AND all_start > 0
            THEN N'05. Вклад вошел в периметр MASS'

        WHEN bal_start = 0 AND bal_end > 0
            THEN N'06. Вклад появился без полного учета в открытиях'

        WHEN bal_start > 0 AND opened > 0
            THEN N'07. Открытие договора с начальным остатком'

        WHEN bal_start > 0 AND bal_end > 0
            THEN N'08. Изменение остатка действующего вклада'

        ELSE N'09. Прочие расхождения'

    END AS reason

INTO #wm_bridge

FROM calc

OPTION (MAXDOP 1, RECOMPILE);


/* 3. Количество клиентов */

SELECT COUNT_BIG(*) AS clients_count
FROM #wm_clients;


/* 4. Главная сверка по неделям и за весь период */

SELECT
    CASE WHEN GROUPING(week_end) = 1
         THEN DATEADD(day,1,@BaseDate)
         ELSE DATEADD(day,-6,week_end)
    END AS WeekStart,

    ISNULL(week_end,@FinalDate) AS WeekEnd,

    CASE WHEN GROUPING(week_end) = 1
         THEN N'ИТОГО'
         ELSE N'Неделя'
    END AS period_type,

    CASE WHEN GROUPING(week_end) = 1
         THEN SUM(CASE WHEN week_end = '20261007'
                       THEN bal_start ELSE 0 END)
         ELSE SUM(bal_start)
    END / 1e9 AS balance_start,

    CASE WHEN GROUPING(week_end) = 1
         THEN SUM(CASE WHEN week_end = @FinalDate
                       THEN bal_end ELSE 0 END)
         ELSE SUM(bal_end)
    END / 1e9 AS balance_end,

    SUM(opened) / 1e9 AS opened,

    SUM(closed) / 1e9 AS closed,

    SUM(flow_delta) / 1e9 AS weekly_delta,

    SUM(balance_delta) / 1e9 AS actual_delta,

    SUM(residual) / 1e9 AS difference,

    SUM(all_end - all_start) / 1e9 AS all_td_delta

FROM #wm_bridge

GROUP BY GROUPING SETS (
    (week_end),
    ()
)

ORDER BY GROUPING(week_end), week_end

OPTION (MAXDOP 1);


/* 5. Причины расхождения */

SELECT
    reason,

    COUNT_BIG(*) AS contract_week_rows,
    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(opened) / 1e9 AS opened,
    SUM(closed) / 1e9 AS closed,

    SUM(balance_delta) / 1e9 AS actual_delta,

    SUM(residual) / 1e9 AS difference,

    SUM(ABS(residual)) / 1e9 AS abs_difference

FROM #wm_bridge

WHERE residual <> 0

GROUP BY reason

ORDER BY ABS(SUM(residual)) DESC

OPTION (MAXDOP 1);


/* 6. Конкретные договоры с наибольшим расхождением */

SELECT TOP (100)
    week_end,
    cli_id,
    con_id,
    reason,

    bal_start,
    bal_end,
    opened,
    closed,

    flow_delta,
    balance_delta,
    residual,

    all_start,
    all_end

FROM #wm_bridge

WHERE residual <> 0

ORDER BY ABS(residual) DESC

OPTION (MAXDOP 1);
