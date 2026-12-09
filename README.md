SET XACT_ABORT ON;

DECLARE @Apply bit = 0;
DECLARE @ExpectedTrading date = '20261209';
DECLARE @ExpectedV2 date = NULL;

DECLARE @Last1 date, @Prev1 date,
        @Last2 date, @Prev2 date;

IF @@TRANCOUNT <> 0
    THROW 50000, N'Есть открытая транзакция', 1;

BEGIN TRY
    BEGIN TRAN;

    SELECT @Last1 = MAX(dt_from)
    FROM ALM_TEST.alm_history.liquidity_rates_v_trading
    WITH (UPDLOCK, HOLDLOCK);

    SELECT @Prev1 = MAX(dt_from)
    FROM ALM_TEST.alm_history.liquidity_rates_v_trading
    WITH (UPDLOCK, HOLDLOCK)
    WHERE dt_from < @Last1;

    SELECT @Last2 = MAX(dt_from)
    FROM ALM_TEST.alm_history.liquidity_rates_v2
    WITH (UPDLOCK, HOLDLOCK);

    SELECT @Prev2 = MAX(dt_from)
    FROM ALM_TEST.alm_history.liquidity_rates_v2
    WITH (UPDLOCK, HOLDLOCK)
    WHERE dt_from < @Last2;

    SELECT 'liquidity_rates_v_trading' AS TableName,
           dt_from, dt_to, COUNT(*) AS RowCount,
           CASE WHEN dt_from = @Last1
                THEN 'DELETE' ELSE 'UPDATE' END AS Action
    FROM ALM_TEST.alm_history.liquidity_rates_v_trading
    WHERE dt_from IN (@Last1, @Prev1)
    GROUP BY dt_from, dt_to

    UNION ALL

    SELECT 'liquidity_rates_v2',
           dt_from, dt_to, COUNT(*),
           CASE WHEN dt_from = @Last2
                THEN 'DELETE' ELSE 'UPDATE' END
    FROM ALM_TEST.alm_history.liquidity_rates_v2
    WHERE dt_from IN (@Last2, @Prev2)
    GROUP BY dt_from, dt_to;

    IF @Apply = 1
    BEGIN
        IF @Prev1 IS NULL OR @Prev2 IS NULL
            THROW 50001, N'Нет предыдущей загрузки', 1;

        IF @ExpectedTrading IS NULL
           OR @ExpectedV2 IS NULL
           OR @Last1 <> @ExpectedTrading
           OR @Last2 <> @ExpectedV2
            THROW 50002, N'Даты загрузок не подтверждены', 1;

        DELETE FROM ALM_TEST.alm_history.liquidity_rates_v_trading
        WHERE dt_from = @Last1;

        UPDATE ALM_TEST.alm_history.liquidity_rates_v_trading
        SET dt_to = '44440101'
        WHERE dt_from = @Prev1;

        DELETE FROM ALM_TEST.alm_history.liquidity_rates_v2
        WHERE dt_from = @Last2;

        UPDATE ALM_TEST.alm_history.liquidity_rates_v2
        SET dt_to = '44440101'
        WHERE dt_from = @Prev2;

        COMMIT TRAN;
    END
    ELSE
        ROLLBACK TRAN;

END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRAN;
    THROW;
END CATCH;
