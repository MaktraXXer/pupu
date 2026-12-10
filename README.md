SET NOCOUNT ON;

DECLARE @dt date = '20260801';
DECLARE @DateTo date = '20261206';
DECLARE @CliID bigint = 3943267576;

DROP TABLE IF EXISTS #client_bal;

CREATE TABLE #client_bal (
    dt_rep date,
    cur varchar(10),
    ostatok_na_vkladah decimal(28,6),
    ostatok_na_NS decimal(28,6),
    ostatok_na_dvs decimal(28,6)
);

WHILE @dt <= @DateTo
BEGIN

    INSERT INTO #client_bal
    SELECT
        @dt,
        t.cur,
        SUM(CASE WHEN t.section_name = N'Срочные'
                 THEN t.out_rub ELSE 0 END),
        SUM(CASE WHEN t.section_name = N'Накопительный счёт'
                 THEN t.out_rub ELSE 0 END),
        SUM(CASE WHEN t.section_name = N'До востребования'
                 THEN t.out_rub ELSE 0 END)

    FROM ALM.ALM.VW_balance_rest_all t WITH (NOLOCK)

    WHERE t.dt_rep = @dt
      AND t.cli_id = @CliID
      AND t.block_name = N'Привлечение ФЛ'
      AND t.od_flag = 1
      AND t.out_rub >= 0
      AND t.section_name IN (
          N'Срочные',
          N'Накопительный счёт',
          N'До востребования'
      )

    GROUP BY t.cur

    OPTION (MAXDOP 1, RECOMPILE);

    SET @dt = DATEADD(day,1,@dt);

END;

SELECT
    dt_rep,
    cur,
    ostatok_na_vkladah / 1e9 AS ostatok_na_vkladah,
    ostatok_na_NS / 1e9 AS ostatok_na_NS,
    ostatok_na_dvs / 1e9 AS ostatok_na_dvs
FROM #client_bal
ORDER BY dt_rep, cur;
