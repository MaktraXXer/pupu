USE [ALM_TEST];
GO

SET XACT_ABORT ON;
SET NOCOUNT ON;
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;
SET ANSI_PADDING ON;
SET ANSI_WARNINGS ON;
SET ARITHABORT ON;
SET CONCAT_NULL_YIELDS_NULL ON;
SET NUMERIC_ROUNDABORT OFF;

BEGIN TRY
    BEGIN TRAN;

    DECLARE @ObjectId INT =
        OBJECT_ID(N'alm_history.liquidity_rates_v2');

    DECLARE @OriginalCount BIGINT;
    DECLARE @BackupCount BIGINT;
    DECLARE @SQL NVARCHAR(MAX);
    DECLARE @IndexId INT;
    DECLARE @LastIndexId INT = 0;

    /* 1. Проверка резервной копии */

    IF OBJECT_ID(
        N'[alm_history].[liquidity_rates_v2_bcp_14.12.26]',
        N'U'
    ) IS NULL
        THROW 50003, N'Резервная таблица не найдена.', 1;

    SELECT @OriginalCount = COUNT_BIG(*)
    FROM [alm_history].[liquidity_rates_v2]
    WITH (TABLOCKX, HOLDLOCK);

    SELECT @BackupCount = COUNT_BIG(*)
    FROM [alm_history].[liquidity_rates_v2_bcp_14.12.26]
    WITH (TABLOCK, HOLDLOCK);

    IF COL_LENGTH(
        'alm_history.liquidity_rates_v2',
        'IS_FLOATRATE'
    ) IS NOT NULL
        THROW 50004, N'Поле IS_FLOATRATE уже существует.', 1;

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
        THROW 50006, N'Содержимое отличается от резервной копии.', 1;


    /* 2. Поиск уникальных индексов без id */

    DECLARE @Indexes TABLE (
        index_id INT PRIMARY KEY,
        index_name SYSNAME
    );

    INSERT INTO @Indexes
    SELECT i.index_id, i.name
    FROM sys.indexes i
    WHERE i.object_id = @ObjectId
      AND i.is_unique = 1
      AND i.is_hypothetical = 0
      AND NOT EXISTS (
          SELECT 1
          FROM sys.index_columns ic
          JOIN sys.columns c
            ON c.object_id = ic.object_id
           AND c.column_id = ic.column_id
          WHERE ic.object_id = i.object_id
            AND ic.index_id = i.index_id
            AND ic.key_ordinal > 0
            AND c.name = 'id'
      );

    IF NOT EXISTS (
        SELECT 1
        FROM @Indexes
        WHERE index_name = 'UX_Liquidity_Rates_v2_key_from'
    )
        THROW 50007, N'Ожидаемый уникальный индекс не найден.', 1;


    /* 3. Проверка безопасности изменения индексов */

    IF EXISTS (
        SELECT 1
        FROM @Indexes x
        JOIN sys.indexes i
          ON i.object_id = @ObjectId
         AND i.index_id = x.index_id
        LEFT JOIN sys.data_spaces ds
          ON ds.data_space_id = i.data_space_id
        WHERE i.type <> 2
           OR i.is_unique_constraint = 1
           OR i.is_disabled = 1
           OR ISNULL(ds.type, '') <> 'FG'
           OR (i.has_filter = 1 AND i.filter_definition IS NULL)
           OR EXISTS (
               SELECT 1
               FROM sys.foreign_keys fk
               WHERE fk.referenced_object_id = @ObjectId
                 AND fk.key_index_id = i.index_id
           )
           OR EXISTS (
               SELECT 1
               FROM sys.index_columns ic
               JOIN sys.columns c
                 ON c.object_id = ic.object_id
                AND c.column_id = ic.column_id
               WHERE ic.object_id = @ObjectId
                 AND ic.index_id = i.index_id
                 AND ic.key_ordinal > 0
                 AND c.name NOT IN (
                     'dt_from', 'dt_to', 'term', 'cur',
                     'IS_PDR', 'IS_FINANCE_LCR'
                 )
           )
           OR 4 <> (
               SELECT COUNT(*)
               FROM sys.index_columns ic
               JOIN sys.columns c
                 ON c.object_id = ic.object_id
                AND c.column_id = ic.column_id
               WHERE ic.object_id = @ObjectId
                 AND ic.index_id = i.index_id
                 AND ic.key_ordinal > 0
                 AND c.name IN (
                     'term', 'cur', 'IS_PDR', 'IS_FINANCE_LCR'
                 )
           )
    )
    BEGIN
        SELECT * FROM @Indexes;

        THROW 50008, N'Обнаружен нестандартный уникальный индекс. Миграция остановлена.', 1;
    END;


    /* 4. Добавление нового признака */

    ALTER TABLE [alm_history].[liquidity_rates_v2]
        ADD [IS_FLOATRATE] INT NULL;

    EXEC sys.sp_executesql N'
        UPDATE [alm_history].[liquidity_rates_v2]
        SET IS_FLOATRATE = 0;

        ALTER TABLE [alm_history].[liquidity_rates_v2]
            ALTER COLUMN IS_FLOATRATE INT NOT NULL;

        ALTER TABLE [alm_history].[liquidity_rates_v2]
        ADD CONSTRAINT [CK_liquidity_rates_v2_IS_FLOATRATE]
            CHECK (IS_FLOATRATE IN (0, 1));
    ';


    /* 5. Расширение существующих уникальных индексов */

    WHILE 1 = 1
    BEGIN

        SELECT @IndexId = MIN(index_id)
        FROM @Indexes
        WHERE index_id > @LastIndexId;

        IF @IndexId IS NULL
            BREAK;

        SET @SQL = NULL;

        SELECT @SQL =
            N'CREATE UNIQUE NONCLUSTERED INDEX '
            + QUOTENAME(i.name)
            + N' ON [alm_history].[liquidity_rates_v2] ('

            + STUFF((
                SELECT
                    N',' + QUOTENAME(c.name)
                    + CASE
                        WHEN ic.is_descending_key = 1
                        THEN N' DESC'
                        ELSE N' ASC'
                      END
                FROM sys.index_columns ic
                JOIN sys.columns c
                  ON c.object_id = ic.object_id
                 AND c.column_id = ic.column_id
                WHERE ic.object_id = i.object_id
                  AND ic.index_id = i.index_id
                  AND ic.key_ordinal > 0
                ORDER BY ic.key_ordinal
                FOR XML PATH(''), TYPE
            ).value('.', 'NVARCHAR(MAX)'), 1, 1, N'')

            + N', [IS_FLOATRATE] ASC)'

            + ISNULL(
                N' INCLUDE (' + STUFF((
                    SELECT N',' + QUOTENAME(c.name)
                    FROM sys.index_columns ic
                    JOIN sys.columns c
                      ON c.object_id = ic.object_id
                     AND c.column_id = ic.column_id
                    WHERE ic.object_id = i.object_id
                      AND ic.index_id = i.index_id
                      AND ic.is_included_column = 1
                    ORDER BY ic.index_column_id
                    FOR XML PATH(''), TYPE
                ).value('.', 'NVARCHAR(MAX)'), 1, 1, N'')
                + N')',
                N''
            )

            + CASE
                WHEN i.has_filter = 1
                THEN N' WHERE ' + i.filter_definition
                ELSE N''
              END

            + N' WITH (DROP_EXISTING = ON'

            + N', PAD_INDEX = '
            + CASE WHEN i.is_padded = 1 THEN N'ON' ELSE N'OFF' END

            + N', IGNORE_DUP_KEY = '
            + CASE WHEN i.ignore_dup_key = 1 THEN N'ON' ELSE N'OFF' END

            + N', ALLOW_ROW_LOCKS = '
            + CASE WHEN i.allow_row_locks = 1 THEN N'ON' ELSE N'OFF' END

            + N', ALLOW_PAGE_LOCKS = '
            + CASE WHEN i.allow_page_locks = 1 THEN N'ON' ELSE N'OFF' END

            + N', STATISTICS_NORECOMPUTE = '
            + CASE WHEN s.no_recompute = 1 THEN N'ON' ELSE N'OFF' END

            + N', OPTIMIZE_FOR_SEQUENTIAL_KEY = '
            + CASE WHEN i.optimize_for_sequential_key = 1
                   THEN N'ON' ELSE N'OFF' END

            + CASE
                WHEN i.fill_factor > 0
                THEN N', FILLFACTOR = '
                     + CONVERT(NVARCHAR(3), i.fill_factor)
                ELSE N''
              END

            + N', DATA_COMPRESSION = '
            + p.data_compression_desc

            + N') ON ' + QUOTENAME(ds.name) + N';'

        FROM sys.indexes i

        JOIN sys.data_spaces ds
          ON ds.data_space_id = i.data_space_id

        JOIN sys.stats s
          ON s.object_id = i.object_id
         AND s.stats_id = i.index_id

        JOIN sys.partitions p
          ON p.object_id = i.object_id
         AND p.index_id = i.index_id
         AND p.partition_number = 1

        WHERE i.object_id = @ObjectId
          AND i.index_id = @IndexId;

        IF @SQL IS NULL
            THROW 50009, N'Не удалось сформировать определение индекса.', 1;

        PRINT @SQL;

        EXEC sys.sp_executesql @SQL;

        SET @LastIndexId = @IndexId;

    END;


    /* 6. Удвоение всей истории */

    EXEC sys.sp_executesql N'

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


        /* 7. Проверка количества записей */

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
        ) <> @OriginalCount * 2
            THROW 50010, N''Количество записей не удвоилось.'', 1;

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 0
        ) <> @OriginalCount
            THROW 50011, N''Некорректное количество FIX-записей.'', 1;

        IF (
            SELECT COUNT_BIG(*)
            FROM [alm_history].[liquidity_rates_v2]
            WHERE IS_FLOATRATE = 1
        ) <> @OriginalCount
            THROW 50012, N''Некорректное количество FLOAT-записей.'', 1;


        /* 8. Проверка отсутствия дубликатов */

        IF EXISTS (
            SELECT 1
            FROM [alm_history].[liquidity_rates_v2]
            GROUP BY
                dt_from, term, cur, IS_PDR,
                IS_FINANCE_LCR, IS_FLOATRATE
            HAVING COUNT_BIG(*) > 1
        )
            THROW 50013, N''Обнаружены дубликаты.'', 1;


        /* 9. Проверка сохранения исходной истории FIX */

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
            THROW 50014, N''Нарушена история FIX.'', 1;


        /* 10. Проверка сохранения исходной истории FLOAT */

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
            THROW 50015, N''Нарушена история FLOAT.'', 1;

    ',
    N'@OriginalCount BIGINT',
    @OriginalCount = @OriginalCount;

    COMMIT TRAN;

    PRINT N'Миграция успешно завершена.';

    EXEC sys.sp_executesql N'
        SELECT
            IS_FLOATRATE,
            COUNT_BIG(*) AS RecordsCount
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
    COUNT_BIG(*) AS RecordsCount
FROM ALM_TEST.alm_history.liquidity_rates_v2
GROUP BY cur, IS_FLOATRATE
ORDER BY cur, IS_FLOATRATE;
