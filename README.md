USE [ALM_TEST];
SET NOCOUNT ON;

-- PRIVATE. Открытия октября с положительным остатком на 31.10.2026.
-- Только чтение источников. Все временные таблицы локальны для текущей сессии.
-- 1 и 2 не читают историю остатков. 3 рассчитывает прирост. 4 по желанию.
-- В 1 сравните [Всего] и [С_любой_меткой] по строке 02.
-- В 3 столбец [Прирост_действующих] строки 02 включает только новую часть смешанных вкладов.
-- Скрипт рассчитан на один календарный месяц. Для октября в словаре только срок 80–115 дней.
-- Справочник используется по датам, как в Weekly. Проверка 15% выделена на любом сроке.
-- В Weekly допуск 5 б.п. Здесь для группы 02 нужно совпадение до технической погрешности.
DECLARE @QuickOnly bit = 0;     -- 1 = закончить после двух первых выборок
DECLARE @Detail bit = 0;        -- 1 = также вывести строки баланса с CLI_ID, CON_ID
DECLARE @DateFrom date = '20261001', @DateTo date = '20261031';
DECLARE @Prev date = DATEADD(month,-1,@DateFrom);
DECLARE @ExcludeMP bit = 1, @Promo15From date = '20261001';
DECLARE @eps decimal(12,9) = 0.0000005;  -- техническая точность, 0,005 б.п.

DROP TABLE IF EXISTS #p26_result, #p26_budget, #p26_days, #p26_open,
                     #p26_hist, #p26_ids, #p26_price, #p26_bal;

-- Тот же отбор PRIVATE, что в Weekly_PQ. Для поиска базы нужны 122/367/730.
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
            WHEN v.dt_open >= @Promo15From
             AND v.termdays BETWEEN 45 AND 70
             AND ISNULL(v.conv,'AT_THE_END') = 'AT_THE_END'
             AND ABS(v.rate_con - 0.1500) <= 0.0005
            THEN 1 ELSE 0
        END AS special_15,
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
    WHERE v.DT_REP = @DateTo
      AND v.dt_open >= @DateFrom
      AND v.dt_open < DATEADD(day,1,@DateTo)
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
      AND (
          @ExcludeMP = 0
          OR NOT EXISTS (
              SELECT 1
              FROM @MP mp
              WHERE mp.prod_name_res =
                  v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS
          )
      )
)

SELECT s.*, CAST(s.OUT_RUB AS decimal(20,2)) AS rub
INTO #p26_bal
FROM src s
OPTION (MAXDOP 1, RECOMPILE);

IF NOT EXISTS (SELECT 1 FROM #p26_bal)
    THROW 50101, N'На 31.10.2026 нет строк PRIVATE по заданному отбору. Проверьте срез.', 1;

-- Ищем сопоставимый тариф даже при несовпадении ставки.
-- Только так можно увидеть выдачу выше промо на том же сроке.
-- Надбавки берём по последней записи, как в MASS. Они не определяют группу.
;WITH rates AS (
    SELECT s.*, d.id AS dict_id, d.term_bucket, d.promo_rate,
           CASE WHEN b.raw_rate > 1 THEN b.raw_rate / 100.0 ELSE b.raw_rate END AS base_rate,
           a.DT_UPDATE AS attr_updated,
           CASE WHEN a.CON_ID IS NULL THEN 0 ELSE 1 END AS has_attr,
           CASE WHEN TRY_CONVERT(int,a.[Нов]) = 1 THEN 1 ELSE 0 END AS nov,
           CASE WHEN TRY_CONVERT(int,a.[НДП]) = 1 THEN 1 ELSE 0 END AS ndp,
           CASE WHEN TRY_CONVERT(int,a.[НДМ]) = 1 THEN 1 ELSE 0 END AS ndm
    FROM #p26_bal s
    OUTER APPLY (
        SELECT TOP (1) d.id, d.term_bucket, d.promo_rate
        FROM ALM_TEST.WORK.promo_new_money_rate_dict d
        WHERE s.is_float = 0
          AND s.dt_open BETWEEN d.date_from AND d.date_to
          AND s.termdays BETWEEN d.term_min AND d.term_max
          AND s.OUT_RUB BETWEEN d.amount_from AND d.amount_to
          AND d.conv_type = CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
                                 THEN 'AT_THE_END' ELSE 'NOT_AT_THE_END' END
          AND d.promo_rate IS NOT NULL
        ORDER BY ABS(s.rate_con - d.promo_rate), d.id DESC
    ) d
    OUTER APPLY (
        SELECT TOP (1) TRY_CONVERT(decimal(18,8),b.[rate]) AS raw_rate
        FROM ALM_TEST.alm_history.base_rates b
        WHERE s.is_float = 0 AND b.[customer segment] = 'private'
          AND TRY_CONVERT(int,b.[term]) = s.base_term
          AND b.[convention] = CASE WHEN ISNULL(s.conv,'AT_THE_END') = 'AT_THE_END'
                                    THEN 'at the end' ELSE 'every month' END
          AND b.start_date <= s.dt_open AND (b.end_date IS NULL OR b.end_date >= s.dt_open)
        ORDER BY b.start_date DESC
    ) b
    OUTER APPLY (
        SELECT TOP (1) a.CON_ID, a.[Нов], a.[НДП], a.[НДМ], a.DT_UPDATE
        FROM ALM.ehd.attr_DepoFLConditions a
        WHERE a.CON_ID = s.CON_ID
        ORDER BY a.DT_UPDATE DESC, a.loaddate DESC
    ) a
),
flags AS (
    SELECT r.*,
        CASE WHEN nov+ndp+ndm > 0 THEN 1 ELSE 0 END AS tagged,
        CASE WHEN ABS(rate_con-0.1500) <= @eps THEN 1 ELSE 0 END AS is_15,
        CASE WHEN is_advance=0 AND is_float=0 AND rate_con > base_rate + @eps
             THEN 1 ELSE 0 END AS above_base,
        -- Правило промо из Weekly для сравнения. Это ещё не проверка денег.
        CASE WHEN is_advance=0 AND is_float=0 AND
                  (special_15=1 OR (term_bucket IS NOT NULL AND ABS(rate_con-promo_rate)<=0.0005))
             THEN 1 ELSE 0 END AS weekly_promo
    FROM rates r
)
SELECT f.*,
    CASE WHEN is_advance=1 THEN N'07. Авансовые'
         WHEN is_float=1 THEN N'08. Плавающие'
         WHEN rate_con IS NULL OR base_rate IS NULL THEN N'09. Нет ставки или базы'
         WHEN above_base=0 THEN N'01. База или ниже'
         WHEN is_15=1 THEN N'03. Ставка 15% выше базы'
         WHEN promo_rate IS NULL THEN N'05. Выше базы, нет тарифа НД на таких условиях'
         WHEN ABS(rate_con-promo_rate)<=@eps THEN N'02. Ставка НД по справочнику выше базы'
         WHEN rate_con>promo_rate+@eps THEN N'04. Выше сопоставимой ставки НД'
         ELSE N'06. Между базой и ставкой НД' END AS price_group,
    CASE WHEN above_base=1 AND is_15=0 AND ABS(rate_con-promo_rate)<=@eps
         THEN 1 ELSE 0 END AS strict_nd
INTO #p26_price
FROM flags f
OPTION (MAXDOP 1, RECOMPILE);

DROP TABLE #p26_bal;

-- 1. Какой объём покажет отбор по надбавкам на том же портфеле?
-- Все объёмы в млрд руб. Последние пять столбцов разбивают весь объём без пересечения.
SELECT COALESCE(price_group,N'Итого PRIVATE') AS [Группа],
       COUNT(DISTINCT CON_ID) AS [Договоры],
       CAST(SUM(rub)/1000000000.0 AS decimal(18,6)) AS [Всего],
       CAST(SUM(CASE WHEN weekly_promo=1 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Промо_Weekly],
       CAST(SUM(CASE WHEN tagged=1 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [С_любой_меткой],
       CAST(SUM(CASE WHEN nov=1 AND ndp+ndm=0 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Только_НОВ],
       CAST(SUM(CASE WHEN nov=0 AND ndp+ndm>0 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [НДП_НДМ_без_НОВ],
       CAST(SUM(CASE WHEN nov=1 AND ndp+ndm>0 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Обе_группы_меток],
       CAST(SUM(CASE WHEN tagged=0 AND has_attr=1 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Запись_без_меток],
       CAST(SUM(CASE WHEN has_attr=0 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Нет_записи]
FROM #p26_price
GROUP BY ROLLUP(price_group)
ORDER BY GROUPING(price_group),price_group;

-- 2. Ставки выше базы, все 15%, промо Weekly и договоры с метками.
-- NULL в тарифе НД означает отсутствие тарифа на таких условиях. Ставки даны долями. Для плавающих тариф не ищем.
SELECT price_group AS [Группа], base_term AS [Срок_базы_дн],
       MIN(termdays) AS [От_дней], MAX(termdays) AS [До_дней],
       CASE WHEN ISNULL(conv,'AT_THE_END')='AT_THE_END' THEN N'В конце' ELSE N'Иная выплата' END AS [Выплата],
       rate_con AS [Ставка], base_rate AS [База], promo_rate AS [Тариф_НД],
       CAST((rate_con-base_rate)*10000 AS decimal(12,2)) AS [К_базе_бп],
       CAST((rate_con-promo_rate)*10000 AS decimal(12,2)) AS [К_НД_бп],
       COUNT(DISTINCT CON_ID) AS [Договоры],
       CAST(SUM(rub)/1000000000.0 AS decimal(18,6)) AS [Объем_млрд],
       CAST(SUM(CASE WHEN tagged=1 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [С_меткой_млрд]
FROM #p26_price
WHERE above_base=1 OR is_15=1 OR weekly_promo=1 OR tagged=1
GROUP BY price_group,base_term,
         CASE WHEN ISNULL(conv,'AT_THE_END')='AT_THE_END' THEN N'В конце' ELSE N'Иная выплата' END,
         rate_con,base_rate,promo_rate
ORDER BY price_group,[Объем_млрд] DESC;

IF @QuickOnly=1 RETURN;

-- История нужна только для обычных фиксированных вкладов выше базы.
-- Один месяц. Пик сравнения охватывает сентябрь и октябрь до дня открытия.
-- На всех продуктах клиента действуют исключения из PRIVATE_Weekly_PQ.
SELECT DISTINCT CLI_ID
INTO #p26_ids
FROM #p26_price
WHERE above_base=1 AND CLI_ID IS NOT NULL;
CREATE UNIQUE CLUSTERED INDEX ix_ids ON #p26_ids(CLI_ID);

SELECT h.CLI_ID, h.CON_ID, MIN(CAST(h.DT_OPEN AS date)) AS dt_open
INTO #p26_hist
FROM LIQUIDITY.liq.DepositContract_all h
JOIN #p26_ids i ON i.CLI_ID=h.CLI_ID
WHERE h.DT_OPEN < DATEADD(day,1,@DateTo) AND h.CON_ID IS NOT NULL
  AND h.cli_short_name=N'ФЛ' AND h.cur='RUR'
  AND (h.PROD_NAME IS NULL OR h.PROD_NAME NOT IN (
       N'Агентские эскроу ФЛ по ставке КС+спред',N'Спец. банк.счёт',N'Залоговый',
       N'Агентские эскроу ФЛ по ставке КС/2',N'Эскроу',
       N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'))
GROUP BY h.CLI_ID,h.CON_ID
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_hist ON #p26_hist(CLI_ID,CON_ID);

-- Сумма открытия одного договора участвует в расчёте доли ровно один раз.
;WITH deals AS (
    SELECT CLI_ID,CON_ID,dt_open,MAX(strict_nd) AS strict_nd
    FROM #p26_price
    WHERE above_base=1 AND CLI_ID IS NOT NULL
    GROUP BY CLI_ID,CON_ID,dt_open
),
first_dates AS (
    SELECT CLI_ID,MIN(dt_open) AS first_dt FROM #p26_hist GROUP BY CLI_ID
)
SELECT p.*, f.first_dt, h.dt_open AS hist_open, a.open_rub
INTO #p26_open
FROM deals p
LEFT JOIN first_dates f ON f.CLI_ID=p.CLI_ID
LEFT JOIN #p26_hist h ON h.CLI_ID=p.CLI_ID AND h.CON_ID=p.CON_ID
OUTER APPLY (
    SELECT SUM(CAST(s.OUT_RUB AS decimal(24,6))) AS open_rub
    FROM LIQUIDITY.liq.DepositContract_Saldo s
    WHERE s.CON_ID=p.CON_ID AND f.first_dt<@DateFrom
      AND s.DT_FROM<DATEADD(day,1,p.dt_open)
      AND (s.DT_TO IS NULL OR s.DT_TO>=p.dt_open)
      AND s.OUT_RUB IS NOT NULL
) a
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_open ON #p26_open(CLI_ID,dt_open,CON_ID);

-- Для действующего клиента один общий прирост на дату.
-- Если есть договор с непроверенной суммой, не распределяем весь этот день.
SELECT CLI_ID,dt_open,
       CAST(SUM(open_rub) AS decimal(24,6)) AS day_open,
       MAX(CASE WHEN open_rub IS NULL OR open_rub<=0 OR hist_open IS NULL
                     OR hist_open<>dt_open THEN 1 ELSE 0 END) AS bad_day,
       MAX(strict_nd)-MIN(strict_nd) AS mixed_day
INTO #p26_days
FROM #p26_open
WHERE first_dt<@DateFrom
GROUP BY CLI_ID,dt_open;
CREATE UNIQUE CLUSTERED INDEX ix_days ON #p26_days(CLI_ID,dt_open);

-- Считаем только даты изменения остатка и даты открытий.
;WITH limits AS (
    SELECT CLI_ID,MAX(dt_open) AS last_dt FROM #p26_days GROUP BY CLI_ID
),
clipped AS (
    SELECT w.CLI_ID,w.last_dt,CAST(s.OUT_RUB AS decimal(24,6)) AS amt,
           (SELECT MAX(v.dt) FROM (VALUES (@Prev),(h.dt_open),(CAST(s.DT_FROM AS date))) v(dt)) AS d1,
           CASE WHEN s.DT_TO<w.last_dt THEN CAST(s.DT_TO AS date) ELSE w.last_dt END AS d2
    FROM limits w
    JOIN #p26_hist h ON h.CLI_ID=w.CLI_ID AND h.dt_open<=w.last_dt
    JOIN LIQUIDITY.liq.DepositContract_Saldo s
      ON s.CON_ID=h.CON_ID AND s.DT_FROM<DATEADD(day,1,w.last_dt)
     AND (s.DT_TO IS NULL OR s.DT_TO>=@Prev)
    WHERE s.OUT_RUB IS NOT NULL
),
events AS (
    SELECT c.CLI_ID,e.dt,e.delta
    FROM clipped c
    CROSS APPLY (VALUES (c.d1,c.amt),(DATEADD(day,1,c.d2),-c.amt)) e(dt,delta)
    WHERE c.d1<=c.d2 AND e.dt<=c.last_dt
    UNION ALL SELECT CLI_ID,@Prev,0 FROM limits
    UNION ALL SELECT CLI_ID,@DateFrom,0 FROM limits
    UNION ALL SELECT CLI_ID,dt_open,0 FROM #p26_days
),
daily AS (
    SELECT CLI_ID,dt,SUM(delta) AS change_rub FROM events GROUP BY CLI_ID,dt
),
balances AS (
    SELECT CLI_ID,dt,CAST(SUM(change_rub) OVER (
        PARTITION BY CLI_ID ORDER BY dt ROWS UNBOUNDED PRECEDING) AS decimal(24,6)) AS bal
    FROM daily
),
peaks AS (
    SELECT CLI_ID,dt,bal,
       MAX(CASE WHEN dt<@DateFrom THEN bal END) OVER (PARTITION BY CLI_ID) AS sep_peak,
       MAX(CASE WHEN dt>=@DateFrom THEN bal END) OVER (
           PARTITION BY CLI_ID ORDER BY dt ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS oct_peak
    FROM balances
),
comp AS (
    SELECT d.*,p.bal,
           CASE WHEN ISNULL(p.sep_peak,0)>=ISNULL(p.oct_peak,0)
                THEN ISNULL(p.sep_peak,0) ELSE ISNULL(p.oct_peak,0) END AS prev_peak
    FROM #p26_days d
    JOIN peaks p ON p.CLI_ID=d.CLI_ID AND p.dt=d.dt_open
)
SELECT c.*,
       CAST(CASE WHEN bad_day=1 OR day_open<=0 THEN NULL
                 WHEN bal<=prev_peak THEN 0
                 WHEN bal-prev_peak>=day_open-0.01 THEN 1
                 ELSE (bal-prev_peak)/NULLIF(day_open,0) END AS decimal(18,12)) AS growth_share
INTO #p26_budget
FROM comp c
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_budget ON #p26_budget(CLI_ID,dt_open);

-- Остаток на 31.10 умножаем на долю прироста на дату открытия.
-- 15% и другие сверхбазовые участвуют только в распределении общего прироста.
-- Новый клиент по истории рублёвых договоров ФЛ с 01.10, не обязательно NTB банка.
;WITH measured AS (
    SELECT p.*,o.first_dt,o.open_rub,b.day_open,b.bal,b.prev_peak,b.mixed_day,b.growth_share,
           CASE WHEN p.above_base=0 THEN N'Вне расчёта прироста'
                WHEN o.hist_open IS NULL OR o.hist_open<>p.dt_open THEN N'Нет данных'
                WHEN o.first_dt>=@DateFrom THEN N'Новый клиент'
                WHEN b.growth_share IS NULL THEN N'Нет данных'
                WHEN b.growth_share=1 THEN N'Полный прирост'
                WHEN b.growth_share>0 THEN N'Частичный прирост'
                ELSE N'Без прироста' END AS funding
    FROM #p26_price p
    LEFT JOIN #p26_open o ON p.above_base=1 AND o.CLI_ID=p.CLI_ID AND o.CON_ID=p.CON_ID AND o.dt_open=p.dt_open
    LEFT JOIN #p26_budget b ON p.above_base=1 AND b.CLI_ID=p.CLI_ID AND b.dt_open=p.dt_open
)
SELECT m.*,
       CASE WHEN funding IN (N'Полный прирост',N'Частичный прирост',N'Без прироста')
            THEN CAST(rub*growth_share AS decimal(24,2)) END AS growth_rub
INTO #p26_result
FROM measured m;

-- 3. Разложение каждого дорогого тарифа в млрд руб.
-- Всего = новые клиенты + покрыто приростом + старые средства + нет данных.
-- Столбцы после [Нет_данных] показывают части указанных сумм. Их не надо прибавлять к итогу.
-- Строка 02 относится к тарифу НД. По остальным строкам прирост дан только для диагностики.
SELECT price_group AS [Группа],
       CAST(SUM(rub)/1000000000.0 AS decimal(18,6)) AS [Всего],
       CAST(SUM(CASE WHEN funding=N'Новый клиент' THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Новые_клиенты],
       CAST(SUM(ISNULL(growth_rub,0))/1000000000.0 AS decimal(18,6)) AS [Прирост_действующих],
       CAST(SUM(ISNULL(rub-growth_rub,0))/1000000000.0 AS decimal(18,6)) AS [Старые_средства],
       CAST(SUM(CASE WHEN funding=N'Нет данных' THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Нет_данных],
       CAST(SUM(CASE WHEN funding=N'Полный прирост' THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Полностью_на_прирост],
       CAST(SUM(CASE WHEN funding=N'Частичный прирост' THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Частичные_весь_вклад],
       CAST(SUM(CASE WHEN funding=N'Частичный прирост' THEN growth_rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Частичные_только_прирост],
       CAST(SUM(CASE WHEN funding=N'Без прироста' THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Без_прироста],
       CAST(SUM(CASE WHEN tagged=0 THEN ISNULL(growth_rub,0) ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Прирост_действующих_без_метки],
       CAST(SUM(CASE WHEN tagged=1 THEN ISNULL(rub-growth_rub,0) ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Старые_средства_с_меткой],
       CAST(SUM(CASE WHEN mixed_day=1 THEN rub ELSE 0 END)/1000000000.0 AS decimal(18,6)) AS [Смешанные_дни]
FROM #p26_result
WHERE above_base=1
GROUP BY price_group
ORDER BY price_group;

-- 4. Для проверки конкретных сумм. Денежные поля в рублях.
-- bal, prev_peak и day_open общие для клиента и дня, их не суммировать по договорам.
IF @Detail=1
SELECT CLI_ID,CON_ID,dt_open,PROD_NAME_res,termdays,conv,rub,rate_con,base_rate,promo_rate,
       price_group,strict_nd,weekly_promo,has_attr,nov,ndp,ndm,attr_updated,
       first_dt,funding,open_rub,day_open,bal,prev_peak,
       CASE WHEN above_base=1 THEN growth_share END AS growth_share,growth_rub,
       rub-growth_rub AS old_rub,CASE WHEN above_base=1 THEN mixed_day END AS mixed_day
FROM #p26_result
ORDER BY CLI_ID,dt_open,CON_ID;
