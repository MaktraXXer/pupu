USE [ALM_TEST];
SET NOCOUNT ON;

-- Запустить целиком. Одна таблица, 4 строки на каждый месяц. Объёмы в млрд руб.
-- Каждая дата задаёт календарный месяц. Указывайте только завершённые месяцы.
DECLARE @FirstMonth date = '20260101';
DECLARE @LastMonth  date = '20261130';

IF @FirstMonth IS NULL OR @LastMonth IS NULL OR EOMONTH(@FirstMonth)>EOMONTH(@LastMonth)
    THROW 50101, N'Проверьте границы периода.', 1;
DECLARE @Start date = DATEFROMPARTS(YEAR(@FirstMonth),MONTH(@FirstMonth),1);
DECLARE @End date = EOMONTH(@LastMonth);
DECLARE @m date = @Start, @eps decimal(12,9) = 0.0000005;

DROP TABLE IF EXISTS #nd26_months,#nd26_bal,#nd26_base,#nd26_price,#nd26_target,
                     #nd26_hist,#nd26_open,#nd26_days,#nd26_budget,#nd26_marks;

-- Цикл создаёт только календарь. История клиентов обрабатывается сразу за весь период.
CREATE TABLE #nd26_months (
    dt_rep date NOT NULL PRIMARY KEY, month_start date NOT NULL, ready bit NOT NULL
);
WHILE @m<=@End
BEGIN
    INSERT #nd26_months (dt_rep,month_start,ready) VALUES (EOMONTH(@m),@m,1);
    SET @m=DATEADD(month,1,@m);
END;

-- 1. Вклады PRIVATE, открытые в месяце среза и сохранившие положительный остаток.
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

;WITH src AS (
    SELECT m.dt_rep,m.month_start,v.CON_ID,v.CLI_ID,v.OUT_RUB,v.termdays,v.rate_con,
           CAST(v.dt_open AS date) AS dt_open,
           CASE WHEN ISNULL(v.conv,'AT_THE_END')='AT_THE_END' THEN 1 ELSE 0 END AS at_end,
        CASE
            WHEN v.PROD_ID = 347
              OR v.PROD_NAME_res = N'Российский Капитал VIP'
              OR v.PROD_ID = 3459
              OR v.PROD_NAME_RES = N'Процент на старте'
            THEN 1 ELSE 0
        END AS is_advance,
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
    FROM #nd26_months m
    JOIN ALM.ALM.vw_balance_rest_all v ON v.dt_rep=m.dt_rep
       AND v.dt_open>=m.month_start AND v.dt_open<DATEADD(day,1,m.dt_rep)
    WHERE v.dt_rep BETWEEN EOMONTH(@Start) AND @End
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
INTO #nd26_bal
FROM src s
OPTION(MAXDOP 1, RECOMPILE);

-- 2. Ставка базы PRIVATE на дату открытия. Один поиск на сочетание даты, срока и выплаты.
;WITH keys_used AS (
    SELECT DISTINCT dt_open,base_term,at_end
    FROM #nd26_bal
    WHERE is_advance=0 AND is_float=0 AND rate_con IS NOT NULL
)
SELECT k.dt_open,k.base_term,k.at_end,
       CASE WHEN b.raw_rate>1 THEN b.raw_rate/100.0 ELSE b.raw_rate END AS base_rate
INTO #nd26_base
FROM keys_used k
OUTER APPLY (
    SELECT TOP (1) TRY_CONVERT(decimal(18,8),b.[rate]) AS raw_rate
    FROM ALM_TEST.alm_history.base_rates b
    WHERE b.[customer segment]='private' AND TRY_CONVERT(int,b.[term])=k.base_term
      AND b.[convention]=CASE WHEN k.at_end=1 THEN 'at the end' ELSE 'every month' END
      AND b.start_date<=k.dt_open AND (b.end_date IS NULL OR b.end_date>=k.dt_open)
    ORDER BY b.start_date DESC
) b
OPTION(MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_base ON #nd26_base(dt_open,base_term,at_end);

-- Строгое совпадение со справочником. Любые 15% выше базы остаются вне тарифа НД.
-- Прочие ставки выше базы нужны для деления прироста между вкладами одного дня.
SELECT s.dt_rep,s.month_start,s.CLI_ID,s.CON_ID,s.dt_open,s.rub,
       CASE WHEN d.id IS NOT NULL THEN 1 ELSE 0 END AS is_nd,
       CASE WHEN b.base_rate IS NULL THEN 1 ELSE 0 END AS missing_base
INTO #nd26_price
FROM #nd26_bal s
LEFT JOIN #nd26_base b ON b.dt_open=s.dt_open AND b.base_term=s.base_term AND b.at_end=s.at_end
OUTER APPLY (
    SELECT TOP (1) d.id
    FROM ALM_TEST.WORK.promo_new_money_rate_dict d
    WHERE ABS(s.rate_con-0.1500)>@eps
      AND s.dt_open BETWEEN d.date_from AND d.date_to
      AND s.termdays BETWEEN d.term_min AND d.term_max
      AND s.OUT_RUB BETWEEN d.amount_from AND d.amount_to
      AND d.conv_type=CASE WHEN s.at_end=1 THEN 'AT_THE_END' ELSE 'NOT_AT_THE_END' END
      AND ABS(s.rate_con-d.promo_rate)<=@eps
    ORDER BY d.id DESC
) d
WHERE s.is_advance=0 AND s.is_float=0 AND s.rate_con IS NOT NULL
  AND (s.rate_con>b.base_rate+@eps OR b.base_rate IS NULL)
OPTION(MAXDOP 1, RECOMPILE);

-- Не подменяем отсутствие среза или всего справочника за месяц нулём.
UPDATE m SET ready=0
FROM #nd26_months m
WHERE NOT EXISTS (SELECT 1 FROM #nd26_bal s WHERE s.dt_rep=m.dt_rep)
   OR NOT EXISTS (SELECT 1 FROM ALM_TEST.WORK.promo_new_money_rate_dict d
                  WHERE d.date_from<=m.dt_rep AND d.date_to>=m.month_start)
   OR NOT EXISTS (SELECT 1 FROM ALM_TEST.alm_history.base_rates b
                  WHERE b.[customer segment]='private' AND b.start_date<=m.dt_rep
                    AND (b.end_date IS NULL OR b.end_date>=m.month_start))
   OR (EXISTS (SELECT 1 FROM #nd26_price p WHERE p.dt_rep=m.dt_rep AND p.is_nd=1 AND p.missing_base=1)
       AND NOT EXISTS (SELECT 1 FROM #nd26_price p WHERE p.dt_rep=m.dt_rep AND p.is_nd=1 AND p.missing_base=0));
IF EXISTS (SELECT 1 FROM #nd26_months WHERE ready=0)
    PRINT N'NULL по месяцу: проверьте срез PRIVATE и наличие сопоставимых справочных ставок.';
IF EXISTS (SELECT 1 FROM #nd26_price WHERE is_nd=1 AND missing_base=1)
    PRINT N'Есть совпадения с тарифом НД без базы. Они исключены по правилам отчёта.';

DROP TABLE #nd26_bal,#nd26_base;
CREATE CLUSTERED INDEX ix_price ON #nd26_price(CLI_ID,dt_open,CON_ID);

-- Только тариф НД. Берём последнюю доступную запись, как в отчёте за отдельный месяц.
-- Несколько отметок на одном вкладе считаются один раз. Нет записи = без метки.
SELECT p.dt_rep,p.month_start,p.CLI_ID,p.CON_ID,p.dt_open,p.rub,
       CASE WHEN TRY_CONVERT(int,a.[Нов])=1 OR TRY_CONVERT(int,a.[НДП])=1
                  OR TRY_CONVERT(int,a.[НДМ])=1 THEN 1 ELSE 0 END AS tagged
INTO #nd26_marks
FROM #nd26_price p
OUTER APPLY (
    SELECT TOP (1) a.[Нов],a.[НДП],a.[НДМ]
    FROM ALM.ehd.attr_DepoFLConditions a
    WHERE a.CON_ID=p.CON_ID
    ORDER BY a.DT_UPDATE DESC,a.loaddate DESC
) a
WHERE p.is_nd=1 AND p.missing_base=0
OPTION(MAXDOP 1, RECOMPILE);

-- 3. Список клиентов с тарифом НД и их история рублёвых договоров.
SELECT DISTINCT CLI_ID,dt_open,month_start
INTO #nd26_target
FROM #nd26_marks
WHERE CLI_ID IS NOT NULL;
CREATE UNIQUE CLUSTERED INDEX ix_target ON #nd26_target(CLI_ID,dt_open);

SELECT h.CLI_ID, h.CON_ID, MIN(CAST(h.DT_OPEN AS date)) AS dt_open
INTO #nd26_hist
FROM LIQUIDITY.liq.DepositContract_all h
JOIN (SELECT DISTINCT CLI_ID FROM #nd26_target) i ON i.CLI_ID=h.CLI_ID
WHERE h.DT_OPEN < DATEADD(day,1,@End) AND h.CON_ID IS NOT NULL
  AND h.cli_short_name=N'ФЛ' AND h.cur='RUR'
  AND (h.PROD_NAME IS NULL OR h.PROD_NAME NOT IN (
       N'Агентские эскроу ФЛ по ставке КС+спред',N'Спец. банк.счёт',N'Залоговый',
       N'Агентские эскроу ФЛ по ставке КС/2',N'Эскроу',
       N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'))
GROUP BY h.CLI_ID,h.CON_ID
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_hist ON #nd26_hist(CLI_ID,CON_ID);

-- Если в день открытия было несколько фиксированных вкладов выше базы, у них один прирост.
;WITH deals AS (
    SELECT DISTINCT p.CLI_ID,p.CON_ID,p.dt_open,t.month_start
    FROM #nd26_price p
    JOIN #nd26_target t ON t.CLI_ID=p.CLI_ID AND t.dt_open=p.dt_open
    WHERE p.missing_base=0
),
first_dates AS (
    SELECT CLI_ID,MIN(dt_open) AS first_dt FROM #nd26_hist GROUP BY CLI_ID
)
SELECT p.*, f.first_dt, h.dt_open AS hist_open, a.open_rub
INTO #nd26_open
FROM deals p
LEFT JOIN first_dates f ON f.CLI_ID=p.CLI_ID
LEFT JOIN #nd26_hist h ON h.CLI_ID=p.CLI_ID AND h.CON_ID=p.CON_ID
OUTER APPLY (
    SELECT SUM(CAST(s.OUT_RUB AS decimal(24,6))) AS open_rub
    FROM LIQUIDITY.liq.DepositContract_Saldo s
    WHERE s.CON_ID=p.CON_ID AND f.first_dt<p.month_start
      AND s.DT_FROM<DATEADD(day,1,p.dt_open)
      AND (s.DT_TO IS NULL OR s.DT_TO>=p.dt_open)
      AND s.OUT_RUB IS NOT NULL
) a
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_open ON #nd26_open(CLI_ID,dt_open,CON_ID);

-- Для действующего клиента один общий прирост на дату.
-- Если есть договор с непроверенной суммой, не распределяем весь этот день.
SELECT CLI_ID,dt_open,
       CAST(SUM(open_rub) AS decimal(24,6)) AS day_open,
       MAX(CASE WHEN open_rub IS NULL OR open_rub<=0 OR hist_open IS NULL
                     OR hist_open<>dt_open THEN 1 ELSE 0 END) AS bad_day
INTO #nd26_days
FROM #nd26_open
WHERE first_dt<month_start
GROUP BY CLI_ID,dt_open;
CREATE UNIQUE CLUSTERED INDEX ix_days ON #nd26_days(CLI_ID,dt_open);

-- Для каждого клиента рассчитываем отдельное окно на каждый месяц открытий.
-- Начало окна всегда 1-го числа предыдущего месяца, даже при открытии в середине месяца.
-- Для скорости считаем только даты изменения остатка, границы месяцев и даты открытий.
;WITH months AS (
    SELECT CLI_ID, DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1) AS month_start,
           MAX(dt_open) AS last_dt
    FROM #nd26_days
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
    JOIN #nd26_hist h ON h.CLI_ID=w.CLI_ID AND h.dt_open<=w.last_dt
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
    UNION ALL SELECT CLI_ID,DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1),dt_open,0 FROM #nd26_days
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
    FROM #nd26_days d
    JOIN peaks p ON p.CLI_ID=d.CLI_ID AND p.dt=d.dt_open
                AND p.month_start=DATEFROMPARTS(YEAR(d.dt_open),MONTH(d.dt_open),1)
)
SELECT c.*,
       CAST(CASE WHEN bad_day=1 OR day_open<=0 THEN NULL
                 WHEN bal<=prev_peak THEN 0
                 WHEN bal-prev_peak>=day_open-0.01 THEN 1
                 ELSE (bal-prev_peak)/NULLIF(day_open,0) END AS decimal(18,12)) AS growth_share
INTO #nd26_budget
FROM comp c
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_budget ON #nd26_budget(CLI_ID,dt_open);

-- 4. Для каждого месяца свой критерий нового клиента, включая январь.
-- Для действующих клиентов берём только долю прироста, в том числе у смешанных вкладов.
;WITH measured AS (
    SELECT p.dt_rep,p.tagged,p.rub,
           CASE WHEN o.hist_open IS NULL OR o.hist_open<>p.dt_open THEN NULL
                WHEN o.first_dt>=p.month_start THEN p.rub
                WHEN b.growth_share IS NOT NULL THEN CAST(p.rub*b.growth_share AS decimal(24,2))
           END AS new_rub
    FROM #nd26_marks p
    LEFT JOIN #nd26_open o ON o.CLI_ID=p.CLI_ID AND o.CON_ID=p.CON_ID AND o.dt_open=p.dt_open
    LEFT JOIN #nd26_budget b ON b.CLI_ID=p.CLI_ID AND b.dt_open=p.dt_open
),
totals AS (
    SELECT dt_rep,tagged,
           SUM(rub) AS total_rub,
           SUM(ISNULL(new_rub,0)) AS fresh_rub,
           SUM(ISNULL(rub-new_rub,0)) AS old_rub,
           SUM(CASE WHEN new_rub IS NULL THEN rub ELSE 0 END) AS unknown_rub
    FROM measured
    GROUP BY dt_rep,tagged
)
-- Один результат. Строка 1 равна сумме 2–4 до округления. Везде млрд руб.
SELECT m.dt_rep AS [Дата баланса],v.item AS [Показатель],
       CASE WHEN m.ready=1 THEN CAST(SUM(v.amt)/1000000000.0 AS decimal(18,6)) END AS [Всего],
       CASE WHEN m.ready=1 THEN CAST(SUM(CASE WHEN t.tagged=1 THEN v.amt ELSE 0 END)
           /1000000000.0 AS decimal(18,6)) END AS [С надбавкой НОВ НДП НДМ],
       CASE WHEN m.ready=1 THEN CAST(SUM(CASE WHEN t.tagged=0 THEN v.amt ELSE 0 END)
           /1000000000.0 AS decimal(18,6)) END AS [Без метки]
FROM #nd26_months m
LEFT JOIN totals t ON t.dt_rep=m.dt_rep
CROSS APPLY (VALUES
    (1,N'По тарифу новых денег',ISNULL(t.total_rub,0)),
    (2,N'   из них новые клиенты и прирост действующих',ISNULL(t.fresh_rub,0)),
    (3,N'   из них старые средства',ISNULL(t.old_rub,0)),
    (4,N'   из них недостаточно данных',ISNULL(t.unknown_rub,0))
) v(pos,item,amt)
GROUP BY m.dt_rep,m.ready,v.pos,v.item
ORDER BY m.dt_rep,v.pos
OPTION(MAXDOP 1, RECOMPILE);

DROP TABLE #nd26_months,#nd26_price,#nd26_target,#nd26_hist,
           #nd26_open,#nd26_days,#nd26_budget,#nd26_marks;
