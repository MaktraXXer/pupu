USE ALM_TEST;
SET NOCOUNT ON;
SET XACT_ABORT ON;
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;

IF @@TRANCOUNT <> 0
    THROW 50001, N'Обнаружена открытая транзакция.', 1;

DECLARE @defs TABLE (
    id int PRIMARY KEY,
    object_id int,
    original nvarchar(max),
    modified nvarchar(max)
);

INSERT INTO @defs (id, object_id)
VALUES
(1, OBJECT_ID(N'reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ')),
(2, OBJECT_ID(N'reports.fn_NewAttractionVolumes_forDimaPRIVATE_Weekly_PQ'));

UPDATE @defs
SET original = OBJECT_DEFINITION(object_id);

IF EXISTS (SELECT 1 FROM @defs WHERE original IS NULL)
    THROW 50002, N'Определение функции недоступно.', 1;

IF EXISTS (
    SELECT 1 FROM @defs
    WHERE original LIKE N'%Авансовый вклад%'
       OR original LIKE N'%is_advance%'
)
    THROW 50003, N'Одна из функций уже была изменена.', 1;


DECLARE @flag nvarchar(max) = N'
    CASE
        WHEN v.PROD_ID = 347
          OR v.PROD_NAME_res = N''Российский Капитал VIP''
        THEN 1 ELSE 0
    END AS is_advance, ';


DECLARE @rules TABLE (
    id int IDENTITY(1,1) PRIMARY KEY,
    fn_id int,
    old_text nvarchar(500),
    new_text nvarchar(max),
    expected_count int
);

INSERT INTO @rules
VALUES

(1,
 N'DECLARE @W3_Src TABLE (',
 N'DECLARE @W3_Src TABLE (is_advance int NOT NULL, ',
 1),

(1,
 N'INSERT INTO @W3_Src SELECT',
 N'INSERT INTO @W3_Src SELECT ' + @flag,
 1),

(1,
 N'WHEN m.is_mp = 1',
 N'WHEN m.is_advance = 1 THEN N''Авансовый вклад''
   WHEN m.is_mp = 1',
 1),

(1,
 N'WHERE special_2m = 1 AND is_mp = 0',
 N'WHERE special_2m = 1 AND is_mp = 0 AND is_advance = 0',
 1),

(2,
 N'DECLARE @PR_Joined TABLE (',
 N'DECLARE @PR_Joined TABLE (is_advance int NOT NULL, ',
 1),

(2,
 N'WITH src AS ( SELECT v.CON_ID,',
 N'WITH src AS ( SELECT ' + @flag + N'v.CON_ID,',
 1),

(2,
 N'INSERT INTO @PR_Joined SELECT',
 N'INSERT INTO @PR_Joined SELECT s.is_advance, ',
 1),

(2,
 N'WHEN j.is_float = 1',
 N'WHEN j.is_advance = 1 THEN N''Авансовый вклад''
   WHEN j.is_float = 1',
 1),

(2,
 N'WHERE is_float = 0 AND is_promo = 1',
 N'WHERE is_float = 0 AND is_promo = 1 AND is_advance = 0',
 1);


DECLARE @f int = 1;
DECLARE @raw nvarchar(50);
DECLARE @ref nvarchar(50);
DECLARE @condition nvarchar(max);

WHILE @f <= 2
BEGIN

    SET @raw = CASE WHEN @f = 1
                   THEN N'@W3_Raw' ELSE N'@PR_Raw' END;

    SET @ref = CASE WHEN @f = 1
                   THEN N'@W3_Reference' ELSE N'@PR_Reference' END;

    SET @condition = N' r
        WHERE r.Segment = N''Итого''
           OR NOT EXISTS (
               SELECT 1
               FROM ' + @raw + N' a
               WHERE a.Bucket = r.Bucket
                 AND a.Segment = N''Авансовый вклад''
           )';

    INSERT INTO @rules
    VALUES
    (
        @f,
        N'SELECT * FROM ' + @raw,
        N'SELECT r.* FROM ' + @raw + @condition,
        2
    ),
    (
        @f,
        N'SELECT * FROM ' + @ref,
        N'SELECT r.* FROM ' + @ref + @condition,
        2
    );

    SET @f += 1;

END;


DECLARE @positions TABLE (
    compact_pos int PRIMARY KEY,
    original_pos int
);

DECLARE @edits TABLE (
    src_pos int PRIMARY KEY,
    src_len int,
    replacement nvarchar(max)
);

DECLARE @sql nvarchar(max);
DECLARE @compact nvarchar(max);
DECLARE @needle nvarchar(500);
DECLARE @old nvarchar(500);
DECLARE @new nvarchar(max);

DECLARE @i int;
DECLARE @last int = (SELECT MAX(id) FROM @rules);

DECLARE @p int;
DECLARE @p1 int;
DECLARE @p2 int;
DECLARE @len int;
DECLARE @actual int;
DECLARE @expected int;
DECLARE @msg nvarchar(2048);

SET @f = 1;

WHILE @f <= 2
BEGIN

    DELETE FROM @positions;
    DELETE FROM @edits;

    SELECT @sql = original
    FROM @defs
    WHERE id = @f;

    IF LEN(@sql) > 100000
        THROW 50004, N'Превышен допустимый размер определения.', 1;

    SET @compact = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(
        @sql COLLATE Latin1_General_100_BIN2,
        NCHAR(9), N''),
        NCHAR(10), N''),
        NCHAR(13), N''),
        NCHAR(32), N''),
        NCHAR(160), N'');

    ;WITH d(n) AS (
        SELECT n
        FROM (VALUES
            (0),(1),(2),(3),(4),
            (5),(6),(7),(8),(9)
        ) v(n)
    ),
    nums AS (
        SELECT
            1 + a.n + 10*b.n + 100*c.n
              + 1000*e.n + 10000*g.n AS n
        FROM d a
        CROSS JOIN d b
        CROSS JOIN d c
        CROSS JOIN d e
        CROSS JOIN d g
    )
    INSERT INTO @positions
    SELECT
        ROW_NUMBER() OVER (ORDER BY n),
        n
    FROM nums
    WHERE n <= LEN(@sql)
      AND UNICODE(SUBSTRING(@sql,n,1))
          NOT IN (9,10,13,32,160);


    SET @i = 1;

    WHILE @i <= @last
    BEGIN

        IF EXISTS (
            SELECT 1 FROM @rules
            WHERE id = @i AND fn_id = @f
        )
        BEGIN

            SELECT
                @old = old_text,
                @new = new_text,
                @expected = expected_count
            FROM @rules
            WHERE id = @i;

            SET @needle = REPLACE(@old,N' ',N'');

            SET @actual = 0;

            SET @p = CHARINDEX(
                @needle,
                @compact COLLATE Latin1_General_100_CI_AS
            );

            WHILE @p > 0
            BEGIN

                SELECT @p1 = original_pos
                FROM @positions
                WHERE compact_pos = @p;

                SELECT @p2 = original_pos
                FROM @positions
                WHERE compact_pos = @p + LEN(@needle) - 1;

                INSERT INTO @edits
                VALUES (
                    @p1,
                    @p2 - @p1 + 1,
                    @new
                );

                SET @actual += 1;

                SET @p = CHARINDEX(
                    @needle,
                    @compact COLLATE Latin1_General_100_CI_AS,
                    @p + LEN(@needle)
                );

            END;

            IF @actual <> @expected
            BEGIN

                SET @msg = CONCAT(
                    N'Не найден ожидаемый блок ',
                    CASE WHEN @f = 1
                         THEN N'MASS' ELSE N'PRIVATE' END,
                    N': ', @old,
                    N'. Найдено: ', @actual
                );

                THROW 50005, @msg, 1;

            END;

        END;

        SET @i += 1;

    END;


    SET @p = CHARINDEX(
        N'FUNCTION',
        @compact COLLATE Latin1_General_100_CI_AS
    );

    IF @p <= 1
        THROW 50006, N'Не найден заголовок функции.', 1;

    IF UPPER(LEFT(@compact,@p-1)) NOT IN (
        N'CREATE',
        N'ALTER',
        N'CREATEORALTER'
    )
        THROW 50007, N'Неизвестный заголовок функции.', 1;

    SELECT @p1 = original_pos
    FROM @positions
    WHERE compact_pos = @p;

    INSERT INTO @edits
    VALUES (1,@p1-1,N'ALTER ');


    IF EXISTS (
        SELECT 1
        FROM @edits a
        JOIN @edits b
            ON a.src_pos < b.src_pos
           AND a.src_pos + a.src_len > b.src_pos
    )
        THROW 50008, N'Обнаружено пересечение блоков.', 1;


    WHILE EXISTS (SELECT 1 FROM @edits)
    BEGIN

        SELECT TOP (1)
            @p1 = src_pos,
            @len = src_len,
            @new = replacement
        FROM @edits
        ORDER BY src_pos DESC;

        SET @sql = STUFF(@sql,@p1,@len,@new);

        DELETE FROM @edits
        WHERE src_pos = @p1;

    END;

    UPDATE @defs
    SET modified = @sql
    WHERE id = @f;

    SET @f += 1;

END;


BEGIN TRY

    BEGIN TRAN;

    IF EXISTS (
        SELECT 1
        FROM @defs
        WHERE OBJECT_DEFINITION(object_id) IS NULL
           OR OBJECT_DEFINITION(object_id)
                COLLATE Latin1_General_100_BIN2
              <> original COLLATE Latin1_General_100_BIN2
    )
        THROW 50009, N'Функции изменились во время подготовки.', 1;

    SELECT @sql = modified FROM @defs WHERE id = 1;
    EXEC sys.sp_executesql @sql;

    SELECT @sql = modified FROM @defs WHERE id = 2;
    EXEC sys.sp_executesql @sql;

    COMMIT TRAN;

    SELECT N'MASS и PRIVATE успешно обновлены' AS result;

END TRY
BEGIN CATCH

    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    THROW;

END CATCH;
