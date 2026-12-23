USE [ALM_TEST];
SET NOCOUNT ON;

-- Менять только эти две даты. Обе границы входят в период.
DECLARE @DateFrom date = '20261201';
DECLARE @DateTo   date = '20261221';

/*
   Запускать целиком. Результаты 1–3 — MASS без PREMIUM, PREMIUM, PRIVATE.
   Результат 4 — НС по каждому сегменту для участников отчёта и остальных.
   Все отчётные объёмы в млрд руб. Ставки и доли в долях единицы.
   Первые два поля Weekly_PQ содержат даты периода без привязки к среде.
   Срез до периода = предыдущий день. PREMIUM_PACKAGE фиксирован на @DateTo.
   На сервере используются только чтение и локальные временные таблицы.
*/
IF @DateFrom IS NULL OR @DateTo IS NULL OR @DateFrom > @DateTo
    THROW 50101, N'Проверьте границы периода.', 1;

DECLARE @BaseDate date = DATEADD(day,-1,@DateFrom),
        @AfterTo date = DATEADD(day,1,@DateTo),
        @Promo15From date = '20261001',
        @MergePnsMpl bit = 1, @ExcludeMP bit = 1,
        @ClientBatchSize int = 3000;

DROP TABLE IF EXISTS #pd_td, #pd_offers, #pd_promo, #pd_hist, #pd_prior,
    #pd_amt, #pd_days, #pd_alloc, #pd_missing, #pd_early, #pd_prem,
    #pd_deals, #pd_result, #pd_clients, #pd_ns, #pd_ns_summary;

DECLARE @Groups TABLE (Business varchar(7) PRIMARY KEY);
INSERT @Groups VALUES ('MASS'), ('PREMIUM'), ('PRIVATE');

-- 1. Вклады на начало периода и открытия, сохранившиеся на конечном срезе.
DECLARE @MP TABLE (prod_name_res nvarchar(300) COLLATE Cyrillic_General_CI_AS PRIMARY KEY);
INSERT @MP
SELECT DISTINCT p.prod COLLATE Cyrillic_General_CI_AS
FROM (VALUES
    (N'ДОМа надёжно'), (N'Всё в ДОМ'), (N'Надёжный'), (N'Надёжный VIP'),
    (N'Надёжный премиум'), (N'Надёжныйпромо'), (N'Надёжный промо'), (N'Надёжный старт'),
    (N'Надёжный T2'), (N'Надёжный Т2'), (N'Надёжный Мегафон'), (N'Надёжныйпрайм'),
    (N'Надёжный прайм'), (N'Надёжный процент'), (N'Надёжныйпроцент'), (N'Могучий')
) p(prod);

;WITH src AS (
    SELECT v.DT_REP, v.CLI_ID, v.CON_ID, CAST(v.dt_open AS date) AS dt_open,
           CAST(v.DT_CLOSE_PLAN AS date) AS dt_close_plan,
           CASE WHEN v.DT_CLOSE>=@DateFrom AND v.DT_CLOSE<@AfterTo THEN 1 ELSE 0 END AS is_planned,
           v.OUT_RUB, v.rate_con, v.termdays, v.PROD_NAME_res, v.conv, v.is_floatrate,
           CASE WHEN v.TSegmentName=N'ДЧБО' OR v.PROD_NAME_res IN (
                  N'Классический', N'Привилегия', N'Достояние', N'Достояние без опций',
                  N'Достояние с пополнением и снятием', N'Достояние (перем.ст.) без опций',
                  N'Достояние (перем.ст.) с пополнением и снятием'
                ) THEN 1 ELSE 0 END AS is_private,
           CASE WHEN mp.prod_name_res IS NOT NULL THEN 1 ELSE 0 END AS is_mp,
           CASE WHEN v.PROD_ID IN (347,3459)
                  OR v.PROD_NAME_res IN (N'Российский Капитал VIP',N'Процент на старте')
                THEN 1 ELSE 0 END AS is_advance,
           CASE WHEN ISNULL(v.is_floatrate,0)=1
                  OR EXISTS (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f
                             WHERE f.CON_ID=v.CON_ID) THEN 1 ELSE 0 END AS float_flag,
           CASE WHEN v.dt_open>=@Promo15From AND v.termdays BETWEEN 45 AND 70
                     AND ISNULL(v.conv,'AT_THE_END')='AT_THE_END'
                     AND ABS(v.rate_con-0.1500)<=0.0005 THEN 1 ELSE 0 END AS special_15,
           CAST(CASE
              WHEN v.termdays BETWEEN 26 AND 44 THEN 31
              WHEN v.termdays BETWEEN 45 AND 70 THEN 61
              WHEN v.termdays BETWEEN 85 AND 119 THEN 91
              WHEN v.termdays BETWEEN 120 AND 140 THEN 124
              WHEN v.termdays BETWEEN 141 AND 170 THEN 151
              WHEN v.termdays BETWEEN 175 AND 200 THEN 181
              WHEN v.termdays BETWEEN 201 AND 230 THEN 212
              WHEN v.termdays BETWEEN 231 AND 250 THEN 243
              WHEN v.termdays BETWEEN 251 AND 290 THEN 274
              WHEN v.termdays BETWEEN 340 AND 405 THEN 365
              WHEN v.termdays BETWEEN 540 AND 621 THEN 550
              WHEN v.termdays BETWEEN 720 AND 763 THEN 750
              WHEN v.termdays BETWEEN 1090 AND 1140 THEN 1100
              WHEN v.termdays BETWEEN 1450 AND 1475 THEN 1460
              WHEN v.termdays BETWEEN 1795 AND 1830 THEN 1825
              ELSE v.termdays END AS decimal(18,0)) AS Bucket
    FROM ALM.ALM.vw_balance_rest_all v
    LEFT JOIN @MP mp ON mp.prod_name_res=v.PROD_NAME_res COLLATE Cyrillic_General_CI_AS
    WHERE v.DT_REP IN (@BaseDate,@DateTo)
      AND (v.DT_REP=@BaseDate OR (v.dt_open>=@DateFrom AND v.dt_open<@AfterTo))
      AND v.section_name=N'Срочные' AND v.block_name=N'Привлечение ФЛ'
      AND v.ap=N'Пассив' AND v.od_flag=1 AND v.cur='810' AND v.OUT_RUB>0
      AND v.termdays BETWEEN 28 AND 1830
)
SELECT s.*,
       CASE WHEN s.float_flag=1 OR (s.is_private=1 AND s.PROD_NAME_res LIKE N'Достояние (перем.ст.)%')
            THEN 1 ELSE 0 END AS is_float,
       CASE s.Bucket WHEN 124 THEN 122 WHEN 365 THEN 367 WHEN 750 THEN 730
                     ELSE s.Bucket END AS base_term
INTO #pd_td
FROM src s
WHERE (s.is_private=0 AND ISNULL(s.is_floatrate,0)=0 AND s.float_flag=0 AND s.rate_con IS NOT NULL)
   OR (s.is_private=1 AND (@ExcludeMP=0 OR s.is_mp=0))
OPTION (MAXDOP 1, RECOMPILE);

-- Пустой срез не должен выглядеть как массовое закрытие.
IF NOT EXISTS (SELECT 1 FROM #pd_td WHERE DT_REP=@BaseDate)
    THROW 50102, N'В начальном срезе нет подходящих срочных вкладов. Проверьте дату баланса.', 1;
IF NOT EXISTS (SELECT 1 FROM #pd_td WHERE DT_REP=@DateTo)
   AND NOT EXISTS (SELECT 1 FROM ALM.ALM.vw_balance_rest_all
                   WHERE DT_REP=@DateTo AND section_name=N'Срочные' AND block_name=N'Привлечение ФЛ'
                     AND ap=N'Пассив' AND od_flag=1 AND cur='810' AND OUT_RUB>0)
    THROW 50103, N'Не найден конечный баланс срочных вкладов.', 1;

-- 2. Справочники и надбавки. В PRIVATE базовая ставка влияет на непромо-вклады.
-- Для MASS сравниваем округлённые поля, как в табличной переменной исходной функции.
SELECT t.is_private, t.CLI_ID, t.CON_ID, t.dt_open, t.Bucket, t.PROD_NAME_res,
       CAST(t.OUT_RUB AS decimal(20,2)) AS rub, CAST(t.rate_con AS decimal(18,10)) AS rate_con,
       t.is_mp, t.is_advance, t.is_float, t.special_15,
       d.dict_match,
       CASE WHEN t.special_15=1 OR d.term_bucket IS NOT NULL THEN 1 ELSE 0 END AS is_promo,
       CAST(CASE WHEN b.raw_rate>1 THEN b.raw_rate/100.0 ELSE b.raw_rate END AS numeric(24,13)) AS base_rate,
       CASE WHEN TRY_CAST(a.[Нов] AS int)=1 THEN 1 ELSE 0 END AS is_nov,
       CASE WHEN TRY_CAST(a.[НДП] AS int)=1 OR TRY_CAST(a.[НДМ] AS int)=1 THEN 1 ELSE 0 END AS is_ndp_ndm,
       CASE WHEN TRY_CAST(a.[Пнс] AS int)=1 OR TRY_CAST(a.[Мпл] AS int)=1 THEN 1 ELSE 0 END AS is_pns_mpl,
       CASE WHEN TRY_CAST(a.[От1] AS int)=1 OR TRY_CAST(a.[Пк2] AS int)=1 THEN 1 ELSE 0 END AS retention
INTO #pd_offers
FROM #pd_td t
OUTER APPLY (
    SELECT TOP (1) a.[Нов],a.[НДП],a.[НДМ],a.[Мпл],a.[Пнс],a.[От1],a.[Пк2]
    FROM ALM.ehd.attr_DepoFLConditions a
    WHERE t.is_private=0 AND t.is_mp=0 AND a.CON_ID=t.CON_ID
    ORDER BY a.DT_UPDATE DESC,a.loaddate DESC
) a
OUTER APPLY (
    SELECT TOP (1) 1 AS dict_match, d.term_bucket
    FROM ALM_TEST.WORK.promo_new_money_rate_dict d
    WHERE t.is_float=0 AND (t.is_private=1 OR t.is_mp=0)
      AND t.dt_open BETWEEN d.date_from AND d.date_to
      AND t.termdays BETWEEN d.term_min AND d.term_max
      AND d.conv_type=CASE WHEN ISNULL(t.conv,'AT_THE_END')='AT_THE_END'
                           THEN 'AT_THE_END' ELSE 'NOT_AT_THE_END' END
      AND ((t.is_private=0 AND CAST(t.OUT_RUB AS decimal(20,2)) BETWEEN d.amount_from AND d.amount_to
             AND ABS(CAST(t.rate_con AS decimal(18,10))-d.promo_rate)<=0.0005)
        OR (t.is_private=1 AND t.OUT_RUB BETWEEN d.amount_from AND d.amount_to
             AND ABS(t.rate_con-d.promo_rate)<=0.0005))
    ORDER BY d.id DESC
) d
OUTER APPLY (
    SELECT TOP (1) TRY_CONVERT(decimal(18,8),b.[rate]) AS raw_rate
    FROM ALM_TEST.alm_history.base_rates b
    WHERE t.is_private=1 AND t.is_float=0 AND b.[customer segment]='private'
      AND TRY_CONVERT(int,b.[term])=t.base_term
      AND b.[convention]=CASE WHEN ISNULL(t.conv,'AT_THE_END')='AT_THE_END'
                              THEN 'at the end' ELSE 'every month' END
      AND b.start_date<=t.dt_open AND (b.end_date IS NULL OR b.end_date>=t.dt_open)
    ORDER BY b.start_date DESC
) b
WHERE t.DT_REP=@DateTo
OPTION (MAXDOP 1, RECOMPILE);

IF EXISTS (SELECT 1 FROM #pd_offers WHERE is_private=1 AND is_float=0 AND is_advance=0
                                      AND is_promo=0 AND base_rate IS NULL)
    PRINT N'Для части непромо-вкладов PRIVATE нет базовой ставки. Как в Weekly_PQ, они отнесены к базовой категории.';

-- 3. История нужна только для специального промо MASS и промо PRIVATE.
-- Проверяем наличие любого подходящего договора до начала всего периода.
SELECT DISTINCT is_private, CLI_ID, CON_ID, dt_open
INTO #pd_promo
FROM #pd_offers
WHERE is_advance=0 AND is_float=0 AND CLI_ID IS NOT NULL AND CON_ID IS NOT NULL
  AND ((is_private=0 AND special_15=1 AND is_mp=0
        AND (PROD_NAME_res IS NULL OR PROD_NAME_res<>N'Активный процент'))
    OR (is_private=1 AND is_promo=1));
CREATE UNIQUE CLUSTERED INDEX ix_promo ON #pd_promo(CLI_ID,dt_open,is_private,CON_ID);

SELECT h.CLI_ID,h.CON_ID,MIN(CAST(h.DT_OPEN AS date)) AS dt_open
INTO #pd_hist
FROM LIQUIDITY.liq.DepositContract_all h
JOIN (SELECT DISTINCT CLI_ID FROM #pd_promo) c ON c.CLI_ID=h.CLI_ID
WHERE h.DT_OPEN<@AfterTo AND h.CON_ID IS NOT NULL AND h.cli_short_name=N'ФЛ' AND h.cur='RUR'
  AND (h.PROD_NAME IS NULL OR h.PROD_NAME NOT IN (
       N'Агентские эскроу ФЛ по ставке КС+спред',N'Спец. банк.счёт',N'Залоговый',
       N'Агентские эскроу ФЛ по ставке КС/2',N'Эскроу',
       N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'))
GROUP BY h.CLI_ID,h.CON_ID
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_hist ON #pd_hist(CLI_ID,CON_ID);

SELECT CLI_ID, CAST((ROW_NUMBER() OVER (ORDER BY CLI_ID)-1)/@ClientBatchSize+1 AS int) AS BatchNo
INTO #pd_prior
FROM #pd_hist WHERE dt_open<@DateFrom GROUP BY CLI_ID;
CREATE UNIQUE CLUSTERED INDEX ix_prior ON #pd_prior(CLI_ID);
CREATE INDEX ix_batch ON #pd_prior(BatchNo,CLI_ID);

-- 4. Пакеты по клиентам ограничивают размер расчёта остатков. Деления по неделям нет.
CREATE TABLE #pd_alloc (
    is_private int NOT NULL, CLI_ID decimal(19,0) NOT NULL, CON_ID decimal(19,0) NOT NULL,
    dt_open date NOT NULL, money_status int NOT NULL,
    PRIMARY KEY CLUSTERED (CLI_ID,dt_open,is_private,CON_ID)
);
DECLARE @BatchNo int=1, @BatchCount int=(SELECT ISNULL(MAX(BatchNo),0) FROM #pd_prior);

WHILE @BatchNo<=@BatchCount
BEGIN
    SELECT p.*, CAST(ISNULL(a.open_rub,0) AS decimal(28,6)) AS open_amount
    INTO #pd_amt
    FROM #pd_promo p
    JOIN #pd_prior x ON x.CLI_ID=p.CLI_ID AND x.BatchNo=@BatchNo
    OUTER APPLY (
        SELECT SUM(CAST(s.OUT_RUB AS decimal(28,6))) AS open_rub
        FROM LIQUIDITY.liq.DepositContract_Saldo s
        WHERE s.CON_ID=p.CON_ID AND s.DT_FROM<DATEADD(day,1,p.dt_open)
          AND (s.DT_TO IS NULL OR s.DT_TO>=p.dt_open) AND s.OUT_RUB IS NOT NULL
    ) a
    OPTION (MAXDOP 1, RECOMPILE);

    -- Суммы открытий раздельны для двух функций. История остатков общая для клиента.
    SELECT is_private,CLI_ID,dt_open,SUM(open_amount) AS day_total,
           DATEFROMPARTS(YEAR(dt_open),MONTH(dt_open),1) AS month_start
    INTO #pd_days
    FROM #pd_amt GROUP BY is_private,CLI_ID,dt_open;

    ;WITH limits AS (
        SELECT CLI_ID,month_start,DATEADD(month,-1,month_start) AS prev_start,MAX(dt_open) AS last_dt
        FROM #pd_days GROUP BY CLI_ID,month_start
    ),
    clipped AS (
        SELECT w.CLI_ID,w.month_start,w.last_dt,CAST(s.OUT_RUB AS decimal(28,6)) AS amt,
               (SELECT MAX(v.dt) FROM (VALUES (w.prev_start),(h.dt_open),(CAST(s.DT_FROM AS date))) v(dt)) AS d1,
               CASE WHEN s.DT_TO<w.last_dt THEN CAST(s.DT_TO AS date) ELSE w.last_dt END AS d2
        FROM limits w
        JOIN #pd_hist h ON h.CLI_ID=w.CLI_ID AND h.dt_open<=w.last_dt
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
        UNION ALL SELECT CLI_ID,month_start,dt_open,0 FROM #pd_days
    ),
    daily AS (
        SELECT CLI_ID,month_start,dt,SUM(delta) AS change_rub
        FROM events GROUP BY CLI_ID,month_start,dt
    ),
    balances AS (
        SELECT CLI_ID,month_start,dt,SUM(change_rub) OVER (
              PARTITION BY CLI_ID,month_start ORDER BY dt ROWS UNBOUNDED PRECEDING) AS bal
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
        SELECT d.*,ISNULL(p.bal,0) AS bal,
               CASE WHEN ISNULL(p.previous_peak,0)>=ISNULL(p.current_peak,0)
                    THEN ISNULL(p.previous_peak,0) ELSE ISNULL(p.current_peak,0) END AS prev_peak
        FROM #pd_days d
        LEFT JOIN peaks p ON p.CLI_ID=d.CLI_ID AND p.dt=d.dt_open AND p.month_start=d.month_start
    ),
    budget AS (
        SELECT c.*,
               CASE WHEN day_total<=0 OR bal<=prev_peak THEN 0
                    WHEN bal-prev_peak>=day_total THEN day_total ELSE bal-prev_peak END AS new_money
        FROM comp c
    )
    INSERT #pd_alloc (is_private,CLI_ID,CON_ID,dt_open,money_status)
    SELECT a.is_private,a.CLI_ID,a.CON_ID,a.dt_open,
           CASE WHEN a.open_amount<=0 OR d.day_total<=0 THEN 0
                WHEN d.new_money>=d.day_total-0.01 THEN 2
                WHEN d.new_money>0 THEN 1 ELSE 0 END
    FROM #pd_amt a
    JOIN budget d ON d.CLI_ID=a.CLI_ID AND d.dt_open=a.dt_open AND d.is_private=a.is_private
    OPTION (MAXDOP 1, RECOMPILE);

    DROP TABLE #pd_amt,#pd_days;
    SET @BatchNo+=1;
END;
DROP TABLE #pd_hist,#pd_promo;

-- 5. Выходы. Признак планового выхода в исходных функциях задан через DT_CLOSE.
-- Для досрочного выхода проверяем исчезновение договора по всему банку и дату из LIQUIDITY.
;WITH candidates AS (
    SELECT is_private,CLI_ID,CON_ID,MIN(dt_close_plan) AS plan_dt
    FROM #pd_td
    WHERE DT_REP=@BaseDate AND CLI_ID IS NOT NULL AND CON_ID IS NOT NULL
    GROUP BY is_private,CLI_ID,CON_ID
    HAVING MIN(dt_close_plan)>@DateFrom AND MIN(dt_close_plan)=MAX(dt_close_plan)
       AND COUNT_BIG(dt_close_plan)=COUNT_BIG(*)
)
SELECT c.* INTO #pd_missing
FROM candidates c
WHERE NOT EXISTS (
    SELECT 1 FROM ALM.ALM.vw_balance_rest_all e
    WHERE e.DT_REP=@DateTo AND e.CLI_ID=c.CLI_ID AND e.CON_ID=c.CON_ID
      AND e.section_name=N'Срочные' AND e.block_name=N'Привлечение ФЛ'
      AND e.ap=N'Пассив' AND e.od_flag=1 AND e.cur='810' AND e.OUT_RUB>0
)
OPTION (MAXDOP 1, RECOMPILE);

SELECT c.is_private,c.CLI_ID,c.CON_ID
INTO #pd_early
FROM #pd_missing c
JOIN LIQUIDITY.liq.DepositContract_all h ON h.CLI_ID=c.CLI_ID AND h.CON_ID=c.CON_ID
WHERE h.cli_short_name=N'ФЛ' AND h.cur='RUR' AND h.DT_CLOSE IS NOT NULL
GROUP BY c.is_private,c.CLI_ID,c.CON_ID,c.plan_dt
HAVING MIN(CAST(h.DT_CLOSE AS date))=MAX(CAST(h.DT_CLOSE AS date))
   AND MAX(CAST(h.DT_CLOSE AS date)) BETWEEN @DateFrom AND @DateTo
   AND MAX(CAST(h.DT_CLOSE AS date))<c.plan_dt
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_early ON #pd_early(CLI_ID,CON_ID,is_private);
DROP TABLE #pd_missing;

-- 6. Один признак PREMIUM на весь период. Дубликаты атрибутов не умножают остатки.
SELECT DISTINCT a.cli_id AS CLI_ID
INTO #pd_prem
FROM ALM.ehd.attr_cli_stat_sal a
WHERE a.cli_attr_code='PREMIUM_PACKAGE' AND @DateTo BETWEEN a.dt_from AND a.dt_to
  AND a.cli_id IS NOT NULL
OPTION (MAXDOP 1, RECOMPILE);
CREATE UNIQUE CLUSTERED INDEX ix_prem ON #pd_prem(CLI_ID);

-- Приоритеты двух Weekly_PQ. Отдельно сохраняем категории до объединения,
-- чтобы воспроизвести промежуточные округления объёмов, ставок и долей.
;WITH classified AS (
    SELECT m.is_private,m.CLI_ID,m.CON_ID,m.Bucket,m.rub,m.rate_con,
           CASE
             WHEN m.is_advance=1 THEN N'Авансовый вклад'
             WHEN m.is_private=1 THEN
               CASE
                 WHEN m.is_float=1 THEN N'Плавающая ставка'
                 WHEN m.is_promo=1 AND m.CLI_ID IS NOT NULL AND pc.CLI_ID IS NULL THEN N'Новые клиенты'
                 WHEN m.is_promo=1 AND a.money_status=2 THEN N'Новые деньги'
                 WHEN m.is_promo=1 AND a.money_status=1 THEN N'Частично новые деньги'
                 WHEN m.is_promo=1 THEN N'Промоставка на действующие деньги'
                 WHEN m.rate_con>m.base_rate+0.0000005 THEN N'Выше базовой ставки'
                 ELSE N'Базовая ставка или ниже'
               END
             WHEN m.is_mp=1 THEN N'Маркетплейсы'
             WHEN m.PROD_NAME_res=N'Активный процент' THEN N'Активный процент'
             WHEN m.special_15=1 AND m.CLI_ID IS NOT NULL AND pc.CLI_ID IS NULL THEN N'Новые клиенты'
             WHEN m.special_15=1 AND a.money_status=2 THEN N'Новые деньги'
             WHEN m.special_15=1 AND a.money_status=1 THEN N'Частично новые деньги'
             WHEN m.special_15=1 THEN N'Другие вклады со ставкой новых денег'
             WHEN m.retention=1 THEN N'Автоматический механизм удержания'
             WHEN m.is_nov=1 AND m.dict_match=1 AND m.is_pns_mpl=0 THEN N'Новые клиенты'
             WHEN m.is_ndp_ndm=1 AND m.dict_match=1 AND m.is_pns_mpl=0 THEN N'Новые деньги'
             WHEN (m.is_nov=1 OR m.is_ndp_ndm=1) AND m.dict_match IS NULL AND m.is_pns_mpl=0
               THEN N'Новые деньги без справочника'
             WHEN m.dict_match=1 AND m.is_pns_mpl=0 THEN N'Другие вклады со ставкой новых денег'
             WHEN m.is_pns_mpl=1 THEN N'Вклады ПНС и МПЛ'
             ELSE N'Остальные вклады'
           END AS raw_name
    FROM #pd_offers m
    LEFT JOIN #pd_prior pc ON pc.CLI_ID=m.CLI_ID
    LEFT JOIN #pd_alloc a ON a.CLI_ID=m.CLI_ID AND a.CON_ID=m.CON_ID
                         AND a.dt_open=m.dt_open AND a.is_private=m.is_private
),
moves AS (
    SELECT is_private,CLI_ID,CON_ID,Bucket,rub,rate_con,raw_name,0 AS closed
    FROM classified
    UNION ALL
    SELECT t.is_private,t.CLI_ID,t.CON_ID,t.Bucket,CAST(t.OUT_RUB AS decimal(20,2)),
           CAST(t.rate_con AS decimal(18,10)),N'Закрытые вклады',1
    FROM #pd_td t
    WHERE t.DT_REP=@BaseDate
      AND (t.is_planned=1 OR EXISTS (
           SELECT 1 FROM #pd_early e
           WHERE e.CLI_ID=t.CLI_ID AND e.CON_ID=t.CON_ID AND e.is_private=t.is_private))
)
SELECT CASE WHEN x.is_private=1 THEN 'PRIVATE'
            WHEN p.CLI_ID IS NOT NULL THEN 'PREMIUM' ELSE 'MASS' END AS Business,
       x.CLI_ID,x.CON_ID,x.Bucket,x.rub,x.rate_con,x.raw_name,x.closed
INTO #pd_deals
FROM moves x
LEFT JOIN #pd_prem p ON p.CLI_ID=x.CLI_ID
OPTION (MAXDOP 1, RECOMPILE);

-- Контроль открытий до деления на категории и округления до тысяч рублей.
IF EXISTS (
    SELECT is_private,COUNT_BIG(*),SUM(rub) FROM #pd_offers GROUP BY is_private
    EXCEPT
    SELECT CASE WHEN Business='PRIVATE' THEN 1 ELSE 0 END,COUNT_BIG(*),SUM(rub)
    FROM #pd_deals WHERE closed=0 GROUP BY CASE WHEN Business='PRIVATE' THEN 1 ELSE 0 END
)
    THROW 50104, N'Расхождение количества или объёма открытий после классификации.', 1;
DROP TABLE #pd_td,#pd_offers,#pd_prior,#pd_alloc,#pd_early;

-- 7. Последовательность расчёта Weekly_PQ. Сначала исходная категория и срок,
-- затем объединённая категория и срок, затем категория за весь период.
;WITH agg AS (
    SELECT Business,Bucket,
           CASE WHEN GROUPING(raw_name)=0 THEN raw_name
                WHEN Business='PRIVATE' THEN N'Итого' ELSE N'Итого Открытые' END AS raw_name,
           GROUPING(raw_name) AS is_total,
           SUM(CAST(rub AS decimal(24,2))) AS vol,
           SUM(CAST(rub AS decimal(24,2))*CAST(rate_con AS decimal(12,8))) AS weighted_rate,
           SUM(CASE WHEN rate_con IS NOT NULL THEN CAST(rub AS decimal(24,2)) ELSE 0 END) AS rate_vol
    FROM #pd_deals WHERE closed=0
    GROUP BY GROUPING SETS ((Business,Bucket,raw_name),(Business,Bucket))
),
raw_rates AS (
    SELECT Business,Bucket,
           CASE
             WHEN raw_name IN (N'Базовая ставка или ниже',N'Остальные вклады') THEN N'Базовая ставка'
             WHEN raw_name IN (N'Выше базовой ставки',N'Промоставка на действующие деньги',
                  N'Автоматический механизм удержания',N'Другие вклады со ставкой новых денег',
                  N'Новые деньги без справочника') THEN N'Удержание'
             WHEN raw_name IN (N'Частично новые деньги',N'Новые деньги') THEN N'Новые деньги'
             WHEN raw_name=N'Вклады ПНС и МПЛ' AND @MergePnsMpl=1 THEN N'Базовая ставка'
             WHEN raw_name=N'Вклады ПНС и МПЛ' THEN N'Пенсионеры и Маркетплейсы'
             ELSE raw_name
           END AS Segment,
           CAST(vol/1000000000.0 AS decimal(18,6)) AS SegmentVolume,
           CAST(vol*1.0/NULLIF(SUM(CASE WHEN is_total=0 THEN vol END)
                  OVER (PARTITION BY Business),0) AS decimal(18,4)) AS SegmentSharePct,
           CAST(weighted_rate/NULLIF(rate_vol,0) AS decimal(9,6)) AS ClientRate
    FROM agg
),
mapped AS (
    SELECT Business,Bucket,Segment,
           CAST(SUM(SegmentVolume) AS decimal(18,6)) AS SegmentVolume,
           CAST(SUM(SegmentSharePct) AS decimal(18,4)) AS SegmentSharePct,
           CAST(CASE WHEN COUNT(*)=1 THEN MAX(ClientRate)
                     ELSE SUM(SegmentVolume*ClientRate)/NULLIF(SUM(SegmentVolume),0)
                END AS decimal(9,6)) AS ClientRate
    FROM raw_rates GROUP BY Business,Bucket,Segment
)
SELECT Business, @DateFrom AS WeekStart, @DateTo AS WeekEnd, CAST(Segment AS nvarchar(100)) AS Segment,
       CAST(SUM(SegmentVolume) AS decimal(18,6)) AS SegmentVolume,
       CAST(SUM(SegmentSharePct) AS decimal(18,4)) AS SegmentSharePct,
       CAST(CAST(CASE WHEN Business='PRIVATE' THEN COALESCE(SUM(SegmentVolume*ClientRate),0)
                      ELSE SUM(SegmentVolume*ClientRate) END AS decimal(30,12))
            /NULLIF(CAST(SUM(SegmentVolume) AS decimal(28,6)),0) AS decimal(9,6)) AS ClientRate,
       CAST(CAST(SUM(SegmentVolume*Bucket) AS decimal(30,10))
            /NULLIF(CAST(SUM(SegmentVolume) AS decimal(28,6)),0) AS decimal(12,2)) AS WeightedTerm
INTO #pd_result
FROM mapped GROUP BY Business,Segment
OPTION (MAXDOP 1, RECOMPILE);

-- Закрытия по плану и досрочно идут одной строкой. В доли открытий не входят.
INSERT #pd_result (Business,WeekStart,WeekEnd,Segment,SegmentVolume,SegmentSharePct,ClientRate,WeightedTerm)
SELECT g.Business,@DateFrom,@DateTo,N'Закрытые вклады',
       CAST(ISNULL(SUM(CAST(d.rub AS decimal(24,2))),0)/1000000000.0 AS decimal(18,6)),
       CAST(NULL AS decimal(18,4)),
       CAST(SUM(CAST(d.rub AS decimal(24,2))*CAST(d.rate_con AS decimal(12,8)))
            /NULLIF(SUM(CASE WHEN d.rate_con IS NOT NULL THEN CAST(d.rub AS decimal(24,2)) ELSE 0 END),0)
            AS decimal(9,6)),
       CAST(SUM(CAST(d.rub AS decimal(24,2))*CAST(d.Bucket AS decimal(10,0)))
            /NULLIF(SUM(CAST(d.rub AS decimal(24,2))),0) AS decimal(12,2))
FROM @Groups g LEFT JOIN #pd_deals d ON g.Business=d.Business AND d.closed=1
GROUP BY g.Business;

-- 8. Список участников первых трёх выборок. На клиента приходится одна запись.
-- При сочетании вкладов MASS и PRIVATE только для НС приоритет имеет PRIVATE.
SELECT CLI_ID,MAX(CASE WHEN Business='PRIVATE' THEN 1 ELSE 0 END) AS is_private
INTO #pd_clients
FROM #pd_deals WHERE CLI_ID IS NOT NULL GROUP BY CLI_ID;
CREATE UNIQUE CLUSTERED INDEX ix_clients ON #pd_clients(CLI_ID);
DROP TABLE #pd_deals;

-- 9. Все рублёвые НС на двух датах. Сначала сворачиваем счета до CLI_ID.
-- У остальных клиентов смотрим ДЧБО по НС и ДВС на конец, при отсутствии обеих
-- записей на конец берём признак на начало. В суммах и ставках ДВС нет.
;WITH src_ns AS (
    SELECT t.CLI_ID,t.DT_REP,CASE WHEN t.TSegmentName=N'ДЧБО' THEN 1 ELSE 0 END AS priv,
           CASE WHEN t.section_name=N'Накопительный счёт' THEN CAST(t.OUT_RUB AS decimal(20,2)) END AS rub,
           CASE WHEN t.section_name=N'Накопительный счёт' THEN CAST(t.rate_con AS decimal(18,10)) END AS r
    FROM ALM.ALM.vw_balance_rest_all t
    WHERE t.DT_REP IN (@BaseDate,@DateTo) AND t.CLI_ID IS NOT NULL
      AND t.section_name IN (N'Накопительный счёт',N'До востребования')
      AND t.block_name=N'Привлечение ФЛ' AND t.od_flag=1 AND t.cur='810' AND t.OUT_RUB>=0
),
by_client AS (
    SELECT CLI_ID,MAX(CASE WHEN DT_REP=@DateTo THEN priv END) AS priv_to,
           MAX(CASE WHEN DT_REP=@BaseDate THEN priv END) AS priv_base,
           CAST(SUM(CASE WHEN DT_REP=@BaseDate THEN rub END) AS decimal(26,2)) AS rub0,
           CAST(SUM(CASE WHEN DT_REP=@DateTo THEN rub END) AS decimal(26,2)) AS rub1,
           CAST(SUM(CASE WHEN DT_REP=@BaseDate AND r IS NOT NULL THEN rub END) AS decimal(26,2)) AS w0,
           CAST(SUM(CASE WHEN DT_REP=@DateTo AND r IS NOT NULL THEN rub END) AS decimal(26,2)) AS w1,
           SUM(CASE WHEN DT_REP=@BaseDate THEN rub*r END) AS wr0,
           SUM(CASE WHEN DT_REP=@DateTo THEN rub*r END) AS wr1
    FROM src_ns
    GROUP BY CLI_ID
    HAVING MAX(rub)>0
)
SELECT s.CLI_ID,
       CASE WHEN COALESCE(c.is_private,s.priv_to,s.priv_base)=1 THEN 'PRIVATE'
            WHEN p.CLI_ID IS NOT NULL THEN 'PREMIUM' ELSE 'MASS' END AS Business,
       CASE WHEN c.CLI_ID IS NOT NULL THEN 1 ELSE 0 END AS InReport,
       ISNULL(s.rub0,0) AS rub0,ISNULL(s.rub1,0) AS rub1,
       ISNULL(s.w0,0) AS w0,ISNULL(s.w1,0) AS w1,s.wr0,s.wr1
INTO #pd_ns
FROM by_client s
LEFT JOIN #pd_clients c ON c.CLI_ID=s.CLI_ID
LEFT JOIN #pd_prem p ON p.CLI_ID=s.CLI_ID
OPTION (MAXDOP 1, RECOMPILE);

IF NOT EXISTS (SELECT 1 FROM #pd_ns WHERE rub0>0)
   OR NOT EXISTS (SELECT 1 FROM #pd_ns WHERE rub1>0)
    THROW 50105, N'На одной из дат нет положительных остатков НС по банку. Проверьте загрузку срезов.', 1;
IF EXISTS (SELECT 1 FROM #pd_ns WHERE rub0<>w0 OR rub1<>w1)
    PRINT N'Есть НС с пустым rate_con. Их суммы включены в остатки и исключены из весов ставки.';

-- Ставки взвешены по остаткам с известной ставкой, без усреднения ставок клиентов.
-- Дельта считается в рублях до округления. Для пустой группы сумма равна 0, ставка NULL.
;WITH grouped_ns AS (
    SELECT Business,InReport,
           SUM(rub0) AS s0,SUM(rub1) AS s1,SUM(rub1-rub0) AS delta_rub,
           SUM(wr0)/NULLIF(SUM(w0),0) AS r0,SUM(wr1)/NULLIF(SUM(w1),0) AS r1
    FROM #pd_ns GROUP BY Business,InReport
)
SELECT g.Business,h.InReport,
       CAST(ISNULL(n.s0,0)/1000000000.0 AS decimal(18,6)) AS NSBalanceBefore,
       CAST(n.r0 AS decimal(9,6)) AS NSRateBefore,
       CAST(ISNULL(n.s1,0)/1000000000.0 AS decimal(18,6)) AS NSBalanceAfter,
       CAST(n.r1 AS decimal(9,6)) AS NSRateAfter,
       CAST(ISNULL(n.delta_rub,0)/1000000000.0 AS decimal(18,6)) AS NSDelta
INTO #pd_ns_summary
FROM @Groups g CROSS JOIN (VALUES (1),(0)) h(InReport)
LEFT JOIN grouped_ns n ON n.Business=g.Business AND n.InReport=h.InReport;

-- 10. Четыре результата в фиксированном порядке.
-- 1. MASS без PREMIUM
SELECT WeekStart,WeekEnd,Segment,SegmentVolume,SegmentSharePct,ClientRate,WeightedTerm
FROM #pd_result WHERE Business='MASS'
ORDER BY CASE Segment WHEN N'Итого Открытые' THEN 1 WHEN N'Закрытые вклады' THEN 2 ELSE 0 END,Segment;

-- 2. PREMIUM
SELECT WeekStart,WeekEnd,Segment,SegmentVolume,SegmentSharePct,ClientRate,WeightedTerm
FROM #pd_result WHERE Business='PREMIUM'
ORDER BY CASE Segment WHEN N'Итого Открытые' THEN 1 WHEN N'Закрытые вклады' THEN 2 ELSE 0 END,Segment;

-- 3. PRIVATE
SELECT WeekStart,WeekEnd,Segment,SegmentVolume,SegmentSharePct,ClientRate,WeightedTerm
FROM #pd_result WHERE Business='PRIVATE'
ORDER BY CASE Segment WHEN N'Итого' THEN 1 WHEN N'Закрытые вклады' THEN 2 ELSE 0 END,Segment;

-- 4. НС. Первые три строки — клиенты из выгрузки вкладов, затем три строки остальных.
SELECT Business AS [Сегмент],
       CASE WHEN InReport=1 THEN N'Есть открытие или закрытие' ELSE N'Вне выгрузки вкладов' END AS [Клиенты],
       @BaseDate AS [Дата до], NSBalanceBefore AS [НС было, млрд руб.], NSRateBefore AS [Ставка была],
       @DateTo AS [Дата после], NSBalanceAfter AS [НС стало, млрд руб.], NSRateAfter AS [Ставка стала],
       NSDelta AS [Дельта НС, млрд руб.]
FROM #pd_ns_summary
ORDER BY InReport DESC,CASE Business WHEN 'MASS' THEN 1 WHEN 'PREMIUM' THEN 2 ELSE 3 END;

DROP TABLE #pd_clients,#pd_prem,#pd_ns,#pd_result,#pd_ns_summary;
