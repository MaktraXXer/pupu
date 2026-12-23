USE [ALM_TEST];
SET NOCOUNT ON;

-- Меняйте только эти три даты (ГГГГММДД).
DECLARE @ReportDate date = '20261031';  -- дата баланса
DECLARE @OpenFrom   date = '20261001';  -- открыты с этой даты включительно
DECLARE @OpenTo     date = '20261031';  -- открыты по эту дату включительно

-- Открытия PRIVATE без маркетплейсов. Одна таблица в млрд руб.
-- Объём равен положительному остатку на @ReportDate, а не первоначальному взносу.
-- Строки «из них» входят в итоги. Округление выполняется после группировки.
IF @ReportDate IS NULL OR @OpenFrom IS NULL OR @OpenTo IS NULL
    THROW 50100, N'Заполните все три даты.', 1;
IF @OpenFrom > @OpenTo
    THROW 50102, N'Начало периода открытий позже его окончания.', 1;
IF @OpenTo > @ReportDate
    THROW 50103, N'Дата баланса должна быть не раньше последней даты открытий.', 1;

DECLARE @eps decimal(12,9) = 0.0000005;
DECLARE @Title nvarchar(120) = CONCAT(
    N'Открытия PRIVATE с ', CONVERT(char(10),@OpenFrom,104),
    N' по ', CONVERT(char(10),@OpenTo,104),
    N' | баланс на ', CONVERT(char(10),@ReportDate,104));

-- В постоянных таблицах ничего не меняется.
DROP TABLE IF EXISTS #pdr_budget, #pdr_days, #pdr_open, #pdr_hist,
                     #pdr_target, #pdr_price, #pdr_bal;

-- 1. Срез и отбор из PRIVATE Weekly. Срок для поиска базовой ставки.
DECLARE @MP TABLE
(
    prod_name_res nvarchar(300)
        COLLATE Cyrillic_General_CI_AS PRIMARY KEY
);
INSERT INTO @MP
SELECT DISTINCT
    m.prod_name_res COLLATE Cyrillic_General_CI_AS
FROM (VALUES
      (N'ДОМа надёжно')
    , (N'Всё в ДОМ')
    , (N'Надёжный')
    , (N'Надёжный VIP')
    , (N'Надёжный премиум')
    , (N'Надёжныйпромо')
    , (N'Надёжный промо')
    , (N'Надёжный старт')
    , (N'Надёжный T2')
    , (N'Надёжный Т2')
    , (N'Надёжный Мегафон')
    , (N'Надёжныйпрайм')
    , (N'Надёжный прайм')
    , (N'Надёжный процент')
    , (N'Надёжныйпроцент')
    , (N'Могучий')
) m(prod_name_res);

;WITH src AS
(
    SELECT
        CASE
            WHEN v.PROD_ID = 347
              OR v.PROD_NAME_res = N'Российский Капитал VIP'
              OR v.PROD_ID = 3459
              OR v.PROD_NAME_RES = N'Процент на старте'
            THEN 1 ELSE 0
        END AS is_advance,
        v.CON_ID, v.PROD_NAME_res,
        v.CLI_ID,
        v.OUT_RUB,
        v.termdays,
        v.rate_con,
        v.conv,
        CAST(v.dt_open AS date) AS dt_open,
        CASE
            WHEN ISNULL(v.is_floatrate,0) = 1
              OR v.PROD_NAME_res LIKE N'Достояние (перем.ст.)%'
              OR EXISTS (
                  SELECT 1
                  FROM LIQUIDITY.liq.man_FloatContracts fc
                  WHERE fc.CON_ID = v.CON_ID
              )
            THEN 1 ELSE 0
        END AS is_float,
        CASE
            WHEN v.termdays BETWEEN 26 AND 44 THEN 31
            WHEN v.termdays BETWEEN 45 AND 70 THEN 61
            WHEN v.termdays BETWEEN 85 AND 119 THEN 91
            WHEN v.termdays BETWEEN 120 AND 140 THEN 122
            WHEN v.termdays BETWEEN 141 AND 170 THEN 151
            WHEN v.termdays BETWEEN 175 AND 200 THEN 181
            WHEN v.termdays BETWEEN 201 AND 230 THEN 212
            WHEN v.termdays BETWEEN 231 AND 250 THEN 243
            WHEN v.termdays BETWEEN 251 AND 290 THEN 274
            WHEN v.termdays BETWEEN 340 AND 405 THEN 367
            WHEN v.termdays BETWEEN 540 AND 621 THEN 550
            WHEN v.termdays BETWEEN 720 AND 763 THEN 730
            WHEN v.termdays BETWEEN 1090 AND 1140 THEN 1100
            WHEN v.termdays BETWEEN 1450 AND 1475 THEN 1460
            WHEN v.termdays BETWEEN 1795 AND 1830 THEN 1825
            ELSE v.termdays
        END AS base_term
    FROM ALM.ALM.vw_balance_rest_all v
    WHERE v.DT_REP = @ReportDate
      AND v.dt_open >= @OpenFrom
      AND v.dt_open < DATEADD(day,1,@OpenTo)
      AND v.section_name = N'Срочные'
      AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив'
      AND v.od_flag = 1
      AND v.cur = '810'
      AND v.OUT_RUB > 0
      AND v.termdays BETWEEN 28 AND 1830
      AND (
          v.TSegmentName = N'ДЧБО'
          OR v.PROD_NAME_res IN (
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
          SELECT 1 FROM @MP mp
          WHERE mp.prod_name_res = v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS
      )
)

SELECT s.*, CAST(s.OUT_RUB AS decimal(20,2)) AS rub
INTO #pdr_bal
FROM src s
OPTION (MAXDOP 1, RECOMPILE);

IF NOT EXISTS (SELECT 1 FROM #pdr_bal)
BEGIN
    DECLARE @Msg nvarchar(300) = CONCAT(@Title,
        N'. Нет подходящих вкладов с положительным остатком. Проверьте период и наличие среза.');
    THROW 50101, @Msg, 1;
END;

-- 2. Сравниваем ставку и сумму из среза со справочниками на дату открытия.
-- Надбавки нужны только для разбивки столбцов.
-- По каждому договору берётся последняя доступная запись об условиях.
;WITH rates AS (
    SELECT s.CLI_ID,s.CON_ID,s.dt_open,s.rub,s.is_advance,s.is_float,s.rate_con,d.promo_rate,
           CASE WHEN b.raw_rate>1 THEN b.raw_rate/100.0 ELSE b.raw_rate END AS base_rate,
           CASE WHEN TRY_CONVERT(int,a.[Нов])=1 OR TRY_CONVERT(int,a.[НДП])=1
                  OR TRY_CONVERT(int,a.[НДМ])=1 THEN 1 ELSE 0 END AS tagged
    FROM #pdr_bal s
    OUTER APPLY (
        SELECT TOP (1) d.promo_rate
        FROM ALM_TEST.WORK.promo_new_money_rate_dict d
        WHERE s.is_advance = 0 AND s.is_float = 0
          AND s.dt_open BETWEEN d.date_from AND d.date_to
          AND s.termdays BETWEEN d.term_min AND d.term_max
          AND s.OUT_RUB BETWEEN d.amount_from AND d.amount_to
          AND d.conv_type = CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
                                 THEN 'AT_THE_END' ELSE 'NOT_AT_THE_END' END
          AND ABS(s.rate_con-d.promo_rate) <= @eps
        ORDER BY d.id DESC
    ) d
    OUTER APPLY (
        SELECT TOP (1) TRY_CONVERT(decimal(18,8),b.[rate]) AS raw_rate
        FROM ALM_TEST.alm_history.base_rates b
        WHERE s.is_advance = 0 AND s.is_float = 0 AND b.[customer segment] = 'private'
          AND TRY_CONVERT(int,b.[term]) = s.base_term
          AND b.[convention] = CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
                                    THEN 'at the end' ELSE 'every month' END
          AND b.start_date <= s.dt_open AND (b.end_date IS NULL OR b.end_date >= s.dt_open)
        ORDER BY b.start_date DESC
    ) b
    OUTER APPLY (
        SELECT TOP (1) a.[Нов], a.[НДП], a.[НДМ]
        FROM ALM.ehd.attr_DepoFLConditions a
        WHERE a.CON_ID = s.CON_ID
        ORDER BY a.DT_UPDATE DESC, a.loaddate DESC
    ) a
)
-- Коды групп совпадают с номерами строк в итоговой выборке.
-- Авансовый вклад имеет приоритет даже при наличии признака плавающей ставки.
SELECT CLI_ID,CON_ID,dt_open,rub,tagged,
       CASE WHEN is_advance=1 THEN 11
            WHEN is_float=1 THEN 9
            WHEN rate_con IS NULL OR base_rate IS NULL THEN 11
            WHEN rate_con<=base_rate+@eps THEN 10
            WHEN ABS(rate_con-0.1500)<=@eps THEN 7  -- отдельно в любом месяце
            WHEN promo_rate IS NOT NULL THEN 2
            ELSE 8 END AS grp
INTO #pdr_price
FROM rates
OPTION (MAXDOP 1, RECOMPILE);
DROP TABLE #pdr_bal;

-- 3. История нужна только для клиентов с вкладом по тарифу НД.
-- Для них берём все подходящие рублёвые договоры, в том числе вне PRIVATE.
SELECT DISTINCT CLI_ID,dt_open
INTO #pdr_target
FROM #pdr_price
WHERE grp=2 AND CLI_ID IS NOT NULL;
CREATE UNIQUE CLUSTERED INDEX ix_target ON #pdr_target(CLI_ID,dt_open);

SELECT h.CLI_ID, h.CON_ID, MIN(CAST(h.DT_OPEN AS date)) AS dt_open
INTO #pdr_hist
FROM LIQUIDITY.liq.DepositContract_all h
JOIN (SELECT DISTINCT CLI_ID FROM #pdr_target) i ON i.CLI_ID=h.CLI_ID
WHERE h.DT_OPEN < DATEADD(day,1,@OpenTo) AND h.CON_ID IS NOT NULL
  AND h.cli_short_name=N'ФЛ' AND h.cur='RUR'
  AND (h.PROD_NAME IS NULL OR h.PROD_NAME NOT IN (
       N'Агентские эскроу ФЛ по ставке КС+спред',N'Спец. банк.счёт',N'Залоговый',
       N'Агентские эскроу ФЛ по ставке КС/2',N'Эскроу',
       N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'))
GROUP BY h.CLI_ID,h.CON_ID
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_hist ON #pdr_hist(CLI_ID,CON_ID);

-- Учитываем все фиксированные вклады выше базы у клиента на дату открытия НД.
-- Вклад под 15% участвует в делении общего прироста, в строку НД не входит.
;WITH deals AS (
    SELECT DISTINCT p.CLI_ID,p.CON_ID,p.dt_open
    FROM #pdr_price p
    JOIN #pdr_target t ON t.CLI_ID=p.CLI_ID AND t.dt_open=p.dt_open
    WHERE p.grp IN (2,7,8)
),
first_dates AS (
    SELECT CLI_ID,MIN(dt_open) AS first_dt FROM #pdr_hist GROUP BY CLI_ID
)
SELECT p.*, f.first_dt, h.dt_open AS hist_open, a.open_rub
INTO #pdr_open
FROM deals p
LEFT JOIN first_dates f ON f.CLI_ID=p.CLI_ID
LEFT JOIN #pdr_hist h ON h.CLI_ID=p.CLI_ID AND h.CON_ID=p.CON_ID
OUTER APPLY (
    SELECT SUM(CAST(s.OUT_RUB AS decimal(24,6))) AS open_rub
    FROM LIQUIDITY.liq.DepositContract_Saldo s
    WHERE s.CON_ID=p.CON_ID AND f.first_dt<@OpenFrom
      AND s.DT_FROM<DATEADD(day,1,p.dt_open)
      AND (s.DT_TO IS NULL OR s.DT_TO>=p.dt_open)
      AND s.OUT_RUB IS NOT NULL
) a
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_open ON #pdr_open(CLI_ID,dt_open,CON_ID);

-- Для действующего клиента один общий прирост на дату.
-- Если есть договор с непроверенной суммой, не распределяем весь этот день.
SELECT CLI_ID,dt_open,
       CAST(SUM(open_rub) AS decimal(24,6)) AS day_open,
       MAX(CASE WHEN open_rub IS NULL OR open_rub<=0 OR hist_open IS NULL
                     OR hist_open<>dt_open THEN 1 ELSE 0 END) AS bad_day
INTO #pdr_days
FROM #pdr_open
WHERE first_dt<@OpenFrom
GROUP BY CLI_ID,dt_open;
CREATE UNIQUE CLUSTERED INDEX ix_days ON #pdr_days(CLI_ID,dt_open);

-- Для каждого клиента рассчитываем отдельное окно на каждый месяц открытий.
-- Начало окна всегда 1-го числа предыдущего месяца, даже при открытии в середине месяца.
-- Для скорости считаем только даты изменения остатка, границы месяцев и даты открытий.
;WITH months AS (
    SELECT CLI_ID, DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1) AS month_start,
           MAX(dt_open) AS last_dt
    FROM #pdr_days
    GROUP BY CLI_ID,YEAR(dt_open),MONTH(dt_open)
),
limits AS (
    SELECT CLI_ID,month_start,DATEADD(month,-1,month_start) AS prev_start,last_dt
    FROM months
),
clipped AS (
    SELECT w.CLI_ID,w.month_start,w.last_dt,CAST(s.OUT_RUB AS decimal(24,6)) AS amt,
           (SELECT MAX(v.dt) FROM (VALUES (w.prev_start),(h.dt_open),(CAST(s.DT_FROM AS date))) v(dt)) AS d1,
           CASE WHEN s.DT_TO<w.last_dt THEN CAST(s.DT_TO AS date) ELSE w.last_dt END AS d2
    FROM limits w
    JOIN #pdr_hist h ON h.CLI_ID=w.CLI_ID AND h.dt_open<=w.last_dt
    JOIN LIQUIDITY.liq.DepositContract_Saldo s
      ON s.CON_ID=h.CON_ID AND s.DT_FROM<DATEADD(day,1,w.last_dt)
     AND (s.DT_TO IS NULL OR s.DT_TO>=w.prev_start)
    WHERE s.OUT_RUB IS NOT NULL
),
events AS (
    SELECT c.CLI_ID,c.month_start,e.dt,e.delta
    FROM clipped c
    CROSS APPLY (VALUES (c.d1,c.amt),(DATEADD(day,1,c.d2),-c.amt)) e(dt,delta)
    WHERE c.d1<=c.d2 AND e.dt<=c.last_dt
    UNION ALL SELECT CLI_ID,month_start,prev_start,0 FROM limits
    UNION ALL SELECT CLI_ID,month_start,month_start,0 FROM limits
    UNION ALL SELECT CLI_ID,DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),dt_open,0 FROM #pdr_days
),
daily AS (
    SELECT CLI_ID,month_start,dt,SUM(delta) AS change_rub
    FROM events GROUP BY CLI_ID,month_start,dt
),
balances AS (
    SELECT CLI_ID,month_start,dt,CAST(SUM(change_rub) OVER (
        PARTITION BY CLI_ID,month_start ORDER BY dt ROWS UNBOUNDED PRECEDING) AS decimal(24,6)) AS bal
    FROM daily
),
peaks AS (
    SELECT CLI_ID,month_start,dt,bal,
       MAX(CASE WHEN dt<month_start THEN bal END) OVER (
           PARTITION BY CLI_ID,month_start) AS previous_peak,
       MAX(CASE WHEN dt>=month_start THEN bal END) OVER (
           PARTITION BY CLI_ID,month_start ORDER BY dt
           ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS current_peak
    FROM balances
),
comp AS (
    SELECT d.*,p.bal,
           CASE WHEN ISNULL(p.previous_peak,0)>=ISNULL(p.current_peak,0)
                THEN ISNULL(p.previous_peak,0) ELSE ISNULL(p.current_peak,0) END AS prev_peak
    FROM #pdr_days d
    JOIN peaks p ON p.CLI_ID=d.CLI_ID AND p.dt=d.dt_open
                AND p.month_start=DATEFROMPARTS(YEAR(d.dt_open),MONTH(d.dt_open),1)
)
SELECT c.*,
       CAST(CASE WHEN bad_day=1 OR day_open<=0 THEN NULL
                 WHEN bal<=prev_peak THEN 0
                 WHEN bal-prev_peak>=day_open-0.01 THEN 1
                 ELSE (bal-prev_peak)/NULLIF(day_open,0) END AS decimal(18,12)) AS growth_share
INTO #pdr_budget
FROM comp c
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_budget ON #pdr_budget(CLI_ID,dt_open);

-- 4. Для тарифа НД разделяем остаток на дату баланса по доле прироста в день открытия.
-- Точка сравнения — максимум предыдущего месяца и дней месяца открытия до даты вклада.
-- Как в PRIVATE_v1, новый клиент не имел подходящего рублёвого договора до @OpenFrom.
;WITH measured AS (
    SELECT p.grp,p.rub,p.tagged,
           CASE WHEN p.grp<>2 THEN NULL
                WHEN o.hist_open IS NULL OR o.hist_open<>p.dt_open THEN NULL
                WHEN o.first_dt>=@OpenFrom THEN p.rub
                WHEN b.growth_share IS NOT NULL
                    THEN CAST(p.rub*b.growth_share AS decimal(24,2))
           END AS new_rub
    FROM #pdr_price p
    LEFT JOIN #pdr_open o ON p.grp=2 AND o.CLI_ID=p.CLI_ID
                         AND o.CON_ID=p.CON_ID AND o.dt_open=p.dt_open
    LEFT JOIN #pdr_budget b ON p.grp=2 AND b.CLI_ID=p.CLI_ID AND b.dt_open=p.dt_open
),
-- До разворота строк сводим данные до одной записи на группу и признак надбавки.
totals AS (
    SELECT grp,tagged,
           CAST(SUM(rub) AS decimal(28,2)) AS total_rub,
           CAST(SUM(ISNULL(new_rub,0)) AS decimal(28,2)) AS fresh_rub,
           CAST(SUM(ISNULL(rub-new_rub,0)) AS decimal(28,2)) AS old_rub,
           CAST(SUM(CASE WHEN new_rub IS NULL THEN rub ELSE 0 END) AS decimal(28,2)) AS unknown_rub
    FROM measured
    GROUP BY grp,tagged
)
-- 5. Единственная выдача. В каждой из трёх сумм 1 = 2 + 6, 2 = 3 + 4 + 5, 6 = 7 + 8 + 9 + 10 + 11.
SELECT v.item AS [Показатель],
       CAST(SUM(v.amt) / 1000000000.0 AS decimal(18,6)) AS [Всего],
       CAST(SUM(CASE WHEN t.tagged=1 THEN v.amt ELSE 0 END)
            / 1000000000.0 AS decimal(18,6)) AS [С надбавкой НОВ НДП НДМ],
       CAST(SUM(CASE WHEN t.tagged=0 THEN v.amt ELSE 0 END)
            / 1000000000.0 AS decimal(18,6)) AS [Без метки]
FROM totals t
CROSS APPLY (VALUES
    (1, @Title, t.total_rub),
    (2, N'По тарифу новых денег', CASE WHEN t.grp=2 THEN t.total_rub ELSE 0 END),
    (3, N'   из них новые клиенты и прирост действующих', CASE WHEN t.grp=2 THEN t.fresh_rub ELSE 0 END),
    (4, N'   из них старые средства', CASE WHEN t.grp=2 THEN t.old_rub ELSE 0 END),
    (5, N'   из них недостаточно данных', CASE WHEN t.grp=2 THEN t.unknown_rub ELSE 0 END),
    (6, N'Вне тарифа новых денег', CASE WHEN t.grp<>2 THEN t.total_rub ELSE 0 END),
    (7, N'   из них 15% выше базы', CASE WHEN t.grp=7 THEN t.total_rub ELSE 0 END),
    (8, N'   из них прочие ставки выше базы', CASE WHEN t.grp=8 THEN t.total_rub ELSE 0 END),
    (9, N'   из них вклады с плавающей ставкой', CASE WHEN t.grp=9 THEN t.total_rub ELSE 0 END),
    (10, N'   из них базовая ставка или ниже', CASE WHEN t.grp=10 THEN t.total_rub ELSE 0 END),
    (11, N'   из них иные вклады', CASE WHEN t.grp=11 THEN t.total_rub ELSE 0 END)
) v(pos,item,amt)
GROUP BY v.pos,v.item
ORDER BY v.pos
OPTION (MAXDOP 1, RECOMPILE);

DROP TABLE #pdr_budget, #pdr_days, #pdr_open, #pdr_hist, #pdr_target, #pdr_price;
