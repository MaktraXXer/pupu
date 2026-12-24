USE [ALM_TEST];
SET NOCOUNT ON;

/*
   Проверка отбора Weekly_PQ для MASS и PRIVATE. Запустить целиком в одном окне SSMS.
   Даты берём из выгрузки. Лаг повторно не вычитаем. Функции и таблицы базы не меняются.
   1. Число договоров и объём при действующих фильтрах и эффект снятия только фильтра ставки.
   2. Причины исключений. Неподтверждённые исчезновения идут отдельно.
   3. Договоры для проверки. При нескольких строках баланса у одного договора видны отдельные строки.

   В пределах каждой недели считаем уникальные CON_ID. Суммы в первом и втором результатах
   в млн руб., на уровне строки в третьем результате в рублях. Суммы до округления Weekly_PQ.
   Проверяем рублёвый основной долг по срочным вкладам ФЛ. Разбивка как в двух Weekly_PQ.
   Ставка открытий берётся за WeekEnd, ставка закрытий за день до WeekStart.
   У MASS нулевая ставка допустима. У PRIVATE допускается также NULL.
   Закрытие по DT_CLOSE и подтверждённая досрочка попадают в одну строку.
   Внутри этого отбора не восстанавливаются открытия, которых вообще нет на конечном срезе.
   Состояние источников на момент запуска. Если баланс перезагрузили, старая версия им не восстанавливается.
*/
DECLARE @LastEnd date = '20261223',    -- максимальный WeekEnd
        @Weeks int = 1,               -- поставить 9 для всей выгрузки
        @ExcludeMP bit = 1,           -- третий аргумент PRIVATE
        @Detail int = 2;              -- 0 без деталей, 1 только эффект ставки, 2 все отсечения

IF @Weeks IS NULL OR @Weeks NOT BETWEEN 1 AND 20 OR @LastEnd IS NULL OR @ExcludeMP IS NULL
    THROW 50100, N'Проверьте параметры.', 1;

DECLARE @To date = @LastEnd, @From date, @Base date, @After date, @i int = 1;
DROP TABLE IF EXISTS #wa_end, #wa_src, #wa_candidates, #wa_early, #wa_log, #wa_deal, #wa_dates;
CREATE TABLE #wa_dates (week_end date PRIMARY KEY, week_start date NOT NULL, base_dt date NOT NULL);
CREATE TABLE #wa_log
(
    week_end date, flow_id tinyint, business varchar(7), cli_id decimal(19,0), con_id decimal(19,0),
    prod nvarchar(300), dt_open date, dt_close date, dt_plan date, dt_fact date,
    termdays int, rub decimal(20,2), rate_con decimal(18,10),
    planned int, early_now int, hit int, hit_no_rate int, hit_wide int,
    bad_rate int, bad_term int, bad_float int, bad_mp int, bad_amount int
);

-- Точный список PRIVATE. Сравнение названий такое же, как в Weekly_PQ.
DECLARE @MP TABLE (prod nvarchar(300) COLLATE Cyrillic_General_CI_AS PRIMARY KEY);
INSERT @MP SELECT DISTINCT m.prod COLLATE Cyrillic_General_CI_AS
FROM (VALUES
 (N'ДОМа надёжно'), (N'Всё в ДОМ'), (N'Надёжный'), (N'Надёжный VIP'),
 (N'Надёжный премиум'), (N'Надёжныйпромо'), (N'Надёжный промо'), (N'Надёжный старт'),
 (N'Надёжный T2'), (N'Надёжный Т2'), (N'Надёжный Мегафон'), (N'Надёжныйпрайм'),
 (N'Надёжный прайм'), (N'Надёжный процент'), (N'Надёжныйпроцент'), (N'Могучий')
) m(prod);

WHILE @i <= @Weeks
BEGIN
    SET @From = DATEADD(day,-((DATEDIFF(day,'19000104',@To)%7+7)%7),@To);
    SET @Base = DATEADD(day,-1,@From);
    SET @After = DATEADD(day,1,@To);
    INSERT #wa_dates VALUES (@To,@From,@Base);

    -- Конечный срез читаем один раз. Для старых договоров достаточно ключа и остатка.
    -- Для проверки наличия не применяем ни клиентский сегмент, ни ограничения ставки и срока.
    SELECT v.CLI_ID, v.CON_ID, v.OUT_RUB, CAST(v.dt_open AS date) AS dt_open,
           CASE WHEN v.dt_open >= @From THEN v.PROD_NAME_res END AS prod,
           CASE WHEN v.dt_open >= @From THEN v.TSegmentName END AS seg,
           CASE WHEN v.dt_open >= @From THEN v.termdays END AS termdays,
           CASE WHEN v.dt_open >= @From THEN v.rate_con END AS rate_con,
           CASE WHEN v.dt_open >= @From THEN v.is_floatrate END AS is_floatrate
    INTO #wa_end
    FROM ALM.ALM.vw_balance_rest_all v
    WHERE v.DT_REP = @To
      AND v.section_name = N'Срочные' AND v.block_name = N'Привлечение ФЛ'
      AND v.ap = N'Пассив' AND v.od_flag = 1 AND v.cur = '810'
      AND (v.OUT_RUB > 0 OR (v.dt_open >= @From AND v.dt_open < @After))
    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (SELECT 1 FROM #wa_end WHERE OUT_RUB > 0)
    BEGIN
        DECLARE @Err nvarchar(256) = CONCAT(N'Нет положительных остатков на ',CONVERT(char(10),@To,104),N'. Проверьте загрузку.');
        THROW 50101, @Err, 1;
    END;
    IF NOT EXISTS (
        SELECT 1 FROM ALM.ALM.vw_balance_rest_all v
        WHERE v.DT_REP = @Base AND v.section_name = N'Срочные' AND v.block_name = N'Привлечение ФЛ'
          AND v.ap = N'Пассив' AND v.od_flag = 1 AND v.cur = '810' AND v.OUT_RUB > 0
    )
    BEGIN
        DECLARE @ErrBase nvarchar(256) = CONCAT(N'Нет начального среза на ',CONVERT(char(10),@Base,104),N'. Проверьте загрузку.');
        THROW 50102, @ErrBase, 1;
    END;

    -- Для закрытий оставляем плановые выходы и исчезнувшие договоры.
    -- Дубли на конечном срезе не размножают начальный остаток.
    ;WITH end_keys AS
    (
        SELECT CLI_ID, CON_ID FROM #wa_end
        WHERE OUT_RUB > 0 AND CLI_ID IS NOT NULL AND CON_ID IS NOT NULL
        GROUP BY CLI_ID, CON_ID
    ),
    events AS
    (
        SELECT 1 AS flow_id, e.CLI_ID, e.CON_ID, e.OUT_RUB, e.dt_open, e.prod, e.seg,
               e.termdays,e.rate_con,e.is_floatrate,CAST(NULL AS date) AS dt_close,
               CAST(NULL AS date) AS dt_plan, 0 AS planned, 0 AS absent_end
        FROM #wa_end e
        WHERE e.dt_open BETWEEN @From AND @To

        UNION ALL

        SELECT 2, b.CLI_ID,b.CON_ID,b.OUT_RUB,CAST(b.dt_open AS date),b.PROD_NAME_res,b.TSegmentName,
               b.termdays,b.rate_con,b.is_floatrate,CAST(b.DT_CLOSE AS date),CAST(b.DT_CLOSE_PLAN AS date),
               CASE WHEN b.DT_CLOSE >= @From AND b.DT_CLOSE < @After THEN 1 ELSE 0 END,
               CASE WHEN k.CON_ID IS NULL THEN 1 ELSE 0 END
        FROM ALM.ALM.vw_balance_rest_all b
        LEFT JOIN end_keys k ON k.CLI_ID=b.CLI_ID AND k.CON_ID=b.CON_ID
        WHERE b.DT_REP = @Base
          AND b.section_name = N'Срочные' AND b.block_name = N'Привлечение ФЛ'
          AND b.ap = N'Пассив' AND b.od_flag = 1 AND b.cur = '810'
          AND ((b.DT_CLOSE >= @From AND b.DT_CLOSE < @After) OR (k.CON_ID IS NULL AND b.OUT_RUB > 0))
    ),
    segmented AS
    (
        SELECT e.*,
               CASE WHEN e.seg = N'ДЧБО' OR e.prod IN (
                       N'Классический',N'Привилегия',N'Достояние',N'Достояние без опций',
                       N'Достояние с пополнением и снятием',N'Достояние (перем.ст.) без опций',
                       N'Достояние (перем.ст.) с пополнением и снятием'
                    ) THEN 'PRIVATE' ELSE 'MASS' END AS business
        FROM events e
    ),
    flags AS
    (
        SELECT t.*,
           CASE WHEN t.business='MASS' AND t.rate_con IS NULL THEN 1 ELSE 0 END AS bad_rate,
           CASE WHEN t.termdays BETWEEN 28 AND 1830 THEN 0 ELSE 1 END AS bad_term,
           CASE WHEN t.OUT_RUB > 0 THEN 0 ELSE 1 END AS bad_amount,
           CASE WHEN t.business='MASS' AND (ISNULL(t.is_floatrate,0)<>0 OR EXISTS
                (SELECT 1 FROM LIQUIDITY.liq.man_FloatContracts f WHERE f.CON_ID=t.CON_ID))
                THEN 1 ELSE 0 END AS bad_float,
           CASE WHEN t.business='PRIVATE' AND @ExcludeMP=1 AND mp.prod IS NOT NULL
                THEN 1 ELSE 0 END AS bad_mp
        FROM segmented t
        LEFT JOIN @MP mp ON mp.prod=t.prod COLLATE Cyrillic_General_CI_AS
    )
    SELECT f.*,
           CASE WHEN bad_amount+bad_term+bad_float+bad_mp+bad_rate=0 THEN 1 ELSE 0 END AS pass_now,
           CASE WHEN bad_amount+bad_term+bad_float+bad_mp=0 THEN 1 ELSE 0 END AS pass_no_rate
    INTO #wa_src
    FROM flags f
    OPTION (MAXDOP 1, RECOMPILE);
    DROP TABLE #wa_end;

    -- Повторяем проверку плановой даты по каждой выборке отдельно.
    -- 0 текущие правила, 1 снят только rate_con IS NOT NULL, 2 проверка остальных фильтров.
    SELECT s.business,s.CLI_ID,s.CON_ID,m.variant_id,MIN(s.dt_plan) AS plan_dt
    INTO #wa_candidates
    FROM #wa_src s
    CROSS APPLY (VALUES (0,s.pass_now),(1,s.pass_no_rate),(2,1)) m(variant_id,keep_row)
    WHERE s.flow_id=2 AND s.absent_end=1 AND s.CLI_ID IS NOT NULL AND s.CON_ID IS NOT NULL
      AND m.keep_row=1
    GROUP BY s.business,s.CLI_ID,s.CON_ID,m.variant_id
    HAVING MIN(s.dt_plan)>@From AND MIN(s.dt_plan)=MAX(s.dt_plan)
       AND COUNT_BIG(s.dt_plan)=COUNT_BIG(*)
    OPTION (MAXDOP 1, RECOMPILE);

    ;WITH fact AS
    (
        SELECT k.CLI_ID,k.CON_ID,MAX(CAST(h.DT_CLOSE AS date)) AS dt_fact
        FROM (SELECT DISTINCT CLI_ID,CON_ID FROM #wa_candidates) k
        JOIN LIQUIDITY.liq.DepositContract_all h ON h.CLI_ID=k.CLI_ID AND h.CON_ID=k.CON_ID
        WHERE h.cli_short_name=N'ФЛ' AND h.cur='RUR' AND h.DT_CLOSE IS NOT NULL
        GROUP BY k.CLI_ID,k.CON_ID
        HAVING MIN(CAST(h.DT_CLOSE AS date))=MAX(CAST(h.DT_CLOSE AS date))
           AND MAX(CAST(h.DT_CLOSE AS date)) BETWEEN @From AND @To
    )
    SELECT c.business,c.CLI_ID,c.CON_ID,h.dt_fact,
           MAX(CASE WHEN c.variant_id=0 THEN 1 ELSE 0 END) AS e0,
           MAX(CASE WHEN c.variant_id=1 THEN 1 ELSE 0 END) AS e1,
           MAX(CASE WHEN c.variant_id=2 THEN 1 ELSE 0 END) AS e2
    INTO #wa_early
    FROM #wa_candidates c
    JOIN fact h ON h.CLI_ID=c.CLI_ID AND h.CON_ID=c.CON_ID AND h.dt_fact<c.plan_dt
    GROUP BY c.business,c.CLI_ID,c.CON_ID,h.dt_fact
    OPTION (MAXDOP 1, RECOMPILE);

    INSERT #wa_log
    SELECT @To,s.flow_id,s.business,s.CLI_ID,s.CON_ID,s.prod,s.dt_open,s.dt_close,s.dt_plan,e.dt_fact,
           s.termdays,s.OUT_RUB,s.rate_con,s.planned,ISNULL(e.e0,0),
           CASE WHEN s.pass_now=1 AND (s.flow_id=1 OR s.planned=1 OR e.e0=1) THEN 1 ELSE 0 END,
           CASE WHEN s.pass_no_rate=1 AND (s.flow_id=1 OR s.planned=1 OR e.e1=1) THEN 1 ELSE 0 END,
           CASE WHEN s.flow_id=1 OR s.planned=1 OR e.e2=1 THEN 1 ELSE 0 END,
           s.bad_rate,s.bad_term,s.bad_float,s.bad_mp,s.bad_amount
    FROM #wa_src s
    LEFT JOIN #wa_early e ON s.flow_id=2 AND e.business=s.business AND e.CLI_ID=s.CLI_ID AND e.CON_ID=s.CON_ID;

    DROP TABLE #wa_src, #wa_candidates, #wa_early;
    SET @To = @Base;
    SET @i += 1;
END;

-- Разные строки одного CON_ID не считаются разными договорами.
-- Суммируем как в функциях. Если прошла часть строк, договор уже есть в отчёте.
;WITH grouped AS
(
    SELECT week_end,business,flow_id,con_id,
           MAX(hit) AS seen_now,MAX(hit_no_rate) AS seen_alt,MAX(hit_wide) AS seen_wide,
           MAX(CASE WHEN hit=1 AND rate_con IS NULL THEN 1 ELSE 0 END) AS kept_null,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN 1 ELSE 0 END) AS part_cut,
           MAX(CASE WHEN hit<>hit_no_rate THEN 1 ELSE 0 END) AS changed,
           SUM(CASE WHEN hit=1 THEN rub ELSE 0 END) AS kept_rub,
           SUM(CASE WHEN hit=0 AND hit_wide=1 AND rub>0 THEN rub ELSE 0 END) AS cut_rub,
           SUM(CASE WHEN hit_no_rate=1 AND hit=0 THEN rub
                    WHEN hit_no_rate=0 AND hit=1 THEN -rub ELSE 0 END) AS delta_rub,
           SUM(CASE WHEN rub>0 THEN rub ELSE 0 END) AS positive_rub,
           SUM(CASE WHEN con_id IS NULL THEN CAST(1 AS bigint) ELSE 0 END) AS no_id_rows,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN bad_rate ELSE 0 END) AS f_rate,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN bad_term ELSE 0 END) AS f_term,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN bad_float ELSE 0 END) AS f_float,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN bad_mp ELSE 0 END) AS f_mp,
           MAX(CASE WHEN hit=0 AND hit_wide=1 THEN bad_amount ELSE 0 END) AS f_amount
    FROM #wa_log
    GROUP BY week_end,business,flow_id,con_id
)
SELECT g.*,
       CASE
         WHEN con_id IS NULL THEN N'Нет CON_ID. В числе договоров не учитывается'
         WHEN seen_now=0 AND seen_alt=1 THEN N'Договор вернётся при снятии только фильтра ставки'
         WHEN seen_now=1 AND seen_alt=0 THEN N'При снятии фильтра ставки меняется проверка даты закрытия'
         WHEN seen_now=1 AND changed=1 THEN N'Договор уже есть. Снятие фильтра ставки меняет состав строк'
         WHEN seen_now=1 AND part_cut=1 THEN N'Договор уже есть. Часть строк отсечена другими фильтрами'
         WHEN seen_now=1 THEN N'Прошёл фильтры'
         WHEN seen_wide=0 THEN N'Исчез с баланса. Закрытие не подтверждено'
         ELSE STUFF(CONCAT(
              CASE WHEN f_rate=1 THEN N' + нет ставки' ELSE N'' END,
              CASE WHEN f_float=1 THEN N' + плавающая ставка MASS' ELSE N'' END,
              CASE WHEN f_mp=1 THEN N' + маркетплейс PRIVATE' ELSE N'' END,
              CASE WHEN f_term=1 THEN N' + срок пуст или вне 28–1830 дней' ELSE N'' END,
              CASE WHEN f_amount=1 THEN N' + остаток пуст или неположительный' ELSE N'' END
              ),1,3,N'')
       END AS reason
INTO #wa_deal
FROM grouped g;
CREATE UNIQUE CLUSTERED INDEX IX_wa_deal ON #wa_deal(week_end,business,flow_id,con_id);

-- 1. Главное. Плюс к объёму учитывает и недостающие строки уже учтённых договоров.
-- Закрытия оцениваются по остатку на начало, открытия по остатку на конец.
SELECT w.week_start AS WeekStart,w.week_end AS WeekEnd,b.business AS [Сегмент],
       f.caption AS [Событие],CASE WHEN f.flow_id=1 THEN w.week_end ELSE w.base_dt END AS [Дата ставки],
       COUNT_BIG(CASE WHEN d.seen_now=1 THEN d.con_id END) AS [Прошли фильтры, шт],
       CAST(COALESCE(SUM(d.kept_rub),0)/1000000.0 AS decimal(24,6)) AS [Прошли фильтры, млн руб],
       COUNT_BIG(CASE WHEN d.seen_now=0 AND d.seen_alt=1 THEN d.con_id END) AS [Вернутся без фильтра ставки, шт],
       CAST(COALESCE(SUM(d.delta_rub),0)/1000000.0 AS decimal(24,6)) AS [Изменение без фильтра ставки, млн руб],
       COUNT_BIG(CASE WHEN d.seen_now=0 AND d.seen_alt=0 AND d.seen_wide=1 THEN d.con_id END) AS [Другие отсечения, шт],
       COUNT_BIG(CASE WHEN d.kept_null=1 THEN d.con_id END) AS [Уже учтены с NULL ставки, шт],
       COUNT_BIG(CASE WHEN d.seen_now=0 AND d.seen_alt=0 AND d.seen_wide=0 THEN d.con_id END) AS [Без подтверждения закрытия, шт],
       COALESCE(SUM(d.no_id_rows),0) AS [Строк без CON_ID]
FROM #wa_dates w
CROSS JOIN (VALUES ('MASS'),('PRIVATE')) b(business)
CROSS JOIN (VALUES (1,N'Открытия'),(2,N'Закрытия')) f(flow_id,caption)
LEFT JOIN #wa_deal d ON d.week_end=w.week_end AND d.business=b.business AND d.flow_id=f.flow_id
GROUP BY w.week_start,w.week_end,w.base_dt,b.business,f.flow_id,f.caption
ORDER BY w.week_end DESC,b.business,f.flow_id;

-- 2. Причины взаимоисключающие. Остаток неподтверждённых договоров не входит в отсечения.
SELECT week_end AS WeekEnd,business AS [Сегмент],
       CASE WHEN flow_id=1 THEN N'Открытия' ELSE N'Закрытия' END AS [Событие],
       reason AS [Причина],COUNT_BIG(con_id) AS [Договоров],
       CAST(SUM(cut_rub)/1000000.0 AS decimal(24,6)) AS [Отсечённый положительный остаток, млн руб],
       CAST(SUM(delta_rub)/1000000.0 AS decimal(24,6)) AS [Изменение без фильтра ставки, млн руб],
       CAST(SUM(CASE WHEN seen_now=0 AND seen_alt=0 AND seen_wide=0 THEN positive_rub ELSE 0 END)
            /1000000.0 AS decimal(24,6)) AS [Без подтверждения, млн руб]
FROM #wa_deal
WHERE seen_now=0 OR changed=1 OR part_cut=1 OR con_id IS NULL
GROUP BY week_end,business,flow_id,reason
ORDER BY week_end DESC,business,flow_id,[Договоров] DESC;

-- 3. Строки баланса с установленной причиной. Для неизвестных CON_ID флаги видны в #wa_log.
-- Исчезновения без подтверждения можно отдельно посмотреть запросом после этого блока.
IF @Detail IN (1,2)
BEGIN
    SELECT l.week_end AS WeekEnd,l.business AS [Сегмент],
           CASE WHEN l.flow_id=1 THEN N'Открытие'
                WHEN l.planned=1 THEN N'Закрытие по DT_CLOSE' ELSE N'Досрочное закрытие' END AS [Событие],
           CASE WHEN l.flow_id=1 THEN w.week_end ELSE w.base_dt END AS [Дата ставки],
           d.reason AS [Причина],l.cli_id,l.con_id,l.prod AS PROD_NAME_res,l.dt_open,
           l.dt_close AS DT_CLOSE_баланс,l.dt_plan AS DT_CLOSE_PLAN,l.dt_fact AS DT_CLOSE_досрочное,
           l.termdays,l.rub AS OUT_RUB,l.rate_con,l.hit AS [Строка учтена],l.hit_no_rate AS [Без фильтра ставки],
           l.bad_rate,l.bad_float,l.bad_mp,l.bad_term,l.bad_amount
    FROM #wa_log l
    JOIN #wa_dates w ON w.week_end=l.week_end
    JOIN #wa_deal d ON d.week_end=l.week_end AND d.business=l.business
                   AND d.flow_id=l.flow_id AND d.con_id=l.con_id
    WHERE l.hit<>l.hit_no_rate OR (@Detail=2 AND l.hit=0 AND l.hit_wide=1)
    ORDER BY l.week_end DESC,l.business,l.flow_id,l.bad_rate DESC,l.rub DESC,l.con_id;
END;

/*
SELECT * FROM #wa_log
WHERE flow_id=2 AND hit=0 AND hit_no_rate=0 AND hit_wide=0
ORDER BY week_end DESC,rub DESC;
*/
