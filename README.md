SET NOCOUNT ON;

DECLARE @Today       date = CAST(GETDATE() AS date);
DECLARE @BalanceDate date = DATEADD(day, -2, @Today);
DECLARE @ExitFrom    date = '20261231', @ExitTo date = '20270110';
DECLARE @MinCash     decimal(19,2) = 500000, @MinNS decimal(19,2) = 500000;

DROP TABLE IF EXISTS #mass500;

-- Наличные за 6 месяцев до начала сегодняшнего дня. Порог на одну операцию.
;WITH cash AS (
    SELECT t.cli_id, ISNULL(t.count_in,0) AS cnt_in, ISNULL(t.count_out,0) AS cnt_out,
           ISNULL(t.[Распознано_СР],0) + ISNULL(t.[Распознано_НС],0)
         + ISNULL(t.[Распознано_ДВС],0) AS amt
    FROM ALM.ehd.VW_transfers_FL_det AS t
    WHERE t.dt_rep >= DATEADD(month,-6,@Today) AND t.dt_rep < @Today
      AND t.transaction_type = N'Наличные'
      AND t.cli_biz = N'Розница'
      AND t.cli_id IS NOT NULL
),
clients AS (
    SELECT cli_id,
           MAX(CASE WHEN amt > 0 THEN 1 ELSE 0 END) AS cash_in_flag,
           MAX(CASE WHEN amt < 0 THEN 1 ELSE 0 END) AS cash_out_flag
    FROM cash
    WHERE (cnt_in = 1 AND cnt_out = 0 AND amt >=  @MinCash)
       OR (cnt_out = 1 AND cnt_in = 0 AND amt <= -@MinCash)
    GROUP BY cli_id
)
-- Обе выборки требуют присутствия клиента в балансе на T−2.
-- При любом признаке PRIVATE среди отобранных счетов исключаем весь CLI_ID.
SELECT c.cli_id, c.cash_in_flag, c.cash_out_flag,
       SUM(CASE WHEN b.section_name = N'Срочные' AND b.ap = N'Пассив'
                 AND b.OUT_RUB > 0 AND b.DT_CLOSE >= @ExitFrom
                 AND b.DT_CLOSE < DATEADD(day,1,@ExitTo)
                THEN CAST(b.OUT_RUB AS decimal(28,6)) ELSE 0 END) AS exit_amount_rub,
       SUM(CASE WHEN b.section_name = N'Накопительный счёт' AND b.ap = N'Пассив'
                THEN CAST(b.OUT_RUB AS decimal(28,6)) ELSE 0 END) AS ns_balance_rub
INTO #mass500
FROM clients AS c
INNER JOIN ALM.ALM.vw_balance_rest_all AS b
  ON b.CLI_ID = c.cli_id AND b.DT_REP = @BalanceDate
 AND b.block_name = N'Привлечение ФЛ' AND b.od_flag = 1 AND b.cur = '810'
 AND b.section_name IN (N'Срочные',N'Накопительный счёт',N'До востребования')
GROUP BY c.cli_id, c.cash_in_flag, c.cash_out_flag
HAVING MAX(CASE WHEN b.TSegmentName = N'ДЧБО' OR b.PROD_NAME_res IN (
           N'Классический', N'Привилегия', N'Достояние', N'Достояние без опций',
           N'Достояние с пополнением и снятием', N'Достояние (перем.ст.) без опций',
           N'Достояние (перем.ст.) с пополнением и снятием'
       ) THEN 1 ELSE 0 END) = 0
OPTION (MAXDOP 1, RECOMPILE);

-- 1. Клиенты с наличными операциями
SELECT cli_id, cash_in_flag, cash_out_flag
FROM #mass500 ORDER BY cli_id;

-- 2. Клиенты из первого списка с выходом вклада или НС от 500 000 руб.
-- Обе суммы в рублях на Т−2. В объём к выходу входят все вклады с DT_CLOSE внутри периода.
;WITH flags AS (
    SELECT cli_id, cash_in_flag, cash_out_flag, ns_balance_rub, exit_amount_rub,
           CASE WHEN exit_amount_rub > 0 THEN 1 ELSE 0 END AS has_exit,
           CASE WHEN ns_balance_rub >= @MinNS THEN 1 ELSE 0 END AS has_ns_500k
    FROM #mass500
)
SELECT cli_id, has_exit, has_ns_500k,
       CASE WHEN has_exit = 1 AND has_ns_500k = 1 THEN N'Оба условия'
            WHEN has_exit = 1 THEN N'Только выход вклада'
            ELSE N'Только НС от 500 тыс.' END AS [Группа],
       CAST(ns_balance_rub AS decimal(28,2)) AS ns_balance_rub,
       CAST(exit_amount_rub AS decimal(28,2)) AS exit_amount_rub,
       cash_in_flag, cash_out_flag
FROM flags
WHERE has_exit = 1 OR has_ns_500k = 1
ORDER BY cli_id;

DROP TABLE #mass500;
