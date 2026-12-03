USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @dt date;

IF OBJECT_ID('tempdb..#nov26_bal') IS NULL
BEGIN
    CREATE TABLE #nov26_bal (
        dt_rep date NOT NULL,
        cli_id bigint NOT NULL,

        td decimal(28,2),
        ns decimal(28,2),
        dvs decimal(28,2),

        ns_mass decimal(28,2),

        td_due_dec decimal(28,2),
        td_due_later decimal(28,2),

        has_private int,

        PRIMARY KEY CLUSTERED (dt_rep, cli_id)
    );

    CREATE TABLE #nov26_bal_done (
        dt_rep date PRIMARY KEY
    );
END;

SELECT @dt = MIN(CAST(v.dt AS date))
FROM (VALUES ('20261031'), ('20261201')) v(dt)
WHERE NOT EXISTS (
    SELECT 1
    FROM #nov26_bal_done d
    WHERE d.dt_rep = CAST(v.dt AS date)
);

IF @dt IS NOT NULL
BEGIN

    DELETE FROM #nov26_bal WHERE dt_rep = @dt;

    ;WITH src AS (
        SELECT
            t.cli_id,
            t.section_name,
            t.dt_close_plan,
            CAST(t.out_rub AS decimal(28,2)) AS amt,

            CASE
                WHEN t.TSegmentName = N'ДЧБО'
                  OR t.PROD_NAME_res IN (
                      N'Классический',
                      N'Привилегия',
                      N'Достояние',
                      N'Достояние без опций',
                      N'Достояние с пополнением и снятием',
                      N'Достояние (перем.ст.) без опций',
                      N'Достояние (перем.ст.) с пополнением и снятием'
                  )
                THEN 1 ELSE 0
            END AS is_private

        FROM ALM.ALM.vw_balance_rest_all t

        WHERE t.dt_rep = @dt
          AND t.cli_id IS NOT NULL
          AND t.section_name IN (
              N'Срочные',
              N'Накопительный счёт',
              N'До востребования'
          )
          AND t.block_name = N'Привлечение ФЛ'
          AND t.acc_role = 'LIAB'
          AND t.od_flag = 1
          AND t.cur = '810'
          AND t.out_rub > 0
    )

    INSERT INTO #nov26_bal

    SELECT
        @dt,
        cli_id,

        SUM(CASE WHEN section_name = N'Срочные'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Накопительный счёт'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'До востребования'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Накопительный счёт'
                  AND is_private = 0
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Срочные'
                  AND @dt = '20261201'
                  AND dt_close_plan >= '20261202'
                  AND dt_close_plan < '20270101'
                 THEN amt ELSE 0 END),

        SUM(CASE WHEN section_name = N'Срочные'
                  AND @dt = '20261201'
                  AND dt_close_plan >= '20270101'
                 THEN amt ELSE 0 END),

        MAX(is_private)

    FROM src

    GROUP BY cli_id

    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (
        SELECT 1 FROM #nov26_bal WHERE dt_rep = @dt
    )
        THROW 50001, 'Balance snapshot not found', 1;

    INSERT INTO #nov26_bal_done VALUES (@dt);

END;

SELECT
    dt_rep,
    COUNT_BIG(*) AS clients_count,
    SUM(td)/1e9 AS td,
    SUM(ns)/1e9 AS ns,
    SUM(dvs)/1e9 AS dvs,
    SUM(ns_mass)/1e9 AS ns_mass
FROM #nov26_bal
GROUP BY dt_rep
ORDER BY dt_rep
OPTION (MAXDOP 1);



----------

IF (SELECT COUNT(*) FROM #nov26_bal_done) <> 2
    THROW 50001, 'Balances not completed', 1;

DROP TABLE IF EXISTS #nov26_clients;

;WITH b AS (
    SELECT
        cli_id,

        MAX(CASE WHEN dt_rep = '20261031'
                 THEN td ELSE 0 END) AS td_start,

        MAX(CASE WHEN dt_rep = '20261201'
                 THEN td ELSE 0 END) AS td_end,

        MAX(CASE WHEN dt_rep = '20261031'
                 THEN ns ELSE 0 END) AS ns_start,

        MAX(CASE WHEN dt_rep = '20261201'
                 THEN ns ELSE 0 END) AS ns_end,

        MAX(CASE WHEN dt_rep = '20261031'
                 THEN dvs ELSE 0 END) AS dvs_start,

        MAX(CASE WHEN dt_rep = '20261201'
                 THEN dvs ELSE 0 END) AS dvs_end,

        MAX(CASE WHEN dt_rep = '20261031'
                 THEN ns_mass ELSE 0 END) AS ns_mass_start,

        MAX(CASE WHEN dt_rep = '20261201'
                 THEN ns_mass ELSE 0 END) AS ns_mass_end,

        MAX(td_due_dec) AS td_due_dec,
        MAX(td_due_later) AS td_due_later,

        MAX(has_private) AS has_private

    FROM #nov26_bal

    GROUP BY cli_id
)

SELECT
    *,

    CASE
        WHEN ns_start > 0 AND ns_end > 0
            THEN N'01. НС на обе даты'

        WHEN ns_start > 0 AND ns_end = 0
            THEN N'02. Обнулили НС'

        ELSE N'03. НС только на 01.12'
    END AS ns_cohort,

    CASE WHEN ns_end > 0
         THEN 1 ELSE 0 END AS current_ns_flag

INTO #nov26_clients

FROM b

WHERE ns_start > 0 OR ns_end > 0

OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_nov26_clients
    ON #nov26_clients (cli_id);


/* Контроль клиентской базы */

SELECT
    ns_cohort,
    has_private,

    COUNT_BIG(*) AS clients_count,

    SUM(ns_start)/1e9 AS ns_start,
    SUM(ns_end)/1e9 AS ns_end,

    SUM(ns_end - ns_start)/1e9 AS ns_delta,

    SUM(td_due_dec)/1e9 AS td_due_dec

FROM #nov26_clients

GROUP BY ns_cohort, has_private

ORDER BY ns_cohort, has_private

OPTION (MAXDOP 1);
------------



USE ALM_TEST;
SET NOCOUNT ON;

DECLARE @DateFrom date = '20261101';
DECLARE @DateTo date = '20261201';

DECLARE @DaysPerRun int = 2;
DECLARE @MaxRunSeconds int = 420;
DECLARE @RunStart datetime2 = SYSDATETIME();

DECLARE @dt date;
DECLARE @Done int = 0;
DECLARE @Msg nvarchar(200);

IF OBJECT_ID('tempdb..#nov26_clients') IS NULL
    THROW 50001, 'Client registry not found', 1;

IF OBJECT_ID('tempdb..#nov26_pay') IS NULL
BEGIN

    CREATE TABLE #nov26_pay (
        dt_rep date,
        cli_id bigint,

        bank_group nvarchar(50),
        bank_name_main nvarchar(512),

        transaction_type nvarchar(128),
        operation_type nvarchar(128),

        is_self int,
        target_flag int,
        legacy_perimeter int,

        source_rows bigint,
        count_in bigint,
        count_out bigint,

        amount_in decimal(28,2),
        amount_out decimal(28,2),

        in_sr decimal(28,2),
        out_sr decimal(28,2),

        in_ns decimal(28,2),
        out_ns decimal(28,2),

        in_dvs decimal(28,2),
        out_dvs decimal(28,2),

        in_offset decimal(28,2),
        out_offset decimal(28,2),

        net_other decimal(28,2),
        net_unknown decimal(28,2)
    );

    CREATE CLUSTERED INDEX IX_nov26_pay
        ON #nov26_pay (dt_rep, cli_id);

    CREATE TABLE #nov26_pay_done (
        dt_rep date PRIMARY KEY
    );

END;

SELECT @dt = ISNULL(DATEADD(day,1,MAX(dt_rep)),@DateFrom)
FROM #nov26_pay_done;

WHILE @dt <= @DateTo AND @Done < @DaysPerRun
BEGIN

    IF DATEDIFF(second,@RunStart,SYSDATETIME()) >= @MaxRunSeconds
        BREAK;

    SET @Msg = CONCAT(N'Платежи: ',CONVERT(varchar(10),@dt,120));
    RAISERROR(N'%s',0,1,@Msg) WITH NOWAIT;

    DELETE FROM #nov26_pay WHERE dt_rep = @dt;

    ;WITH base AS (

        SELECT
            p.cli_id,

            CASE
                WHEN p.transaction_type = N'Наличные'
                    THEN N'Наличные'

                WHEN p.bank_name_main = N'ПАО Сбербанк'
                    THEN N'Сбербанк'

                WHEN p.bank_name_main = N'Банк ВТБ (ПАО)'
                    THEN N'ВТБ'

                WHEN p.bank_name_main IN (
                    N'АО "ТБанк"', N'АО "Т-Банк"'
                )
                    THEN N'Т-Банк'

                WHEN p.bank_name_main = N'АО "АЛЬФА-БАНК"'
                    THEN N'Альфа'

                WHEN p.bank_name_main = N'Банк ГПБ (АО)'
                    THEN N'ГПБ'

                WHEN p.bank_name_main IN (
                    N'ПАО "Банк ПСБ"',
                    N'ПАО "Промсвязьбанк"'
                )
                    THEN N'ПСБ'

                WHEN p.bank_name_main = N'АО "Яндекс Банк"'
                    THEN N'Яндекс'

                WHEN p.bank_name_main = N'ООО "ОЗОН Банк"'
                    THEN N'Озон'

                WHEN p.bank_name_main = N'АО "Райффайзенбанк"'
                    THEN N'Райффайзен'

                WHEN p.bank_name_main = N'ПАО "МТС-Банк"'
                    THEN N'МТС'

                WHEN p.bank_name_main = N'КБ "ЛОКО-Банк" (АО)'
                    THEN N'Локо'

                WHEN p.bank_name_main = N'ООО "ВБ Банк"'
                    THEN N'ВБ'

                WHEN p.bank_name_main = N'ПАО "Совкомбанк"'
                    THEN N'Совкомбанк'

                WHEN p.bank_name_main = N'ПАО "МОСКОВСКИЙ КРЕДИТНЫЙ БАНК"'
                    THEN N'МКБ'

                WHEN p.bank_name_main = N'АО "ОТП Банк"'
                    THEN N'ОТП'

                ELSE N'Остальные банки'
            END AS bank_group,

            ISNULL(
                CONVERT(nvarchar(512),p.bank_name_main),
                N'Банк не определен'
            ) AS bank_name_main,

            ISNULL(CONVERT(nvarchar(128),p.transaction_type),
                   N'Не определено') AS transaction_type,

            ISNULL(CONVERT(nvarchar(128),p.direction_type),
                   N'Не определено') AS operation_type,

            CASE
                WHEN p.direction_type = N'Переводы себе'
                 AND ISNULL(p.transaction_type,'') <> N'Наличные'
                THEN 1 ELSE 0
            END AS is_self,

            p.[целевая категория] AS target_flag,

            CASE WHEN p.spec_cat NOT IN ('BR','SR','FU')
                 THEN 1 ELSE 0 END AS legacy_perimeter,

            ISNULL(p.count_in,0) AS count_in,
            ISNULL(p.count_out,0) AS count_out,

            ISNULL(p.amount_in,0) AS amount_in,
            ISNULL(p.amount_out,0) AS amount_out,

            ISNULL(p.[Распознано_СР],0) AS sr,
            ISNULL(p.[Распознано_НС],0) AS ns,
            ISNULL(p.[Распознано_ДВС],0) AS dvs,

            ISNULL(p.[Взаимозачет],0) AS offset_amt,

            ISNULL(p.[Распознано_АК],0)
            + ISNULL(p.[Распознано_ЭС],0)
            + ISNULL(p.[Распознано_КР],0) AS other_amt,

            ISNULL(p.[Нераспознано],0) AS unknown_amt

        FROM ALM.ehd.VW_transfers_FL_det p

        JOIN #nov26_clients c
            ON c.cli_id = p.cli_id

        WHERE p.dt_rep = @dt
          AND ISNULL(p.transaction_type,'') <> N'Внутренние переводы'
          AND ISNULL(p.direction_type,'') <> N'Ошибка'
          AND p.transit_max_id IS NULL
    )

    INSERT INTO #nov26_pay

    SELECT
        @dt,
        cli_id,
        bank_group,
        bank_name_main,
        transaction_type,
        operation_type,

        is_self,
        target_flag,
        legacy_perimeter,

        COUNT_BIG(*),
        SUM(CONVERT(bigint,count_in)),
        SUM(CONVERT(bigint,count_out)),

        SUM(amount_in),
        SUM(amount_out),

        SUM(CASE WHEN sr > 0 THEN sr ELSE 0 END),
        SUM(CASE WHEN sr < 0 THEN sr ELSE 0 END),

        SUM(CASE WHEN ns > 0 THEN ns ELSE 0 END),
        SUM(CASE WHEN ns < 0 THEN ns ELSE 0 END),

        SUM(CASE WHEN dvs > 0 THEN dvs ELSE 0 END),
        SUM(CASE WHEN dvs < 0 THEN dvs ELSE 0 END),

        SUM(CASE WHEN offset_amt > 0
                 THEN offset_amt ELSE 0 END),

        SUM(CASE WHEN offset_amt < 0
                 THEN offset_amt ELSE 0 END),

        SUM(other_amt),
        SUM(unknown_amt)

    FROM base

    GROUP BY
        cli_id,
        bank_group,
        bank_name_main,
        transaction_type,
        operation_type,
        is_self,
        target_flag,
        legacy_perimeter

    OPTION (MAXDOP 1, RECOMPILE);

    IF NOT EXISTS (
        SELECT 1 FROM #nov26_pay WHERE dt_rep = @dt
    )
        THROW 50002, 'Payment snapshot not found', 1;

    INSERT INTO #nov26_pay_done VALUES (@dt);

    SET @dt = DATEADD(day,1,@dt);
    SET @Done += 1;

END;

SELECT
    COUNT(*) AS days_done,
    31 AS days_total,
    MAX(dt_rep) AS last_date
FROM #nov26_pay_done;


--------

SET NOCOUNT ON;

IF (SELECT COUNT(*) FROM #nov26_pay_done) <> 31
    THROW 50001, 'Payments not completed', 1;

DROP TABLE IF EXISTS #nov26_client_bank;
DROP TABLE IF EXISTS #nov26_client_result;


/* Агрегаты по клиенту и банку */

SELECT
    cli_id,
    bank_group,

    SUM(amount_in) AS incoming,
    SUM(amount_out) AS outgoing,

    SUM(amount_in + amount_out) AS net_full,

    SUM(in_sr + out_sr) AS net_sr,
    SUM(in_ns + out_ns) AS net_ns,
    SUM(in_dvs + out_dvs) AS net_dvs,

    SUM(in_sr + out_sr + in_ns + out_ns
        + in_dvs + out_dvs) AS net_recognized,

    SUM(in_offset + out_offset) AS net_offset,

    SUM(net_other) AS net_other,
    SUM(net_unknown) AS net_unknown,

    SUM(count_in) AS count_in,
    SUM(count_out) AS count_out,

    SUM(CASE WHEN legacy_perimeter = 1
             THEN amount_in + amount_out ELSE 0 END)
        AS net_legacy,

    SUM(CASE WHEN is_self = 1
             THEN amount_out ELSE 0 END) AS self_out,

    SUM(CASE WHEN is_self = 1
             THEN amount_in + amount_out ELSE 0 END) AS self_net,

    SUM(CASE WHEN is_self = 1
              AND dt_rep < '20261129'
             THEN amount_in + amount_out ELSE 0 END)
        AS self_net_before,

    SUM(CASE WHEN is_self = 1
              AND dt_rep >= '20261129'
             THEN amount_in + amount_out ELSE 0 END)
        AS self_net_turn

INTO #nov26_client_bank

FROM #nov26_pay

GROUP BY cli_id, bank_group

OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_nov26_client_bank
    ON #nov26_client_bank (cli_id, bank_group);


/* Клиентские агрегаты и оттоки по банкам */

;WITH p AS (

    SELECT
        cli_id,

        SUM(incoming) AS incoming,
        SUM(outgoing) AS outgoing,

        SUM(net_full) AS net_full,

        SUM(net_sr) AS net_sr,
        SUM(net_ns) AS net_ns,
        SUM(net_dvs) AS net_dvs,

        SUM(net_recognized) AS net_recognized,
        SUM(net_offset) AS net_offset,

        SUM(net_other) AS net_other,
        SUM(net_unknown) AS net_unknown,

        SUM(net_legacy) AS net_legacy,

        SUM(count_in) AS count_in,
        SUM(count_out) AS count_out,

        SUM(self_out) AS self_out,
        SUM(self_net) AS self_net,

        SUM(self_net_before) AS self_net_before,
        SUM(self_net_turn) AS self_net_turn,

        MAX(CASE
            WHEN bank_group NOT IN (
                N'Остальные банки', N'Наличные'
            )
             AND self_net_before < 0
                THEN 1 ELSE 0
        END) AS competitor_before_flag,

        MAX(CASE
            WHEN bank_group NOT IN (
                N'Остальные банки', N'Наличные'
            )
             AND self_net_turn < 0
                THEN 1 ELSE 0
        END) AS competitor_turn_flag,

        /* Полные исходящие по банкам */

        SUM(CASE WHEN bank_group = N'Сбербанк'
                 THEN outgoing ELSE 0 END) AS out_sber,

        SUM(CASE WHEN bank_group = N'ВТБ'
                 THEN outgoing ELSE 0 END) AS out_vtb,

        SUM(CASE WHEN bank_group = N'Т-Банк'
                 THEN outgoing ELSE 0 END) AS out_tbank,

        SUM(CASE WHEN bank_group = N'Альфа'
                 THEN outgoing ELSE 0 END) AS out_alfa,

        SUM(CASE WHEN bank_group = N'ГПБ'
                 THEN outgoing ELSE 0 END) AS out_gpb,

        SUM(CASE WHEN bank_group = N'ПСБ'
                 THEN outgoing ELSE 0 END) AS out_psb,

        SUM(CASE WHEN bank_group = N'Яндекс'
                 THEN outgoing ELSE 0 END) AS out_yandex,

        SUM(CASE WHEN bank_group = N'Озон'
                 THEN outgoing ELSE 0 END) AS out_ozon,

        SUM(CASE WHEN bank_group = N'Райффайзен'
                 THEN outgoing ELSE 0 END) AS out_raiff,

        SUM(CASE WHEN bank_group = N'МТС'
                 THEN outgoing ELSE 0 END) AS out_mts,

        SUM(CASE WHEN bank_group = N'Локо'
                 THEN outgoing ELSE 0 END) AS out_loko,

        SUM(CASE WHEN bank_group = N'ВБ'
                 THEN outgoing ELSE 0 END) AS out_wb,

        SUM(CASE WHEN bank_group = N'Совкомбанк'
                 THEN outgoing ELSE 0 END) AS out_sovcom,

        SUM(CASE WHEN bank_group = N'МКБ'
                 THEN outgoing ELSE 0 END) AS out_mkb,

        SUM(CASE WHEN bank_group = N'ОТП'
                 THEN outgoing ELSE 0 END) AS out_otp,

        SUM(CASE WHEN bank_group = N'Наличные'
                 THEN outgoing ELSE 0 END) AS out_cash,

        SUM(CASE WHEN bank_group = N'Остальные банки'
                 THEN outgoing ELSE 0 END) AS out_other

    FROM #nov26_client_bank

    GROUP BY cli_id
),

/* Основной банк назначения:
   приоритет оттокам на переходе месяца */

ranked_bank AS (

    SELECT
        cli_id,
        bank_group,

        ROW_NUMBER() OVER (
            PARTITION BY cli_id
            ORDER BY
                CASE WHEN self_net_turn < 0
                     THEN 0 ELSE 1 END,

                CASE WHEN self_net_turn < 0
                     THEN self_net_turn
                     ELSE self_net_before END,

                bank_group
        ) AS rn

    FROM #nov26_client_bank

    WHERE bank_group NOT IN (
        N'Остальные банки',N'Наличные'
    )

      AND (self_net_turn < 0 OR self_net_before < 0)
)

SELECT
    c.*,

    /* Балансовые изменения */

    c.td_end - c.td_start AS delta_td,
    c.ns_end - c.ns_start AS delta_ns,
    c.dvs_end - c.dvs_start AS delta_dvs,

    c.td_start + c.ns_start + c.dvs_start
        AS balance_start,

    c.td_end + c.ns_end + c.dvs_end
        AS balance_end,

    d.delta_balance,

    /* Платежи */

    ISNULL(p.incoming,0) AS incoming,
    ISNULL(p.outgoing,0) AS outgoing,

    ISNULL(p.net_full,0) AS net_full,

    ISNULL(p.net_sr,0) AS net_sr,
    ISNULL(p.net_ns,0) AS net_ns,
    ISNULL(p.net_dvs,0) AS net_dvs,

    ISNULL(p.net_recognized,0) AS net_recognized,

    ISNULL(p.net_offset,0) AS net_offset,
    ISNULL(p.net_other,0) AS net_other,
    ISNULL(p.net_unknown,0) AS net_unknown,

    ISNULL(p.net_legacy,0) AS net_legacy,

    d.delta_balance
        - CAST(ISNULL(p.net_full,0) AS decimal(28,2))
        AS diff_balance_full,

    d.delta_balance
        - CAST(ISNULL(p.net_recognized,0) AS decimal(28,2))
        AS diff_balance_recognized,

    ISNULL(p.count_in,0) AS count_in,
    ISNULL(p.count_out,0) AS count_out,

    /* Переводы себе */

    ISNULL(p.self_out,0) AS self_out,
    ISNULL(p.self_net,0) AS self_net,

    ISNULL(p.self_net_before,0) AS self_net_before,
    ISNULL(p.self_net_turn,0) AS self_net_turn,

    ISNULL(p.competitor_before_flag,0) AS competitor_before_flag,
    ISNULL(p.competitor_turn_flag,0) AS competitor_turn_flag,

    CASE WHEN p.outgoing < 0
         THEN 1 ELSE 0 END AS has_outgoing,

    CASE WHEN p.self_out < 0
         THEN 1 ELSE 0 END AS has_self_out,

    CASE

        WHEN p.competitor_before_flag = 1
         AND p.competitor_turn_flag = 1
            THEN N'01. Отток и ранее, и на переходе месяца'

        WHEN p.competitor_turn_flag = 1
            THEN N'02. Отток на переходе месяца'

        WHEN p.competitor_before_flag = 1
            THEN N'03. Отток только ранее'

        WHEN p.self_out < 0
            THEN N'04. Прочие переводы себе'

        ELSE N'05. Без исходящих переводов себе'

    END AS activity_group,

    ISNULL(r.bank_group,N'Не выделен') AS main_bank,

    /* Исходящие по банкам */

    ISNULL(p.out_sber,0) AS out_sber,
    ISNULL(p.out_vtb,0) AS out_vtb,
    ISNULL(p.out_tbank,0) AS out_tbank,
    ISNULL(p.out_alfa,0) AS out_alfa,
    ISNULL(p.out_gpb,0) AS out_gpb,
    ISNULL(p.out_psb,0) AS out_psb,

    ISNULL(p.out_yandex,0) AS out_yandex,
    ISNULL(p.out_ozon,0) AS out_ozon,
    ISNULL(p.out_raiff,0) AS out_raiff,
    ISNULL(p.out_mts,0) AS out_mts,
    ISNULL(p.out_loko,0) AS out_loko,
    ISNULL(p.out_wb,0) AS out_wb,
    ISNULL(p.out_sovcom,0) AS out_sovcom,
    ISNULL(p.out_mkb,0) AS out_mkb,
    ISNULL(p.out_otp,0) AS out_otp,

    ISNULL(p.out_cash,0) AS out_cash,
    ISNULL(p.out_other,0) AS out_other,

    /* Потенциал оттока */

    c.ns_end + c.td_due_dec AS potential_outflow,

    c.ns_end + c.dvs_end + c.td_due_dec
        AS potential_with_dvs

INTO #nov26_client_result

FROM #nov26_clients c

LEFT JOIN p
    ON p.cli_id = c.cli_id

LEFT JOIN ranked_bank r
    ON r.cli_id = c.cli_id
   AND r.rn = 1

CROSS APPLY (
    VALUES (
        c.td_end + c.ns_end + c.dvs_end
        - c.td_start - c.ns_start - c.dvs_start
    )
) d(delta_balance)

OPTION (MAXDOP 1, RECOMPILE);

CREATE UNIQUE CLUSTERED INDEX IX_nov26_client_result
    ON #nov26_client_result (cli_id);

    ------------
    
