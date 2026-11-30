SET NOCOUNT ON;

DECLARE @DateFrom date = '20261001';
DECLARE @DateTo date = '20261104';

DROP TABLE IF EXISTS #wm_close_check;

;WITH bad AS (

    SELECT
        week_end,
        DATEADD(day,-7,week_end) AS base_date,
        cli_id,
        con_id,
        bal_start

    FROM #wm_bridge

    WHERE week_end BETWEEN @DateFrom AND @DateTo
      AND reason LIKE N'04.%'

),

snapshot_dates AS (

    SELECT
        b.week_end,
        b.cli_id,
        b.con_id,

        MAX(CAST(v.dt_close AS date)) AS close_at_start,
        MAX(CAST(v.dt_close_plan AS date)) AS close_plan

    FROM ALM.ALM.vw_balance_rest_all v

    JOIN bad b
        ON b.cli_id = v.cli_id
       AND b.con_id = v.con_id
       AND b.base_date = v.dt_rep

    WHERE v.dt_rep IN (
        '20260930',
        '20261007',
        '20261014',
        '20261021',
        '20261028'
    )

      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.cur = '810'
      AND v.od_flag = 1

    GROUP BY
        b.week_end,
        b.cli_id,
        b.con_id

),

history_dates AS (

    SELECT
        b.cli_id,
        b.con_id,

        MIN(CAST(h.DT_CLOSE AS date)) AS close_history_min,
        MAX(CAST(h.DT_CLOSE AS date)) AS close_history

    FROM LIQUIDITY.liq.DepositContract_all h

    JOIN (
        SELECT DISTINCT cli_id, con_id
        FROM bad
    ) b
        ON b.con_id = h.CON_ID
       AND b.cli_id = h.CLI_ID

    WHERE h.cur = 'RUR'
      AND h.cli_short_name = N'ФЛ'

    GROUP BY b.cli_id, b.con_id

)

SELECT
    b.*,

    s.close_at_start,
    s.close_plan,
    h.close_history,

    CASE

        WHEN s.close_plan IS NULL
            THEN N'01. Плановая дата отсутствует'

        WHEN h.close_history_min <> h.close_history
            THEN N'02. Несколько дат закрытия в истории'

        WHEN h.close_history > b.base_date
         AND h.close_history <= b.week_end
         AND h.close_history < s.close_plan
         AND s.close_plan > b.week_end
            THEN N'03. Досрочное закрытие вне плановой недели'

        WHEN h.close_history > b.base_date
         AND h.close_history <= b.week_end
         AND h.close_history < s.close_plan
            THEN N'04. Досрочное закрытие внутри плановой недели'

        WHEN s.close_plan > b.base_date
         AND s.close_plan <= b.week_end
            THEN N'05. Плановый выход не учтен'

        WHEN s.close_plan <= b.base_date
            THEN N'06. Плановый срок уже прошел'

        ELSE N'07. Прочее / закрытие не подтверждено'

    END AS reason

INTO #wm_close_check

FROM bad b

LEFT JOIN snapshot_dates s
    ON s.cli_id = b.cli_id
   AND s.con_id = b.con_id
   AND s.week_end = b.week_end

LEFT JOIN history_dates h
    ON h.cli_id = b.cli_id
   AND h.con_id = b.con_id

OPTION (MAXDOP 1, RECOMPILE);


/* 1. Причины за весь период */

SELECT
    reason,
    COUNT_BIG(*) AS contracts_count,
    COUNT(DISTINCT cli_id) AS clients_count,
    SUM(bal_start) / 1e9 AS volume

FROM #wm_close_check

GROUP BY reason

ORDER BY SUM(bal_start) DESC;


/* 2. Причины по неделям */

SELECT
    DATEADD(day,-6,week_end) AS WeekStart,
    week_end AS WeekEnd,
    reason,

    COUNT_BIG(*) AS contracts_count,
    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(bal_start) / 1e9 AS volume

FROM #wm_close_check

GROUP BY week_end, reason

ORDER BY week_end, reason;


/* 3. Итоговый объем досрочных закрытий */

SELECT
    COUNT_BIG(*) AS contracts_count,

    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(CASE WHEN reason LIKE N'03.%'
               OR reason LIKE N'04.%'
             THEN bal_start ELSE 0 END) / 1e9
        AS early_closed,

    SUM(bal_start) / 1e9 AS total_missing,

    SUM(CASE WHEN reason NOT LIKE N'03.%'
              AND reason NOT LIKE N'04.%'
             THEN bal_start ELSE 0 END) / 1e9
        AS remaining_unexplained

FROM #wm_close_check;
