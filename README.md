SET NOCOUNT ON;

DECLARE @Today       date = CAST(GETDATE() AS date);
DECLARE @BalanceDate date = DATEADD(day,-2,@Today);

DECLARE @ExitFrom date = '20261231';
DECLARE @ExitTo   date = '20270110';

DECLARE @MinCash decimal(19,2) = 500000;
DECLARE @MinNS   decimal(19,2) = 500000;

DROP TABLE IF EXISTS #mass500;


/* 1. Наличные за последние 6 месяцев */

;WITH cash AS (

    SELECT
        t.cli_id,

        ISNULL(t.count_in,0) AS cnt_in,
        ISNULL(t.count_out,0) AS cnt_out,

        ISNULL(t.[Распознано_СР],0)
      + ISNULL(t.[Распознано_НС],0)
      + ISNULL(t.[Распознано_ДВС],0) AS amt

    FROM ALM.ehd.VW_transfers_FL_det AS t

    WHERE t.dt_rep >= DATEADD(month,-6,@Today)
      AND t.dt_rep < @Today
      AND t.transaction_type = N'Наличные'
      AND t.cli_biz = N'Розница'
      AND t.cli_id IS NOT NULL

),

clients AS (

    SELECT
        cli_id,

        MAX(CASE WHEN amt > 0
                 THEN 1 ELSE 0 END) AS cash_in_flag,

        MAX(CASE WHEN amt < 0
                 THEN 1 ELSE 0 END) AS cash_out_flag

    FROM cash

    WHERE (cnt_in = 1 AND cnt_out = 0 AND amt >= @MinCash)
       OR (cnt_out = 1 AND cnt_in = 0 AND amt <= -@MinCash)

    GROUP BY cli_id

)


/* 2. Баланс Т−2. Только клиенты MASS */

SELECT
    c.cli_id,
    c.cash_in_flag,
    c.cash_out_flag,

    MAX(
        CASE
            WHEN b.section_name = N'Срочные'
             AND b.ap = N'Пассив'
             AND b.OUT_RUB > 0
             AND b.DT_CLOSE >= @ExitFrom
             AND b.DT_CLOSE < DATEADD(day,1,@ExitTo)
                THEN 1
            ELSE 0
        END
    ) AS has_exit,

    SUM(
        CASE
            WHEN b.section_name = N'Накопительный счёт'
             AND b.ap = N'Пассив'
                THEN CAST(b.OUT_RUB AS decimal(28,6))
            ELSE 0
        END
    ) AS ns_balance_rub

INTO #mass500

FROM clients AS c

INNER JOIN ALM.ALM.vw_balance_rest_all AS b
    ON b.CLI_ID = c.cli_id
   AND b.DT_REP = @BalanceDate
   AND b.block_name = N'Привлечение ФЛ'
   AND b.od_flag = 1
   AND b.cur = '810'
   AND b.section_name IN (
       N'Срочные',
       N'Накопительный счёт',
       N'До востребования'
   )

GROUP BY
    c.cli_id,
    c.cash_in_flag,
    c.cash_out_flag

/* Исключаем PRIVATE на уровне клиента */

HAVING MAX(
    CASE
        WHEN b.TSegmentName = N'ДЧБО'
          OR b.PROD_NAME_res IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
            THEN 1
        ELSE 0
    END
) = 0

OPTION (MAXDOP 1, RECOMPILE);


/* =====================================================
   SELECT 1. Все отобранные клиенты MASS
   ===================================================== */

SELECT
    cli_id,
    cash_in_flag,
    cash_out_flag

FROM #mass500

ORDER BY cli_id;


/* =====================================================
   SELECT 2. Вклады к выходу ИЛИ НС от 500 тыс.
   ===================================================== */

;WITH flags AS (

    SELECT
        cli_id,
        cash_in_flag,
        cash_out_flag,
        has_exit,
        ns_balance_rub,

        CASE
            WHEN ns_balance_rub >= @MinNS
                THEN 1
            ELSE 0
        END AS has_ns_500k

    FROM #mass500

)

SELECT
    cli_id,
    has_exit,
    has_ns_500k,

    CASE
        WHEN has_exit = 1 AND has_ns_500k = 1
            THEN N'Оба условия'
        WHEN has_exit = 1
            THEN N'Только выход вклада'
        ELSE N'Только НС от 500 тыс.'
    END AS [Группа],

    CAST(ns_balance_rub AS decimal(28,2)) AS ns_balance_rub,

    cash_in_flag,
    cash_out_flag

FROM flags

WHERE has_exit = 1
   OR has_ns_500k = 1

ORDER BY cli_id;

DROP TABLE #mass500;
