SELECT
    DATEADD(day, 1, b.dt_rep) AS WeekStart,
    DATEADD(day, 7, b.dt_rep) AS WeekEnd,

    SUM(b.closing) / 1e9 AS closing_all_mass,

    SUM(CASE WHEN c.cli_id IS NOT NULL
             THEN b.closing ELSE 0 END) / 1e9 AS closing_our_cohort,

    SUM(CASE WHEN c.cli_id IS NULL
             THEN b.closing ELSE 0 END) / 1e9 AS closing_missing

FROM #wm_bal b

LEFT JOIN #wm_clients c
    ON c.cli_id = b.cli_id

WHERE b.dt_rep < '20261104'

GROUP BY b.dt_rep

ORDER BY b.dt_rep

OPTION (MAXDOP 1);



DECLARE @WeekEnd date = '20261104';
DECLARE @BaseDate date = DATEADD(day,-7,@WeekEnd);

;WITH bad AS (

    SELECT cli_id, con_id, bal_start
    FROM #wm_bridge
    WHERE week_end = @WeekEnd
      AND reason LIKE N'04.%'

),

snapshot_dates AS (

    SELECT
        b.cli_id,
        b.con_id,
        MAX(CAST(v.dt_close AS date)) AS close_at_start,
        MAX(CAST(v.dt_close_plan AS date)) AS close_plan

    FROM ALM.ALM.vw_balance_rest_all v

    JOIN bad b
        ON b.cli_id = v.cli_id
       AND b.con_id = v.con_id

    WHERE v.dt_rep = @BaseDate
      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.cur = '810'
      AND v.od_flag = 1

    GROUP BY b.cli_id, b.con_id

),

history_dates AS (

    SELECT
        b.cli_id,
        b.con_id,
        MAX(CAST(h.DT_CLOSE AS date)) AS close_history

    FROM LIQUIDITY.liq.DepositContract_all h

    JOIN bad b
        ON b.con_id = h.CON_ID
       AND b.cli_id = h.CLI_ID

    WHERE h.cur = 'RUR'
      AND h.cli_short_name = N'ФЛ'

    GROUP BY b.cli_id, b.con_id

),

classified AS (

    SELECT
        b.*,

        CASE
            WHEN s.close_plan IS NULL
                THEN N'Плановая дата отсутствует'

            WHEN s.close_plan > @WeekEnd
             AND h.close_history > @BaseDate
             AND h.close_history <= @WeekEnd
                THEN N'Вероятное досрочное закрытие'

            WHEN s.close_plan > @BaseDate
             AND s.close_plan <= @WeekEnd
                THEN N'Плановый выход не учтен'

            WHEN s.close_plan <= @BaseDate
                THEN N'Плановый срок уже прошел'

            ELSE N'Прочее / закрытие не подтверждено'

        END AS reason

    FROM bad b

    LEFT JOIN snapshot_dates s
        ON s.cli_id = b.cli_id
       AND s.con_id = b.con_id

    LEFT JOIN history_dates h
        ON h.cli_id = b.cli_id
       AND h.con_id = b.con_id

)

SELECT
    reason,
    COUNT_BIG(*) AS contracts_count,
    COUNT(DISTINCT cli_id) AS clients_count,
    SUM(bal_start) / 1e9 AS volume

FROM classified

GROUP BY reason

ORDER BY SUM(bal_start) DESC

OPTION (MAXDOP 1, RECOMPILE);
