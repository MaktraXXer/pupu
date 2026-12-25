/*
    Запустить целиком в одном окне SSMS. Выводятся три набора результатов.
    1. Клиенты MASS с разовым внесением или снятием наличных от 500 тыс. руб.
    2. Клиенты из набора 1 с выходом хотя бы одного рублёвого вклада.
    3. Клиенты из набора 1 с общей суммой на рублёвых НС от 500 тыс. руб.
    Наборы 2 и 3 формируются независимо и могут пересекаться.
*/
SET NOCOUNT ON;

DECLARE @DateTo          date = CAST(GETDATE() AS date);  -- сегодня не входит
DECLARE @DateFrom        date = DATEADD(month,-6,@DateTo);
DECLARE @MinRub          decimal(19,2) = 500000;
DECLARE @MinNS           decimal(19,2) = 500000;
DECLARE @ExitFrom        date = '20261231';                -- включительно
DECLARE @ExitTo          date = '20270110';                -- включительно
DECLARE @BalanceOverride date = NULL;                      -- можно задать '20261224'

DECLARE @BeforeDate date = CASE WHEN @DateTo < @ExitFrom THEN @DateTo ELSE @ExitFrom END;
DECLARE @BalanceDate date;

DROP TABLE IF EXISTS #mass500_cash, #mass500_products;

-- Один раз отбираем операции. Направление определяется по распознанной сумме.
-- Смешанные и агрегированные строки не подтверждают размер отдельной операции.
;WITH cash AS
(
    SELECT
        t.cli_id,
        CAST(t.dt_rep AS date) AS op_date,
        ISNULL(t.count_in, 0)  AS cnt_in,
        ISNULL(t.count_out, 0) AS cnt_out,
        ISNULL(t.[Распознано_СР], 0)
      + ISNULL(t.[Распознано_НС], 0)
      + ISNULL(t.[Распознано_ДВС], 0) AS amt
    FROM ALM.ehd.VW_transfers_FL_det AS t
    WHERE t.dt_rep >= @DateFrom
      AND t.dt_rep <  @DateTo
      AND t.transaction_type = N'Наличные'
      AND t.cli_biz = N'Розница'
      AND t.cli_id IS NOT NULL
),
by_day AS
(
    -- Сначала отбираем операции, затем сворачиваем флаги до клиента и дня.
    SELECT cli_id, op_date,
           MAX(CASE WHEN amt >=  @MinRub THEN 1 ELSE 0 END) AS cash_in_flag,
           MAX(CASE WHEN amt <= -@MinRub THEN 1 ELSE 0 END) AS cash_out_flag
    FROM cash
    WHERE (cnt_in  = 1 AND cnt_out = 0 AND amt >=  @MinRub)
       OR (cnt_out = 1 AND cnt_in  = 0 AND amt <= -@MinRub)
    GROUP BY cli_id, op_date
)
SELECT c.cli_id,
       MAX(c.cash_in_flag)  AS cash_in_flag,
       MAX(c.cash_out_flag) AS cash_out_flag
INTO #mass500_cash
FROM by_day AS c
-- При наличии признаков PRIVATE по любому счёту исключаем этот день клиента.
-- Если на дату нет строки баланса, ориентируемся на cli_biz в платежах.
WHERE NOT EXISTS
(
    SELECT 1
    FROM ALM.ALM.vw_balance_rest_all AS b
    WHERE b.DT_REP = c.op_date
      AND b.DT_REP >= @DateFrom AND b.DT_REP < @DateTo
      AND b.CLI_ID = c.cli_id
      AND b.block_name = N'Привлечение ФЛ'
      AND b.section_name IN (N'Срочные',N'Накопительный счёт',N'До востребования')
      AND b.od_flag = 1
      AND b.cur = '810'
      AND (
          b.TSegmentName = N'ДЧБО'
          OR b.PROD_NAME_res IN (
              N'Классический',
              N'Привилегия',
              N'Достояние',
              N'Достояние без опций',
              N'Достояние с пополнением и снятием',
              N'Достояние (перем.ст.) без опций',
              N'Достояние (перем.ст.) с пополнением и снятием'
          )
      )
)
GROUP BY c.cli_id
OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_mass500_cash ON #mass500_cash(cli_id);

-- Результат 1. Исходный список с двумя независимыми флагами.
SELECT cli_id, cash_in_flag, cash_out_flag
FROM #mass500_cash
ORDER BY cli_id;

-- Находим последний общий срез до сегодняшнего дня и до начала окна выходов.
-- Проверка наличия обоих продуктов идёт по банку, до ограничения списком клиентов.
SELECT TOP (1) @BalanceDate = b.DT_REP
FROM ALM.ALM.vw_balance_rest_all AS b
WHERE b.DT_REP < @BeforeDate
  AND (@BalanceOverride IS NULL OR b.DT_REP = @BalanceOverride)
  AND b.block_name = N'Привлечение ФЛ'
  AND b.section_name = N'Срочные'
  AND b.ap = N'Пассив' AND b.od_flag = 1 AND b.cur = '810'
  AND b.OUT_RUB > 0
  AND EXISTS (
      SELECT 1
      FROM ALM.ALM.vw_balance_rest_all AS n
      WHERE n.DT_REP = b.DT_REP
        AND n.block_name = N'Привлечение ФЛ'
        AND n.section_name = N'Накопительный счёт'
        AND n.ap = N'Пассив' AND n.od_flag = 1 AND n.cur = '810'
        AND n.OUT_RUB > 0
  )
ORDER BY b.DT_REP DESC
OPTION (MAXDOP 1, RECOMPILE);

IF @BalanceDate IS NULL
    THROW 50101, N'Не найден общий баланс вкладов и НС до начала периода выходов. Проверьте @BalanceOverride и загрузку баланса.', 1;

PRINT N'Дата баланса для выборок 2 и 3 — ' + CONVERT(nvarchar(10), @BalanceDate, 104);

-- Один расчёт на клиента. Фильтр по сумме НС применяется после сложения остатков.
-- Для выходов достаточно даты и положительного остатка. Ставка может быть NULL.
SELECT c.cli_id,
       MAX(CASE WHEN b.section_name = N'Срочные' THEN 1 ELSE 0 END) AS has_exit,
       SUM(CASE WHEN b.section_name = N'Накопительный счёт'
                THEN CAST(b.OUT_RUB AS decimal(28,6)) ELSE 0 END) AS ns_balance_rub
INTO #mass500_products
FROM #mass500_cash AS c
JOIN ALM.ALM.vw_balance_rest_all AS b ON b.CLI_ID = c.cli_id
WHERE b.DT_REP = @BalanceDate
  AND b.block_name = N'Привлечение ФЛ'
  AND b.ap = N'Пассив'
  AND b.od_flag = 1
  AND b.cur = '810'
  AND (
      b.section_name = N'Накопительный счёт'
      OR (
          b.section_name = N'Срочные'
          AND b.OUT_RUB > 0
          AND b.DT_CLOSE >= @ExitFrom
          AND b.DT_CLOSE < DATEADD(day,1,@ExitTo)
      )
  )
GROUP BY c.cli_id
OPTION (MAXDOP 1, RECOMPILE);

-- Результат 2. Вклады к выходу с 31.12.2026 по 10.01.2027 включительно.
SELECT cli_id
FROM #mass500_products
WHERE has_exit = 1
ORDER BY cli_id;

-- Результат 3. НС по клиенту от 500 тыс. руб. Выход вклада не обязателен.
SELECT cli_id, CAST(ns_balance_rub AS decimal(28,2)) AS ns_balance_rub
FROM #mass500_products
WHERE ns_balance_rub >= @MinNS
ORDER BY cli_id;

DROP TABLE #mass500_products, #mass500_cash;
