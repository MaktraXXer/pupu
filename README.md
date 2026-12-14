USE [ALM_TEST];
GO

SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRAN;

    IF OBJECT_ID(
        N'[alm_history].[liquidity_rates_v2_bcp_14.12.26]',
        N'U'
    ) IS NOT NULL
        THROW 50001, N'Резервная таблица уже существует.', 1;

    DECLARE @SourceCount BIGINT;

    SELECT @SourceCount = COUNT_BIG(*)
    FROM [alm_history].[liquidity_rates_v2]
    WITH (TABLOCKX, HOLDLOCK);

    SELECT
        [id],
        [dt_from],
        [dt_to],
        [term],
        [cur],
        [IS_PDR],
        [IS_FINANCE_LCR],
        [value],
        [load_dt]
    INTO [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    FROM [alm_history].[liquidity_rates_v2];

    ALTER TABLE [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    ADD CONSTRAINT [PK_liquidity_rates_v2_bcp_20261214]
        PRIMARY KEY CLUSTERED ([id]);

    ALTER TABLE [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    ADD CONSTRAINT [DF_liquidity_rates_v2_bcp_20261214_dt_to]
        DEFAULT ('4444-01-01') FOR [dt_to];

    ALTER TABLE [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    ADD CONSTRAINT [DF_liquidity_rates_v2_bcp_20261214_load_dt]
        DEFAULT (GETDATE()) FOR [load_dt];

    IF @SourceCount <> (
        SELECT COUNT_BIG(*)
        FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    )
        THROW 50002, N'Количество записей не совпадает.', 1;

    COMMIT TRAN;

    SELECT
        @SourceCount AS SourceRows,
        COUNT_BIG(*) AS BackupRows
    FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26];

END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRAN;

    THROW;
END CATCH;



--------

USE [ALM_TEST];
GO

SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRAN;

    IF OBJECT_ID(
        N'[alm_history].[liquidity_rates_v2_bcp_14.12.26]',
        N'U'
    ) IS NULL
        THROW 50003, N'Резервная таблица не найдена.', 1;

    DECLARE @OriginalCount BIGINT;
    DECLARE @BackupCount BIGINT;

    SELECT @OriginalCount = COUNT_BIG(*)
    FROM [alm_history].[liquidity_rates_v2]
    WITH (TABLOCKX, HOLDLOCK);

    IF COL_LENGTH(
        'alm_history.liquidity_rates_v2',
        'IS_FLOATRATE'
    ) IS NOT NULL
        THROW 50004, N'Поле IS_FLOATRATE уже существует.', 1;

    SELECT @BackupCount = COUNT_BIG(*)
    FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    WITH (TABLOCK, HOLDLOCK);

    IF @OriginalCount <> @BackupCount
        THROW 50005, N'Количество записей отличается от резервной копии.', 1;

    IF EXISTS (
        SELECT
            id, dt_from, dt_to, term, cur,
            IS_PDR, IS_FINANCE_LCR, value, load_dt
        FROM [alm_history].[liquidity_rates_v2]

        EXCEPT

        SELECT
            id, dt_from, dt_to, term, cur,
            IS_PDR, IS_FINANCE_LCR, value, load_dt
        FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    )
        THROW 50006, N'Содержимое таблицы отличается от резервной копии.', 1;

    IF EXISTS (
        SELECT 1
        FROM [alm_history].[liquidity_rates_v2]
        GROUP BY
            dt_from,
            term,
            cur,
            IS_PDR,
            IS_FINANCE_LCR
        HAVING COUNT_BIG(*) > 1
    )
        THROW 50007, N'В исходной таблице обнаружены дубликаты.', 1;

    ALTER TABLE [alm_history].[liquidity_rates_v2]
        ADD [IS_FLOATRATE] INT NULL;

    EXEC sys.sp_executesql N'

        UPDATE [alm_history].[liquidity_rates_v2]
        SET [IS_FLOATRATE] = 0;

        ALTER TABLE [alm_history].[liquidity_rates_v2]
            ALTER COLUMN [IS_FLOATRATE] INT NOT NULL;

        INSERT INTO [alm_history].[liquidity_rates_v2] (
            dt_from,
            dt_to,
            term,
            cur,
            IS_PDR,
            IS_FINANCE_LCR,
            IS_FLOATRATE,
            value,
            load_dt
        )
        SELECT
            dt_from,
            dt_to,
            term,
            cur,
            IS_PDR,
            IS_FINANCE_LCR,
            1,
            value,
            load_dt
        FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26];

        ALTER TABLE [alm_history].[liquidity_rates_v2]
        ADD CONSTRAINT [CK_liquidity_rates_v2_IS_FLOATRATE]
            CHECK (IS_FLOATRATE IN (0, 1));

        CREATE UNIQUE NONCLUSTERED INDEX
            [UX_liquidity_rates_v2_key]
        ON [alm_history].[liquidity_rates_v2] (
            cur,
            term,
            IS_PDR,
            IS_FINANCE_LCR,
            IS_FLOATRATE,
            dt_from
        );

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
        ) <> @OriginalCount * 2
            THROW 50008, N''Общее количество записей не удвоилось.'', 1;

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 0
        ) <> @OriginalCount
            THROW 50009, N''Некорректное количество FIX-записей.'', 1;

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 1
        ) <> @OriginalCount
            THROW 50010, N''Некорректное количество FLOAT-записей.'', 1;

        IF EXISTS (
            SELECT
                id, dt_from, dt_to, term, cur,
                IS_PDR, IS_FINANCE_LCR, value, load_dt
            FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]

            EXCEPT

            SELECT
                id, dt_from, dt_to, term, cur,
                IS_PDR, IS_FINANCE_LCR, value, load_dt
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 0
        )
            THROW 50011, N''Нарушена исходная история FIX.'', 1;

        IF EXISTS (
            SELECT
                dt_from, dt_to, term, cur,
                IS_PDR, IS_FINANCE_LCR, value, load_dt
            FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]

            EXCEPT

            SELECT
                dt_from, dt_to, term, cur,
                IS_PDR, IS_FINANCE_LCR, value, load_dt
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 1
        )
            THROW 50012, N''Нарушена исходная история FLOAT.'', 1;

    ',
    N'@OriginalCount BIGINT',
    @OriginalCount = @OriginalCount;

    COMMIT TRAN;

    EXEC sys.sp_executesql N'
        SELECT
            IS_FLOATRATE,
            COUNT_BIG(*) AS RowCount
        FROM [alm_history].[liquidity_rates_v2]
        GROUP BY IS_FLOATRATE
        ORDER BY IS_FLOATRATE;
    ';

END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRAN;

    THROW;
END CATCH;

SELECT
    cur,
    IS_FLOATRATE,
    COUNT_BIG(*) AS RowCount,
    MIN(dt_from) AS MinDate,
    MAX(dt_from) AS MaxDate
FROM ALM_TEST.alm_history.liquidity_rates_v2
GROUP BY cur, IS_FLOATRATE
ORDER BY cur, IS_FLOATRATE;
