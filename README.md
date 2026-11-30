USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @dt date;

IF OBJECT_ID('tempdb..#wm_done') IS NULL
BEGIN

    DROP TABLE IF EXISTS #wm_bal;

    CREATE TABLE #wm_bal (
        dt_rep date,
        cli_id bigint,
        con_id bigint,

        balance_all decimal(28,2),
        balance_mass decimal(28,2),

        opened decimal(28,2),
        closing decimal(28,2)
    );

    CREATE UNIQUE CLUSTERED INDEX IX_wm_bal
        ON #wm_bal (dt_rep, cli_id, con_id);

    CREATE TABLE #wm_done (
        dt_rep date PRIMARY KEY
    );

END;


SELECT @dt = MIN(CAST(v.dt AS date))
FROM (VALUES
    ('20260930'),
    ('20261007'),
    ('20261014'),
    ('20261021'),
    ('20261028'),
    ('20261104')
) v(dt)
WHERE NOT EXISTS (
    SELECT 1
    FROM #wm_done d
    WHERE d.dt_rep = CAST(v.dt AS date)
);


IF @dt IS NOT NULL
BEGIN

    DELETE FROM #wm_bal WHERE dt_rep = @dt;

    ;WITH src AS (

        SELECT
            v.cli_id,
            v.con_id,
            v.dt_open,
            v.dt_close,
            CAST(v.OUT_RUB AS decimal(20,2)) AS amt,

            CASE
                WHEN ISNULL(v.is_floatrate,0) = 0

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

                    THEN 1 ELSE 0
            END AS is_mass

        FROM ALM.ALM.vw_balance_rest_all v

        WHERE v.dt_rep = @dt
          AND v.section_name = N'Срочные'
          AND v.block_name = N'Привлечение ФЛ'
          AND v.ap = N'Пассив'
          AND v.od_flag = 1
          AND v.cur = '810'
          AND v.OUT_RUB > 0

    )

    INSERT INTO #wm_bal

    SELECT
        @dt,
        cli_id,
        con_id,

        /* Все рублевые вклады */

        SUM(amt),

        /* Периметр Weekly MASS */

        SUM(CASE WHEN is_mass = 1
                 THEN amt ELSE 0 END),

        /* Открытия за предыдущую неделю */

        SUM(CASE
            WHEN is_mass = 1
             AND dt_open >= DATEADD(day,-6,@dt)
             AND dt_open < DATEADD(day,1,@dt)
                THEN amt ELSE 0
        END),

        /* Выходы за следующую неделю */

        SUM(CASE
            WHEN is_mass = 1
             AND dt_close >= DATEADD(day,1,@dt)
             AND dt_close < DATEADD(day,8,@dt)
                THEN amt ELSE 0
        END)

    FROM src

    GROUP BY cli_id, con_id

    OPTION (MAXDOP 1, RECOMPILE);


    IF NOT EXISTS (
        SELECT 1 FROM #wm_bal WHERE dt_rep = @dt
    )
        THROW 50001, 'Balance snapshot not found', 1;

    INSERT INTO #wm_done VALUES (@dt);

END;


SELECT
    COUNT(*) AS days_done,
    6 AS days_total,
    MAX(dt_rep) AS last_date
FROM #wm_done;
