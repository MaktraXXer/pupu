SET NOCOUNT ON;

DECLARE @dt date = '20260415';
DECLARE @prev date;
DECLARE @next date;

DROP TABLE IF EXISTS #bal;
DROP TABLE IF EXISTS #res;

CREATE TABLE #bal (
    dt_rep date,
    cli_id bigint,
    is_retail int,
    is_private int,
    has_exit int,
    has_ns int,
    exit_td decimal(28,6),
    ns decimal(28,6),
    opened_td decimal(28,6),
    PRIMARY KEY (dt_rep, cli_id)
);

CREATE TABLE #res (
    base_date date,
    analysis_date date,
    client_group int,
    clients_count bigint,
    exit_td decimal(28,6),
    ns_start decimal(28,6),
    ns_end decimal(28,6),
    opened_td decimal(28,6)
);

WHILE @dt <= '20261115'
BEGIN

    SET @prev = DATEADD(month,-1,@dt);
    SET @next = DATEADD(month,1,@dt);

    ;WITH src AS (
        SELECT
            t.cli_id,
            CAST(t.out_rub AS decimal(28,6)) AS amt,

            CASE WHEN t.seg_name = N'Розничный бизнес'
                 THEN 1 ELSE 0 END AS is_retail,

            CASE WHEN t.TSEGMENTNAME = N'ДЧБО'
                 THEN 1 ELSE 0 END AS is_private,

            CASE WHEN t.section_name = N'Накопительный счёт'
                 THEN 1 ELSE 0 END AS is_ns,

            CASE WHEN t.section_name = N'Срочные'
                  AND t.dt_close_plan >= DATEADD(day,1,@dt)
                  AND t.dt_close_plan < DATEADD(day,1,@next)
                 THEN 1 ELSE 0 END AS is_exit,

            CASE WHEN t.section_name = N'Срочные'
                  AND t.dt_open >= DATEADD(day,1,@prev)
                  AND t.dt_open < DATEADD(day,1,@dt)
                 THEN 1 ELSE 0 END AS is_opened

        FROM ALM.ALM.VW_balance_rest_all t

        WHERE t.dt_rep = @dt
          AND t.section_name IN (
              N'Срочные',N'Накопительный счёт'
          )
          AND t.block_name = N'Привлечение ФЛ'
          AND t.acc_role = N'LIAB'
          AND t.od_flag = 1
          AND t.cur = '810'
          AND t.out_rub >= 0
          AND t.cli_id IS NOT NULL
          AND t.cli_id <> 111
    )

    INSERT INTO #bal
    SELECT
        @dt,
        cli_id,
        MAX(is_retail),
        MAX(is_private),
        MAX(is_exit),
        MAX(is_ns),
        SUM(CASE WHEN is_exit = 1 THEN amt ELSE 0 END),
        SUM(CASE WHEN is_ns = 1 THEN amt ELSE 0 END),
        SUM(CASE WHEN is_opened = 1 THEN amt ELSE 0 END)

    FROM src
    GROUP BY cli_id

    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (
        SELECT 1 FROM #bal WHERE dt_rep = @dt
    )
        THROW 50001, 'Balance snapshot not found', 1;

    IF @dt > '20260415'
    BEGIN

        INSERT INTO #res

        SELECT
            @prev,
            @dt,
            g.client_group,
            COUNT_BIG(*),

            SUM(b.exit_td),
            SUM(b.ns),
            SUM(ISNULL(e.ns,0)),
            SUM(ISNULL(e.opened_td,0))

        FROM #bal b

        LEFT JOIN #bal e
            ON e.cli_id = b.cli_id
           AND e.dt_rep = @dt

        CROSS APPLY (
            VALUES (
                CASE WHEN b.has_exit = 1 THEN 1 ELSE 2 END
            )
        ) g(client_group)

        WHERE b.dt_rep = @prev
          AND b.is_retail = 1
          AND b.is_private = 0
          AND (b.has_exit = 1 OR b.has_ns = 1)

        GROUP BY g.client_group

        OPTION (MAXDOP 1, RECOMPILE);

        DELETE FROM #bal WHERE dt_rep = @prev;

    END;

    SET @dt = DATEADD(month,1,@dt);

END;


/* Итоговая статистика и исторические коэффициенты */

;WITH agg AS (
    SELECT
        GROUPING(base_date) AS is_total,

        MIN(base_date) AS base_date,
        MAX(analysis_date) AS analysis_date,

        client_group,
        SUM(clients_count) AS clients_count,

        CAST(SUM(exit_td) AS decimal(28,6)) AS exit_td,
        CAST(SUM(ns_start) AS decimal(28,6)) AS ns_start,
        CAST(SUM(ns_end) AS decimal(28,6)) AS ns_end,
        CAST(SUM(opened_td) AS decimal(28,6)) AS opened_td

    FROM #res

    GROUP BY GROUPING SETS (
        (base_date,analysis_date,client_group),
        (client_group)
    )
)

SELECT
    CASE WHEN is_total = 1
         THEN N'Исторический коэффициент'
         ELSE N'Период'
    END AS period_type,

    base_date,
    analysis_date,

    CASE WHEN client_group = 1
         THEN N'1. С вкладами к выходу'
         ELSE N'2. Люди с НС'
    END AS client_group,

    clients_count,

    exit_td / 1e9 AS exit_td,
    ns_start / 1e9 AS ns_start,
    ns_end / 1e9 AS ns_end,
    opened_td / 1e9 AS opened_td,

    CAST(k.ret_td AS decimal(12,6)) AS retention_td,
    CAST(k.ret_ns AS decimal(12,6)) AS retention_ns,
    CAST(k.ret_total AS decimal(12,6)) AS retention_total,

    CAST(1 - k.ret_td AS decimal(12,6)) AS outflow_td,
    CAST(1 - k.ret_ns AS decimal(12,6)) AS outflow_ns,
    CAST(1 - k.ret_total AS decimal(12,6)) AS outflow_total

FROM agg

CROSS APPLY (
    VALUES (
        opened_td / NULLIF(exit_td,0),
        ns_end / NULLIF(ns_start,0),
        (ns_end + opened_td) / NULLIF(ns_start + exit_td,0)
    )
) k(ret_td,ret_ns,ret_total)

ORDER BY is_total,base_date,client_group

OPTION (MAXDOP 1, RECOMPILE);
