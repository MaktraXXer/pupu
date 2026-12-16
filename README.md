USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @ReportDate date = '20261130';
DECLARE @OpenFrom date = '20261101';
DECLARE @OpenTo date = '20261130';

DROP TABLE IF EXISTS #nov_base;
DROP TABLE IF EXISTS #nov_history;
DROP TABLE IF EXISTS #nov_prior;
DROP TABLE IF EXISTS #nov_result;

SELECT
    v.con_id,
    v.cli_id,
    CAST(v.dt_open AS date) AS dt_open,
    v.prod_name_res,
    v.termdays,
    v.rate_con,
    v.conv,
    CAST(v.out_rub AS decimal(24,2)) AS out_rub,

    f.is_fu,

    CASE
        WHEN f.is_fu = 1
          OR v.prod_name_res IN (
              N'ДОМа надёжно',
              N'Всё в ДОМ'
          )
        THEN 1 ELSE 0
    END AS is_mp,

    CASE
        WHEN v.prod_id = 347
          OR v.prod_name_res = N'Российский Капитал VIP'
        THEN 1 ELSE 0
    END AS is_advance,

    CASE
        WHEN v.termdays BETWEEN 45 AND 70
         AND ISNULL(v.conv,'AT_THE_END') = 'AT_THE_END'
         AND ABS(v.rate_con - 0.1500) <= 0.0005
        THEN 1 ELSE 0
    END AS special_2m,

    CASE
        WHEN ISNULL(TRY_CAST(a.[Нов] AS int),0) = 1
        THEN 1 ELSE 0
    END AS is_nov,

    CASE
        WHEN ISNULL(TRY_CAST(a.[НДМ] AS int),0) = 1
          OR ISNULL(TRY_CAST(a.[НДП] AS int),0) = 1
        THEN 1 ELSE 0
    END AS is_nd,

    CASE
        WHEN ISNULL(TRY_CAST(a.[Пнс] AS int),0) = 1
          OR ISNULL(TRY_CAST(a.[Мпл] AS int),0) = 1
        THEN 1 ELSE 0
    END AS is_pns_mpl,

    CASE
        WHEN ISNULL(TRY_CAST(a.[От1] AS int),0) = 1
          OR ISNULL(TRY_CAST(a.[Пк2] AS int),0) = 1
        THEN 1 ELSE 0
    END AS is_retention,

    ISNULL(d.dict_match,0) AS dict_match

INTO #nov_base

FROM ALM.ALM.vw_balance_rest_all v WITH (NOLOCK)

CROSS APPLY (
    SELECT CASE
        WHEN v.prod_name_res IN (
            N'Надёжный',
            N'Надёжный VIP',
            N'Надёжный премиум',
            N'Надёжныйпромо',
            N'Надёжный промо',
            N'Надёжный старт',
            N'Надёжный T2',
            N'Надёжный Т2',
            N'Надёжный Мегафон',
            N'Надёжныйпрайм',
            N'Надёжный прайм',
            N'Надёжный процент',
            N'Надёжныйпроцент',
            N'Могучий'
        )
        THEN 1 ELSE 0
    END AS is_fu
) f

OUTER APPLY (
    SELECT TOP (1)
        a.[Нов],
        a.[НДМ],
        a.[НДП],
        a.[Пнс],
        a.[Мпл],
        a.[От1],
        a.[Пк2]

    FROM ALM.ehd.attr_DepoFLConditions a WITH (NOLOCK)

    WHERE a.con_id = v.con_id

    ORDER BY
        a.DT_UPDATE DESC,
        a.loaddate DESC
) a

OUTER APPLY (
    SELECT TOP (1)
        1 AS dict_match

    FROM ALM_TEST.WORK.promo_new_money_rate_dict d

    WHERE v.dt_open BETWEEN d.date_from AND d.date_to
      AND v.termdays BETWEEN d.term_min AND d.term_max
      AND v.out_rub BETWEEN d.amount_from AND d.amount_to
      AND ABS(v.rate_con - d.promo_rate) <= 0.0005

      AND d.conv_type = CASE
          WHEN ISNULL(v.conv,'AT_THE_END') = 'AT_THE_END'
              THEN 'AT_THE_END'
          ELSE 'NOT_AT_THE_END'
      END
) d

WHERE v.dt_rep = @ReportDate

  AND v.dt_open >= @OpenFrom
  AND v.dt_open < DATEADD(day,1,@OpenTo)

  AND v.section_name = N'Срочные'
  AND v.block_name = N'Привлечение ФЛ'
  AND v.ap = N'Пассив'
  AND v.od_flag = 1
  AND v.cur = '810'
  AND v.out_rub > 0
  AND v.rate_con IS NOT NULL
  AND ISNULL(v.is_floatrate,0) = 0
  AND v.termdays BETWEEN 28 AND 1830

  AND ISNULL(v.TSegmentName,N'') <> N'ДЧБО'

  AND ISNULL(v.prod_name_res,N'') NOT IN (
      N'Классический',
      N'Привилегия',
      N'Достояние',
      N'Достояние без опций',
      N'Достояние с пополнением и снятием',
      N'Достояние (перем.ст.) без опций',
      N'Достояние (перем.ст.) с пополнением и снятием'
  )

  AND NOT EXISTS (
      SELECT 1
      FROM LIQUIDITY.liq.man_FloatContracts fc
      WHERE fc.con_id = v.con_id
  )

OPTION (MAXDOP 1, RECOMPILE);


CREATE CLUSTERED INDEX IX_nov_base
ON #nov_base (cli_id, con_id);


/* Результат 1 */

;WITH src AS (

    SELECT *,

        CASE
            WHEN is_nov = 1
                THEN N'01. НОВ'

            WHEN is_nd = 1
                THEN N'02. НДМ / НДП'

            ELSE N'03. Остальные вклады'

        END AS category

    FROM #nov_base

)

SELECT
    ISNULL(category,N'Итого') AS category,

    CAST(SUM(out_rub)/1e9 AS decimal(18,4))
        AS volume_bln,

    COUNT(DISTINCT con_id) AS contracts_count,

    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(out_rub * rate_con)
        / NULLIF(SUM(out_rub),0) AS avg_rate

FROM src

GROUP BY GROUPING SETS (
    (category),
    ()
)

ORDER BY GROUPING(category), category;

GO


USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @OpenFrom date = '20261101';
DECLARE @OpenTo date = '20261130';
DECLARE @PrevFrom date = DATEADD(month,-1,@OpenFrom);

IF OBJECT_ID('tempdb..#nov_base') IS NULL
    THROW 50001, N'Сначала запустите скрипт 1', 1;

DROP TABLE IF EXISTS #nov_history;
DROP TABLE IF EXISTS #nov_prior;
DROP TABLE IF EXISTS #nov_result;


/* 1. История клиентов ФУ и предложения 15% */

SELECT
    h.cli_id,
    h.con_id,
    MIN(CAST(h.dt_open AS date)) AS dt_open

INTO #nov_history

FROM LIQUIDITY.liq.DepositContract_all h WITH (NOLOCK)

INNER JOIN (

    SELECT DISTINCT cli_id

    FROM #nov_base

    WHERE cli_id IS NOT NULL

      AND (
          is_fu = 1

          OR (
              special_2m = 1
              AND is_mp = 0
              AND is_advance = 0
              AND ISNULL(prod_name_res,N'')
                  <> N'Активный процент'
          )
      )

) c ON c.cli_id = h.cli_id

WHERE h.dt_open IS NOT NULL
  AND h.dt_open < DATEADD(day,1,@OpenTo)
  AND h.con_id IS NOT NULL
  AND h.cli_short_name = N'ФЛ'
  AND h.cur = 'RUR'

  AND ISNULL(h.prod_name,N'') NOT IN (
      N'Агентские эскроу ФЛ по ставке КС+спред',
      N'Спец. банк.счёт',
      N'Залоговый',
      N'Агентские эскроу ФЛ по ставке КС/2',
      N'Эскроу',
      N'Депозит ФЛ (суррогатный договор для счета Новой Афины)'
  )

GROUP BY h.cli_id, h.con_id

OPTION (MAXDOP 1, RECOMPILE);


CREATE CLUSTERED INDEX IX_nov_history
ON #nov_history (cli_id, con_id);


/* Клиенты с историей до ноября */

SELECT DISTINCT cli_id

INTO #nov_prior

FROM #nov_history

WHERE dt_open < @OpenFrom;


CREATE UNIQUE CLUSTERED INDEX IX_nov_prior
ON #nov_prior (cli_id);


/* 2. Расчет новых денег по предложению 15% */

;WITH special AS (

    SELECT DISTINCT
        b.con_id,
        b.cli_id,
        b.dt_open

    FROM #nov_base b

    INNER JOIN #nov_prior p
        ON p.cli_id = b.cli_id

    WHERE b.special_2m = 1
      AND b.is_mp = 0
      AND b.is_advance = 0

      AND ISNULL(b.prod_name_res,N'')
          <> N'Активный процент'

),

special_open AS (

    SELECT
        s.*,
        ISNULL(a.open_amount,0) AS open_amount

    FROM special s

    OUTER APPLY (

        SELECT
            SUM(CAST(b.out_rub AS decimal(28,6)))
                AS open_amount

        FROM LIQUIDITY.liq.DepositContract_Saldo b
            WITH (NOLOCK)

        WHERE b.con_id = s.con_id
          AND b.dt_from < DATEADD(day,1,s.dt_open)

          AND (
              b.dt_to IS NULL
              OR b.dt_to >= s.dt_open
          )

    ) a

),

special_days AS (

    SELECT
        cli_id,
        dt_open,
        SUM(open_amount) AS total_open_amount

    FROM special_open

    GROUP BY cli_id, dt_open

),

windows AS (

    SELECT
        cli_id,
        MAX(dt_open) AS max_open

    FROM special_days

    GROUP BY cli_id

),

saldo_clipped AS (

    SELECT
        w.cli_id,
        w.max_open,
        CAST(s.out_rub AS decimal(28,6)) AS out_rub,

        b.effective_from,
        b.effective_to

    FROM windows w

    INNER JOIN #nov_history h
        ON h.cli_id = w.cli_id
       AND h.dt_open <= w.max_open

    INNER JOIN LIQUIDITY.liq.DepositContract_Saldo s
        WITH (NOLOCK)

        ON s.con_id = h.con_id
       AND s.dt_from < DATEADD(day,1,w.max_open)

       AND (
           s.dt_to IS NULL
           OR s.dt_to >= @PrevFrom
       )

    CROSS APPLY (

        SELECT

            (
                SELECT MAX(dt)

                FROM (VALUES
                    (CAST(s.dt_from AS date)),
                    (h.dt_open),
                    (@PrevFrom)
                ) v(dt)

            ) AS effective_from,

            (
                SELECT MIN(dt)

                FROM (VALUES
                    (ISNULL(CAST(s.dt_to AS date),w.max_open)),
                    (w.max_open)
                ) v(dt)

            ) AS effective_to

    ) b

    WHERE s.out_rub IS NOT NULL
      AND b.effective_from <= b.effective_to

),

events AS (

    SELECT
        cli_id,
        effective_from AS event_date,
        out_rub AS delta

    FROM saldo_clipped

    UNION ALL

    SELECT
        cli_id,
        DATEADD(day,1,effective_to),
        -out_rub

    FROM saldo_clipped

    WHERE effective_to < max_open

    UNION ALL

    SELECT cli_id,@PrevFrom,0
    FROM windows

    UNION ALL

    SELECT cli_id,@OpenFrom,0
    FROM windows

    UNION ALL

    SELECT cli_id,dt_open,0
    FROM special_days

),

event_agg AS (

    SELECT
        cli_id,
        event_date,
        SUM(delta) AS delta

    FROM events

    GROUP BY cli_id,event_date

),

timeline AS (

    SELECT *,

        SUM(delta) OVER (
            PARTITION BY cli_id
            ORDER BY event_date
            ROWS UNBOUNDED PRECEDING
        ) AS balance

    FROM event_agg

),

peaks AS (

    SELECT *,

        MAX(
            CASE WHEN event_date < @OpenFrom
                 THEN balance END
        ) OVER (
            PARTITION BY cli_id
        ) AS prev_month_peak,

        MAX(
            CASE WHEN event_date >= @OpenFrom
                 THEN balance END
        ) OVER (
            PARTITION BY cli_id
            ORDER BY event_date

            ROWS BETWEEN UNBOUNDED PRECEDING
                     AND 1 PRECEDING

        ) AS current_month_peak_before

    FROM timeline

),

day_budget AS (

    SELECT
        d.cli_id,
        d.dt_open,
        d.total_open_amount,

        CASE

            WHEN d.total_open_amount <= 0
                THEN 0

            WHEN ISNULL(p.balance,0)
                 <= m.comparison_peak
                THEN 0

            WHEN ISNULL(p.balance,0) - m.comparison_peak
                 >= d.total_open_amount
                THEN d.total_open_amount

            ELSE ISNULL(p.balance,0) - m.comparison_peak

        END AS new_money_budget

    FROM special_days d

    LEFT JOIN peaks p

        ON p.cli_id = d.cli_id
       AND p.event_date = d.dt_open

    CROSS APPLY (

        SELECT MAX(v.balance) AS comparison_peak

        FROM (VALUES
            (ISNULL(p.prev_month_peak,0)),
            (ISNULL(p.current_month_peak_before,0))
        ) v(balance)

    ) m

),

allocation AS (

    SELECT
        s.con_id,
        s.cli_id,
        s.dt_open,

        CASE

            WHEN s.open_amount <= 0
              OR d.total_open_amount <= 0
                THEN 0

            WHEN d.new_money_budget
                 >= d.total_open_amount - 0.01
                THEN 2

            WHEN d.new_money_budget > 0
                THEN 1

            ELSE 0

        END AS new_money_status,

        CAST(

            CASE
                WHEN d.total_open_amount > 0

                    THEN d.new_money_budget
                         / NULLIF(d.total_open_amount,0)

                ELSE 0

            END

        AS decimal(18,12)) AS new_money_share

    FROM special_open s

    INNER JOIN day_budget d

        ON d.cli_id = s.cli_id
       AND d.dt_open = s.dt_open

)


/* 3. Классификация вкладов */

SELECT
    b.*,

    ISNULL(a.new_money_share,0) AS new_money_share,

    ISNULL(a.new_money_status,0) AS new_money_status,

    CASE

        /* Авансовые вклады */

        WHEN b.is_advance = 1
            THEN N'08. Остальные вклады'


        /* Финуслуги - новые клиенты */

        WHEN b.is_fu = 1
         AND b.cli_id IS NOT NULL
         AND p.cli_id IS NULL

            THEN N'07. ФУ - новые клиенты'


        /* Остальные маркетплейсы и активный процент */

        WHEN b.is_mp = 1
          OR b.prod_name_res = N'Активный процент'

            THEN N'08. Остальные вклады'


        /* 15% - новые клиенты */

        WHEN b.special_2m = 1
         AND b.cli_id IS NOT NULL
         AND p.cli_id IS NULL

            THEN N'03. 15% - новые клиенты'


        /* 15% - полностью новые деньги */

        WHEN b.special_2m = 1
         AND a.new_money_status = 2

            THEN N'04. 15% - полностью новые деньги'


        /* 15% - частично новые деньги */

        WHEN b.special_2m = 1
         AND a.new_money_status = 1

            THEN N'05. 15% - частично новые деньги'


        /* 15% - удержание */

        WHEN b.special_2m = 1

            THEN N'06. 15% - удержание'


        /* Обычное удержание */

        WHEN b.is_retention = 1

            THEN N'08. Остальные вклады'


        /* Новые клиенты без промо 15% */

        WHEN b.is_nov = 1
         AND b.dict_match = 1
         AND b.is_pns_mpl = 0

            THEN N'01. Новые клиенты без промо 15%'


        /* Новые деньги без промо 15% */

        WHEN b.is_nd = 1
         AND b.dict_match = 1
         AND b.is_pns_mpl = 0

            THEN N'02. Новые деньги без промо 15%'


        ELSE N'08. Остальные вклады'

    END AS category

INTO #nov_result

FROM #nov_base b

LEFT JOIN #nov_prior p
    ON p.cli_id = b.cli_id

LEFT JOIN allocation a

    ON a.con_id = b.con_id
   AND a.cli_id = b.cli_id
   AND a.dt_open = b.dt_open

OPTION (MAXDOP 1, RECOMPILE);


/* РЕЗУЛЬТАТ 2 */

SELECT

    ISNULL(category,N'Итого') AS category,


    /* Полный объем вкладов */

    CAST(
        SUM(out_rub)/1e9
        AS decimal(18,4)
    ) AS volume_bln,


    /* Объем новых денег действующих клиентов */

    CAST(SUM(

        CASE

            WHEN category IN (
                N'02. Новые деньги без промо 15%',
                N'04. 15% - полностью новые деньги'
            )
                THEN out_rub

            WHEN category =
                N'05. 15% - частично новые деньги'

                THEN out_rub * new_money_share

            ELSE 0

        END

    )/1e9 AS decimal(18,4))
        AS new_money_bln,


    /* Старые деньги внутри частично новых */

    CAST(SUM(

        CASE

            WHEN category =
                N'05. 15% - частично новые деньги'

                THEN out_rub * (1 - new_money_share)

            ELSE 0

        END

    )/1e9 AS decimal(18,4))
        AS old_money_in_partial_bln,


    /* Формальная надбавка НОВ */

    CAST(SUM(

        CASE
            WHEN is_nov = 1
                THEN out_rub
            ELSE 0
        END

    )/1e9 AS decimal(18,4))
        AS nov_bln,


    /* Формальные надбавки НДМ и НДП */

    CAST(SUM(

        CASE
            WHEN is_nov = 0 AND is_nd = 1
                THEN out_rub
            ELSE 0
        END

    )/1e9 AS decimal(18,4))
        AS ndm_ndp_bln,


    /* Отсутствие НОВ, НДМ и НДП */

    CAST(SUM(

        CASE
            WHEN is_nov = 0 AND is_nd = 0
                THEN out_rub
            ELSE 0
        END

    )/1e9 AS decimal(18,4))
        AS without_nov_nd_bln,


    /* Наличие формальных надбавок удержания */

    CAST(SUM(

        CASE
            WHEN is_retention = 1
                THEN out_rub
            ELSE 0
        END

    )/1e9 AS decimal(18,4))
        AS retention_flag_bln,


    COUNT(DISTINCT con_id) AS contracts_count,

    COUNT(DISTINCT cli_id) AS clients_count,

    SUM(out_rub * rate_con)
        / NULLIF(SUM(out_rub),0) AS avg_rate

FROM #nov_result

GROUP BY GROUPING SETS (
    (category),
    ()
)

ORDER BY GROUPING(category), category;
