Посмотрел вложение. **На 18 декабря 2026 года функция с параметрами по умолчанию должна показывать неделю 10–16 декабря.** В коде конец недели — среда, `@DataLag = 0`.

Но заметил, что во вложении дважды приведена одна и та же функция MASS, а не MASS и PRIVATE.

### **1. Принудительный вызов за неделю 10–16 декабря**

**MASS:**

```
SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ
(
    '20261216', 1, DEFAULT, DEFAULT, DEFAULT, 0, 0
)
ORDER BY WeekEnd DESC, Segment;
```

**PRIVATE** (если название и параметры функции остались прежними):

```
SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaPRIVATE_Weekly_PQ
(
    '20261216', 1, DEFAULT, DEFAULT, DEFAULT, 0, 0
)
ORDER BY WeekEnd DESC, Segment;
```

Считаем только одну неделю вместо девяти, поэтому должно быть быстрее.

### **2. Проверяем наличие баланса на необходимые даты**

```
SELECT
    dt_rep,
    COUNT_BIG(*) AS rows_count,
    COUNT(DISTINCT con_id) AS contracts_count,
    SUM(out_rub) / 1e9 AS balance_bln
FROM ALM.ALM.vw_balance_rest_all
WHERE dt_rep IN ('20261209', '20261216')
  AND section_name = N'Срочные'
  AND block_name = N'Привлечение ФЛ'
  AND od_flag = 1
  AND cur = '810'
  AND out_rub > 0
GROUP BY dt_rep
ORDER BY dt_rep
OPTION (MAXDOP 1, RECOMPILE);
```

Функциям нужны обе даты:

- **9 декабря** — баланс перед началом недели;
- **16 декабря** — баланс на конец недели.

### **3. Проверяем, какую неделю определяет SQL Server**

```
DECLARE @dt date = CAST(GETDATE() AS date);

SELECT
    GETDATE() AS server_datetime,
    DATEADD(day, -6, w.WeekEnd) AS WeekStart,
    w.WeekEnd
FROM (
    SELECT DATEADD(day,
        -((DATEDIFF(day,'19000103',@dt) % 7 + 7) % 7),
        @dt
    ) AS WeekEnd
) w;
```

Ожидаемый результат:

| WeekStart  | WeekEnd    |
| ---------- | ---------- |
| 2026-12-10 | 2026-12-16 |

### **4. Проверяем версии установленных функций**

```
USE ALM_TEST;

SELECT
    SCHEMA_NAME(schema_id) AS schema_name,
    name,
    modify_date
FROM sys.objects
WHERE name LIKE '%Weekly_PQ%'
ORDER BY name;
```

**Важный момент:** даже при отсутствии новых привлечений функция MASS из вложения должна вернуть строку «Закрытые вклады», поскольку она формируется безусловно на каждой неделе.

Если принудительный вызов возвращает 16 декабря, а коллега не видит эту неделю в Excel, я бы в первую очередь проверял обновление Power Query, его параметры и фильтры, а не переписывал функции.
