USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @dt date;

IF OBJECT_ID('tempdb..#nov26_bal') IS NULL
BEGIN
    CREATE TABLE #nov26_bal (
        dt_rep date NOT NULL,
        cli_id bigint NOT NULL,

        td decimal(28,2),
        ns decimal(28,2),
        dvs decimal(28,2),

        ns_mass decimal(28,2),

        td_due_dec decimal(28,2),
        td_due_later decimal(28,2),

        has_private int,

        PRIMARY KEY CLUSTERED (dt_rep, cli_id)
    );

    CREATE TABLE #nov26_bal_done (
        dt_rep date PRIMARY KEY
    );
END;

SELECT @dt = MIN(CAST(v.dt AS date))
FROM (VALUES ('20261031'), ('20261201')) v(dt)
WHERE NOT EXISTS (
    SELECT 1
    FROM #nov26_bal_done d
    WHERE d.dt_rep = CAST(v.dt AS date)
);

IF @dt IS NOT NULL
BEGIN

    DELETE FROM #nov26_bal WHERE dt_rep = @dt;

    ;WITH src AS (
        SELECT
            t.cli_id,
            t.section_name,
            t.dt_close_plan,
            CAST(t.out_rub AS decimal(28,2)) AS amt,

            CASE
                WHEN t.TSegmentName = N'ДЧБО'
                  OR t.PROD_NAME_res IN (
                      N'Классический',
                      N'Привилегия',
                      N'Достояние',
                      N'Достояние без опций',
                      N'Достояние с пополнением и снятием',
                      N'Достояние (перем.ст.) без опций',
                      N'Достояние (перем.ст.) с пополнением и снятием'
                  )
                THEN 1 ELSE 0
            END AS is_private

        FROM ALM.ALM.vw_balance_rest_all t

        WHERE t.dt_rep = @dt
          AND t.cli_id IS NOT NULL
          AND t.section_name IN (
              N'Срочные',
              N'Накопительный счёт',
              N'До востребования'
          )
          AND t.block_name = N'Привлечение ФЛ'
          AND t.acc_role = 'LIAB'
          AND t.od_flag = 1
          AND t.cur = '810'
          AND t.out_rub > 0
    )

    INSERT INTO #nov26_bal

    SELECT
        @dt,
        cli_id,

        SUM(CASE WHEN section_name = N'Срочные'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Накопительный счёт'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'До востребования'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Накопительный счёт'
                  AND is_private = 0
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Срочные'
                  AND @dt = '20261201'
                  AND dt_close_plan >= '20261202'
                  AND dt_close_plan < '20270101'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Срочные'
                  AND @dt = '20261201'
                  AND dt_close_plan >= '20270101'
                 THEN amt ELSE 0 END),

        MAX(is_private)

    FROM src

    GROUP BY cli_id

    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (
        SELECT 1 FROM #nov26_bal WHERE dt_rep = @dt
    )
        THROW 50001, 'Balance snapshot not found', 1;

    INSERT INTO #nov26_bal_done VALUES (@dt);

END;

SELECT
    dt_rep,
    COUNT_BIG(*) AS clients_count,
    SUM(td)/1e9 AS td,
    SUM(ns)/1e9 AS ns,
    SUM(dvs)/1e9 AS dvs,
    SUM(ns_mass)/1e9 AS ns_mass
FROM #nov26_bal
GROUP BY dt_rep
ORDER BY dt_rep
OPTION (MAXDOP 1);
