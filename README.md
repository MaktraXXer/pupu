USE ALM_TEST;
SET NOCOUNT ON;
SET XACT_ABORT ON;
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;

IF @@TRANCOUNT <> 0
    THROW 50001, N'Сначала завершите открытую транзакцию.', 1;

DECLARE @defs TABLE (
    id int PRIMARY KEY,
    definition nvarchar(max)
);

INSERT INTO @defs
VALUES
(
    1,
    OBJECT_DEFINITION(OBJECT_ID(
        N'reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ'))
),
(
    2,
    OBJECT_DEFINITION(OBJECT_ID(
        N'reports.fn_NewAttractionVolumes_forDimaPRIVATE_Weekly_PQ'))
);

IF EXISTS (
    SELECT 1 FROM @defs WHERE definition IS NULL
)
    THROW 50002, N'Не удалось получить определения функций.', 1;

IF EXISTS (
    SELECT 1 FROM @defs
    WHERE definition LIKE N'%Авансовый вклад%'
)
    THROW 50003, N'Категория уже присутствует в одной из функций.', 1;

DECLARE @flag nvarchar(max) = N'
    CASE
        WHEN v.PROD_ID = 347
          OR v.PROD_NAME_res = N''Российский Капитал VIP''
        THEN 1 ELSE 0
    END AS is_advance';

DECLARE @patch TABLE (
    id int IDENTITY(1,1) PRIMARY KEY,
    fn_id int,
    old_text nvarchar(500),
    new_text nvarchar(max),
    expected_count int
);

INSERT INTO @patch
VALUES

(1,
 N'is_mp int NULL,',
 N'is_mp int NULL, is_advance int NULL,',
 1),

(1,
 N'END AS is_mp',
 N'END AS is_mp, ' + @flag,
 1),

(1,
 N'WHEN m.is_mp = 1',
 N'WHEN m.is_advance = 1 THEN N''Авансовый вклад''
   WHEN m.is_mp = 1',
 1),

(2,
 N'is_float int,',
 N'is_float int, is_advance int,',
 1),

(2,
 N'CAST(v.dt_open AS date) AS dt_open,',
 N'CAST(v.dt_open AS date) AS dt_open, ' + @flag + N',',
 1),

(2,
 N's.is_float,',
 N's.is_float, s.is_advance,',
 1),

(2,
 N'WHEN j.is_float = 1',
 N'WHEN j.is_advance = 1 THEN N''Авансовый вклад''
   WHEN j.is_float = 1',
 1);


DECLARE @f int = 1;
DECLARE @raw nvarchar(50);
DECLARE @ref nvarchar(50);
DECLARE @verify nvarchar(max);

WHILE @f <= 2
BEGIN

    SET @raw = CASE WHEN @f = 1
                   THEN N'@W3_Raw' ELSE N'@PR_Raw' END;

    SET @ref = CASE WHEN @f = 1
                   THEN N'@W3_Reference' ELSE N'@PR_Reference' END;

    SET @verify =
        N' WHERE Segment = N''Итого''
           OR NOT EXISTS (
               SELECT 1 FROM ' + @raw + N'
               WHERE Segment = N''Авансовый вклад''
           )';

    INSERT INTO @patch
    VALUES
    (
        @f,
        N'SELECT * FROM ' + @raw,
        N'SELECT * FROM ' + @raw + @verify,
        2
    ),
    (
        @f,
        N'SELECT * FROM ' + @ref,
        N'SELECT * FROM ' + @ref + @verify,
        2
    );

    SET @f += 1;

END;


DECLARE @i int = 1;
DECLARE @last int = (SELECT MAX(id) FROM @patch);
DECLARE @sql nvarchar(max);
DECLARE @old nvarchar(500);
DECLARE @new nvarchar(max);
DECLARE @expected int;
DECLARE @actual int;
DECLARE @msg nvarchar(2048);

WHILE @i <= @last
BEGIN

    SELECT
        @f = fn_id,
        @old = old_text,
        @new = new_text,
        @expected = expected_count
    FROM @patch
    WHERE id = @i;

    SELECT @sql = definition
    FROM @defs
    WHERE id = @f;

    SET @actual = (
        DATALENGTH(@sql)
        - DATALENGTH(REPLACE(@sql, @old, N''))
    ) / DATALENGTH(@old);

    IF @actual <> @expected
    BEGIN
        SET @msg = CONCAT(
            N'Структура функции отличается. ',
            CASE WHEN @f = 1 THEN N'MASS' ELSE N'PRIVATE' END,
            N'. Блок: ', @old
        );

        THROW 50004, @msg, 1;
    END;

    UPDATE @defs
    SET definition = REPLACE(@sql, @old, @new)
    WHERE id = @f;

    SET @i += 1;

END;


DECLARE @pos int;
DECLARE @prefix nvarchar(100);

BEGIN TRY

    BEGIN TRAN;

    SET @f = 1;

    WHILE @f <= 2
    BEGIN

        SELECT @sql = definition
        FROM @defs
        WHERE id = @f;

        SET @pos = CHARINDEX(
            N'FUNCTION',
            @sql COLLATE Latin1_General_100_CI_AS
        );

        IF @pos = 0
            THROW 50005, N'Заголовок FUNCTION не найден.', 1;

        SET @prefix = LTRIM(RTRIM(
            REPLACE(REPLACE(REPLACE(
                LEFT(@sql,@pos-1),
                CHAR(13),N' '),
                CHAR(10),N' '),
                CHAR(9),N' ')
        ));

        WHILE CHARINDEX(N'  ',@prefix) > 0
            SET @prefix = REPLACE(@prefix,N'  ',N' ');

        IF UPPER(@prefix) NOT IN (
            N'CREATE', N'ALTER', N'CREATE OR ALTER'
        )
            THROW 50006, N'Неизвестный заголовок функции.', 1;

        SET @sql = N'ALTER '
                 + SUBSTRING(@sql,@pos,LEN(@sql));

        EXEC sys.sp_executesql @sql;

        SET @f += 1;

    END;

    COMMIT TRAN;

    SELECT N'Обе функции успешно обновлены' AS result;

END TRY
BEGIN CATCH

    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;

END CATCH;
