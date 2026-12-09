SET XACT_ABORT ON;

DECLARE @Apply bit = 0;
DECLARE @Last date = '20261209';
DECLARE @Prev date = '20261207';

DECLARE @Last1 date, @Prev1 date,
        @Last2 date, @Prev2 date;

IF @@TRANCOUNT <> 0
BEGIN
    RAISERROR(N'Есть открытая транзакция', 16, 1);
    RETURN;
END;

BEGIN TRY
    BEGIN TRAN;

    SELECT
        @Last1 = MAX(dt_from),
        @Prev1 = MAX(CASE WHEN dt_from < @Last THEN dt_from END)
    FROM ALM_TEST.alm_history.liquidity_rates_v_trading
    WITH (UPDLOCK, HOLDLOCK);

    SELECT
        @Last2 = MAX(dt_from),
        @Prev2 = MAX(CASE WHEN dt_from < @Last THEN dt_from END)
    FROM ALM_TEST.alm_history.liquidity_rates_v2
    WITH (UPDLOCK, HOLDLOCK);

    SELECT @Last1 AS LastTrading,
           @Prev1 AS PrevTrading,
           @Last2 AS LastV2,
           @Prev2 AS PrevV2;

    IF @Last1 = @Last AND @Prev1 = @Prev
       AND @Last2 = @Last AND @Prev2 = @Prev
    BEGIN

        SELECT 'Trading' AS TableName,
               dt_from, dt_to, COUNT(*) AS Cnt
        FROM ALM_TEST.alm_history.liquidity_rates_v_trading
        WHERE dt_from IN (@Last, @Prev)
        GROUP BY dt_from, dt_to

        UNION ALL

        SELECT 'V2', dt_from, dt_to, COUNT(*)
        FROM ALM_TEST.alm_history.liquidity_rates_v2
        WHERE dt_from IN (@Last, @Prev)
        GROUP BY dt_from, dt_to;

        IF @Apply = 1
        BEGIN

            DELETE FROM ALM_TEST.alm_history.liquidity_rates_v_trading
            WHERE dt_from = @Last;

            UPDATE ALM_TEST.alm_history.liquidity_rates_v_trading
            SET dt_to = '44440101'
            WHERE dt_from = @Prev;

            DELETE FROM ALM_TEST.alm_history.liquidity_rates_v2
            WHERE dt_from = @Last;

            UPDATE ALM_TEST.alm_history.liquidity_rates_v2
            SET dt_to = '44440101'
            WHERE dt_from = @Prev;

            COMMIT TRAN;
        END
        ELSE
            ROLLBACK TRAN;

    END
    ELSE
    BEGIN
        RAISERROR(N'Даты загрузок не совпадают', 16, 1);
    END;

END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;

    DECLARE @Err nvarchar(4000);
    SET @Err = ERROR_MESSAGE();
    RAISERROR(N'%s', 16, 1, @Err);
END CATCH;
