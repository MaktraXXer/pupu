-- Запуск после третьей выборки в той же сессии SSMS. Все суммы в млрд руб.
-- Строки «из них» входят в итог своей группы. НОВ / НДП / НДМ считаются один раз.
IF OBJECT_ID('tempdb..#p26_result') IS NULL
    THROW 50104, N'Запустите основной скрипт с @QuickOnly = 0 в этом же окне.', 1;

SELECT v.item AS [Показатель],
       CAST(SUM(v.amt) / 1000000000.0 AS decimal(18,6)) AS [Всего],
       CAST(SUM(CASE WHEN r.tagged=1 THEN v.amt ELSE 0 END) / 1000000000.0 AS decimal(18,6)) AS [С надбавкой],
       CAST(SUM(CASE WHEN r.tagged=0 THEN v.amt ELSE 0 END) / 1000000000.0 AS decimal(18,6)) AS [Без метки]
FROM #p26_result r
CROSS APPLY (VALUES
    (1, N'Открытия PRIVATE в октябре на 31.10', r.rub),
    (2, N'По тарифу новых денег', CASE WHEN r.strict_nd=1 THEN r.rub ELSE 0 END),
    (3, N'   из них новые клиенты и прирост действующих',
        CASE WHEN r.strict_nd=1 THEN
            CASE WHEN r.funding=N'Новый клиент' THEN r.rub ELSE ISNULL(r.growth_rub,0) END
        ELSE 0 END),
    (4, N'   из них старые средства',
        CASE WHEN r.strict_nd=1 THEN ISNULL(r.rub-r.growth_rub,0) ELSE 0 END),
    (5, N'   из них недостаточно данных',
        CASE WHEN r.strict_nd=1 AND r.funding=N'Нет данных' THEN r.rub ELSE 0 END),
    (6, N'Вне тарифа новых денег', CASE WHEN r.strict_nd=0 THEN r.rub ELSE 0 END),
    (7, N'   из них 15% выше базы',
        CASE WHEN r.above_base=1 AND r.is_15=1 THEN r.rub ELSE 0 END),
    (8, N'   из них прочие ставки выше базы',
        CASE WHEN r.above_base=1 AND r.is_15=0 AND r.strict_nd=0 THEN r.rub ELSE 0 END),
    (9, N'   из них остальные вклады',
        CASE WHEN r.above_base=0 THEN r.rub ELSE 0 END)
) v(pos,item,amt)
GROUP BY v.pos,v.item
ORDER BY v.pos;
