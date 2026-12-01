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




DECLARE @WeekEnd date = '20261125';
-- NULL — весь период

DROP TABLE IF EXISTS #mc_gap_detail;

;WITH chosen AS (

    SELECT *
    FROM #mc_gap
    WHERE @WeekEnd IS NULL OR week_end = @WeekEnd

),

attrs AS (

    SELECT
        g.week_end,
        g.cli_id,
        g.con_id,

        CASE
            WHEN COUNT(DISTINCT v.PROD_NAME_res) > 1
                THEN N'Несколько продуктов'
            ELSE MAX(v.PROD_NAME_res)
        END AS PROD_NAME_res,

        MAX(CAST(v.dt_open AS date)) AS dt_open,
        MAX(CAST(v.dt_close AS date)) AS dt_close_snapshot,

        MAX(v.termdays) AS termdays,

        SUM(v.OUT_RUB * v.rate_con)
            / NULLIF(SUM(v.OUT_RUB),0) AS rate_con,

        COUNT_BIG(*) AS balance_source_rows

    FROM ALM.ALM.vw_balance_rest_all v

    JOIN chosen g
        ON g.cli_id = v.cli_id
       AND g.con_id = v.con_id
       AND v.dt_rep = CASE
           WHEN g.bal_start > 0
               THEN DATEADD(day,-7,g.week_end)
           ELSE g.week_end
       END

    WHERE v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0

      AND ISNULL(v.is_floatrate,0) = 0
      AND v.rate_con IS NOT NULL
      AND v.termdays BETWEEN 28 AND 1830

      AND (
          v.TSegmentName IS NULL
          OR v.TSegmentName <> N'ДЧБО'
      )

      AND (
          v.PROD_NAME_res IS NULL
          OR v.PROD_NAME_res NOT IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
      )

      AND NOT EXISTS (
          SELECT 1
          FROM LIQUIDITY.liq.man_FloatContracts fc
          WHERE fc.CON_ID = v.CON_ID
      )

    GROUP BY
        g.week_end,
        g.cli_id,
        g.con_id

),

history AS (

    SELECT
        h.cli_id,
        h.con_id,

        MIN(CAST(h.DT_CLOSE AS date)) AS close_min,
        MAX(CAST(h.DT_CLOSE AS date)) AS close_max,

        COUNT_BIG(*) AS history_rows

    FROM LIQUIDITY.liq.DepositContract_all h

    JOIN (
        SELECT DISTINCT cli_id,con_id
        FROM chosen
        WHERE reason LIKE N'05.%'
    ) g
        ON g.cli_id = h.cli_id
       AND g.con_id = h.con_id

    WHERE h.cur = 'RUR'
      AND h.cli_short_name = N'ФЛ'

    GROUP BY h.cli_id,h.con_id

)

SELECT
    g.*,

    a.PROD_NAME_res,
    a.dt_open,
    a.dt_close_snapshot,
    a.termdays,
    a.rate_con,
    a.balance_source_rows,

    h.close_min,
    h.close_max AS dt_close_fact,

    CASE

        WHEN g.reason NOT LIKE N'05.%'
            THEN g.reason

        WHEN h.history_rows IS NULL
            THEN N'Договор отсутствует в LIQUIDITY'

        WHEN h.close_max IS NULL
            THEN N'Дата закрытия отсутствует'

        WHEN h.close_min <> h.close_max
            THEN N'Противоречивые даты закрытия'

        WHEN g.close_plan IS NULL
            THEN N'Плановая дата отсутствует или неоднозначна'

        WHEN h.close_max < DATEADD(day,-6,g.week_end)
            THEN N'Закрытие датировано до начала недели'

        WHEN h.close_max > g.week_end
            THEN N'Остаток исчез раньше даты закрытия'

        WHEN h.close_max < g.close_plan
            THEN N'Неучтенное досрочное закрытие'

        WHEN h.close_max = g.close_plan
            THEN N'Неучтенное закрытие по сроку'

        WHEN h.close_max > g.close_plan
            THEN N'Закрытие позже плановой даты'

        ELSE N'Прочее'

    END AS reason_detail

INTO #mc_gap_detail

FROM chosen g

LEFT JOIN attrs a
    ON a.cli_id = g.cli_id
   AND a.con_id = g.con_id
   AND a.week_end = g.week_end

LEFT JOIN history h
    ON h.cli_id = g.cli_id
   AND h.con_id = g.con_id

OPTION (MAXDOP 1, RECOMPILE);


/* 1. Изменение действующих вкладов по продуктам */

SELECT
    PROD_NAME_res,

    COUNT_BIG(*) AS contract_week_rows,

    SUM(CASE WHEN delta_active > 0
             THEN delta_active ELSE 0 END)/1e9 AS increase,

    SUM(CASE WHEN delta_active < 0
             THEN delta_active ELSE 0 END)/1e9 AS decrease,

    SUM(delta_active)/1e9 AS net_delta

FROM #mc_gap_detail

WHERE delta_active <> 0

GROUP BY PROD_NAME_res

ORDER BY ABS(SUM(delta_active)) DESC;


/* 2. Причины остаточного расхождения */

SELECT
    reason_detail,
    PROD_NAME_res,

    COUNT_BIG(*) AS contract_week_rows,

    SUM(residual)/1e9 AS difference,

    SUM(ABS(residual))/1e9 AS absolute_difference

FROM #mc_gap_detail

WHERE residual <> 0

GROUP BY reason_detail,PROD_NAME_res

ORDER BY ABS(SUM(residual)) DESC;


/* 3. Конкретные проблемные договоры */

SELECT TOP (100)
    week_end,
    cli_id,
    con_id,
    PROD_NAME_res,

    dt_open,
    close_plan,
    dt_close_snapshot,
    dt_close_fact,

    rate_con,
    termdays,

    bal_start,
    bal_end,
    opened,
    closed_plan,
    closed_early,
    delta_active,
    residual,

    reason_detail

FROM #mc_gap_detail

WHERE residual <> 0

ORDER BY ABS(residual) DESC;
