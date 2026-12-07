USE ALM_TEST;
SET ANSI_NULLS ON;
SET QUOTED_IDENTIFIER ON;

DECLARE @sql nvarchar(max) = OBJECT_DEFINITION(
    OBJECT_ID(N'reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ')
);

IF @sql IS NULL
    THROW 50001, 'Function definition not found', 1;

DECLARE @start int = CHARINDEX(
    N';WITH exit_classified AS', @sql
);

DECLARE @finish int = CHARINDEX(
    N'DELETE FROM @W3_ExitBase;', @sql, @start
);

IF @start = 0 OR @finish <= @start
    THROW 50002, 'Exit block not found', 1;

SET @sql = STUFF(
    @sql,
    @start,
    @finish - @start,
    N'
        INSERT INTO @W3_Result

        SELECT
            @DateFrom,
            @DateTo,
            N''Закрытые вклады'',

            CAST(
                ISNULL(SUM(CAST(b.OUT_RUB AS decimal(24,2))),0)
                / 1000000000.0
                AS decimal(18,6)
            ),

            CAST(NULL AS decimal(18,4)),

            CAST(
                SUM(
                    CAST(b.OUT_RUB AS decimal(24,2))
                    * CAST(b.rate_con AS decimal(12,8))
                )
                / NULLIF(SUM(b.OUT_RUB),0)
                AS decimal(9,6)
            ),

            CAST(
                SUM(
                    CAST(b.OUT_RUB AS decimal(24,2))
                    * CAST(b.Bucket AS decimal(10,0))
                )
                / NULLIF(SUM(b.OUT_RUB),0)
                AS decimal(12,2)
            )

        FROM @W3_ExitBase b

        WHERE b.is_planned = 1

           OR EXISTS (
               SELECT 1
               FROM @W3_Early e
               WHERE e.CLI_ID = b.CLI_ID
                 AND e.CON_ID = b.CON_ID
           )

        OPTION (MAXDOP 1, RECOMPILE);

        '
);

DECLARE @header int = CHARINDEX(
    N'FUNCTION [reports].[fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ]',
    @sql
);

IF @header = 0
    THROW 50003, 'Function header not found', 1;

SET @sql = N'ALTER ' + SUBSTRING(@sql,@header,LEN(@sql));

EXEC sys.sp_executesql @sql;
