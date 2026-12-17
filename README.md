USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @DateFrom date = '20251231';
DECLARE @DateTo date = '20261130';

DECLARE @MonthsPerRun int = 2;
DECLARE @MaxRunSeconds int = 420;

DECLARE @RunStart datetime2 = SYSDATETIME();
DECLARE @Done int = 0;
DECLARE @dt date;
DECLARE @Msg nvarchar(200);

IF OBJECT_ID('tempdb..#m26_done') IS NULL
BEGIN

    CREATE TABLE #m26_done (
        dt_rep date NOT NULL PRIMARY KEY
    );

    CREATE TABLE #m26_bal (
        dt_rep date NOT NULL,
        cli_id bigint NULL,
        product_type tinyint NOT NULL,
        bonus_code tinyint NOT NULL,
        first_open date NULL,
        out_rub decimal(28,2) NOT NULL
    );

    CREATE CLUSTERED INDEX IX_m26_bal
        ON #m26_bal (dt_rep,cli_id);

    CREATE TABLE #m26_bonus (
        con_id bigint NOT NULL PRIMARY KEY,
        bonus_code tinyint NOT NULL
    );

END;

SELECT @dt = ISNULL(
    EOMONTH(MAX(dt_rep),1),
    @DateFrom
)
FROM #m26_done;


WHILE @dt <= @DateTo
  AND @Done < @MonthsPerRun
BEGIN

    IF DATEDIFF(second,@RunStart,SYSDATETIME())
        >= @MaxRunSeconds
        BREAK;

    SET @Msg = CONCAT(
        N'Сбор баланса: ',
        CONVERT(varchar(10),@dt,120)
    );

    RAISERROR(N'%s',0,1,@Msg) WITH NOWAIT;

    DROP TABLE IF EXISTS #m26_raw;

    DELETE FROM #m26_bal
    WHERE dt_rep = @dt;


    /* Баланс масс-сегмента */

    SELECT
        v.cli_id,

        CASE WHEN v.section_name = N'Срочные'
             THEN v.con_id END AS con_id,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN 1
            WHEN v.section_name = N'Накопительный счёт'
                THEN 2
            WHEN v.section_name = N'До востребования'
                THEN 3
        END AS product_type,

        MIN(CAST(v.dt_open AS date)) AS first_open,

        SUM(CAST(v.out_rub AS decimal(28,2)))
            AS out_rub

    INTO #m26_raw

    FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)

    WHERE v.dt_rep = @dt
      AND v.block_name = N'Привлечение ФЛ'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.out_rub > 0

      AND v.section_name IN (
          N'Срочные',
          N'Накопительный счёт',
          N'До востребования'
      )

      AND (
          v.section_name <> N'Срочные'
          OR v.ap = N'Пассив'
      )

      AND (
          v.section_name <> N'Накопительный счёт'
          OR v.acc_role = N'LIAB'
      )

      AND ISNULL(v.TSegmentName,N'') <> N'ДЧБО'

      AND ISNULL(v.prod_name_res,N'') NOT IN (
          N'Классический',
          N'Привилегия',
          N'Достояние',
          N'Достояние без опций',
          N'Достояние с пополнением и снятием',
          N'Достояние (перем.ст.) без опций',
          N'Достояние (перем.ст.) с пополнением и снятием'
      )

    GROUP BY

        v.cli_id,

        CASE WHEN v.section_name = N'Срочные'
             THEN v.con_id END,

        CASE
            WHEN v.section_name = N'Срочные'
                THEN 1
            WHEN v.section_name = N'Накопительный счёт'
                THEN 2
            WHEN v.section_name = N'До востребования'
                THEN 3
        END

    OPTION (MAXDOP 1, RECOMPILE);


    IF NOT EXISTS (SELECT 1 FROM #m26_raw)
        THROW 50001,N'Отсутствует баланс на отчетную дату',1;


    /* Надбавки: собираем один раз по договору */

    INSERT INTO #m26_bonus (
        con_id,
        bonus_code
    )

    SELECT
        c.con_id,

        CASE
            WHEN ISNULL(TRY_CAST(a.[Нов] AS int),0) = 1
                THEN 1

            WHEN ISNULL(TRY_CAST(a.[НДП] AS int),0) = 1
              OR ISNULL(TRY_CAST(a.[НДМ] AS int),0) = 1
                THEN 2

            ELSE 3
        END

    FROM (
        SELECT DISTINCT con_id
        FROM #m26_raw
        WHERE product_type = 1
          AND con_id IS NOT NULL
    ) c

    OUTER APPLY (
        SELECT TOP (1)
            a.[Нов],
            a.[НДП],
            a.[НДМ]

        FROM ALM.ehd.attr_DepoFLConditions a WITH (NOLOCK)

        WHERE a.con_id = c.con_id

        ORDER BY
            a.DT_UPDATE DESC,
            a.loaddate DESC
    ) a

    WHERE NOT EXISTS (
        SELECT 1
        FROM #m26_bonus b
        WHERE b.con_id = c.con_id
    )

    OPTION (MAXDOP 1, RECOMPILE);


    /* Сохраняем компактный баланс по клиентам */

    INSERT INTO #m26_bal

    SELECT
        @dt,
        r.cli_id,
        r.product_type,

        CASE
            WHEN r.product_type = 1
                THEN ISNULL(b.bonus_code,3)
            ELSE 0
        END,

        MIN(r.first_open),
        SUM(r.out_rub)

    FROM #m26_raw r

    LEFT JOIN #m26_bonus b
        ON b.con_id = r.con_id

    GROUP BY
        r.cli_id,
        r.product_type,

        CASE
            WHEN r.product_type = 1
                THEN ISNULL(b.bonus_code,3)
            ELSE 0
        END;

    INSERT INTO #m26_done VALUES (@dt);

    SET @Done = @Done + 1;
    SET @dt = EOMONTH(@dt,1);

END;


/* Статус */

SELECT
    COUNT(*) AS months_done,
    DATEDIFF(month,@DateFrom,@DateTo)+1 AS months_total,
    MAX(dt_rep) AS last_date,

    CASE
        WHEN MAX(dt_rep) = @DateTo
            THEN N'Готово'
        ELSE N'Продолжить сбор'
    END AS stage

FROM #m26_done;
