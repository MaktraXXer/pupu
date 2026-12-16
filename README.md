/* ===============================================================
   NS-forecast — Monolith (FIX-promo-roll, prod_id = 654)
   ЧАСТЬ 1
   =============================================================== */
USE ALM_TEST;
SET NOCOUNT ON;

/* ---------- ПАРАМЕТРЫ ---------- */
DECLARE
    @Scenario   tinyint      = 1,
    @Anchor     date         = '2026-12-12',
    @HorizonTo  date         = '2027-04-30',
    @BaseRate   decimal(9,4) = 0.0450,      -- ставканаbase_day (EOM)
    @UseFixedPromoFromNextMonth bit = 0,    -- фикс-промо в мес. после якоря
    @UseHardPromoSpread        bit = 0;     -- жёсткий спред вместо расчётного
DECLARE @FixedPromoStart date = DATEADD(day,1,EOMONTH(@Anchor));
DECLARE @FixedPromoEnd   date = DATEADD(month,1,@FixedPromoStart);
DECLARE @HardSpreadStart date = @Anchor;

/* Ручная ставка только первого промоцикла */
DECLARE @ManualConID bigint = 32087877;
DECLARE @ManualRate decimal(9,4) = 0.1450;

/* ---------- Ключевая ставка (TERM=1) ---------- */
IF OBJECT_ID('tempdb..#key') IS NOT NULL DROP TABLE #key;
SELECT DT_REP, KEY_RATE
INTO   #key
FROM   WORK.ForecastKey_Cache_Scen
WHERE  Scenario=@Scenario AND TERM=1
  AND  DT_REP BETWEEN @Anchor AND @HorizonTo;
DECLARE
    @PromoRate_DChbo  decimal(9,4) = 0.1360,
   @PromoRate_Retail decimal(9,4) = 0.1340;
DECLARE @KeyAtAnchor decimal(9,4);
SELECT @KeyAtAnchor = KEY_RATE FROM #key WHERE DT_REP=@Anchor;
DECLARE
    @Spread_DChbo  decimal(9,4) = @PromoRate_DChbo  - @KeyAtAnchor,
    @Spread_Retail decimal(9,4) = @PromoRate_Retail - @KeyAtAnchor;
DECLARE
    @HardSpread_DChbo  decimal(9,4) = -0.0030,
    @HardSpread_Retail decimal(9,4) = -0.0040;

/* ---------- Снапшот договоров к якорю + нулевые ---------- */
DECLARE
    @OpenFrom date = DATEFROMPARTS(YEAR(DATEADD(month,-1,@Anchor)), MONTH(DATEADD(month,-1,@Anchor)), 1),
    @OpenTo   date = EOMONTH(@Anchor);
IF OBJECT_ID('tempdb..#bal_src') IS NOT NULL DROP TABLE #bal_src;
SELECT
    t.dt_rep,
    CAST(t.dt_open  AS date)          AS dt_open,
    CAST(t.dt_close AS date)          AS dt_close,
    CAST(t.con_id   AS bigint)        AS con_id,
    CAST(t.cli_id   AS bigint)        AS cli_id,
    CAST(t.prod_id  AS int)           AS prod_id,
    CAST(t.out_rub  AS decimal(20,2)) AS out_rub,
    CAST(t.rate_con AS decimal(9,4))  AS rate_balance,
    t.rate_con_src,
    t.TSEGMENTNAME,
    CAST(r.rate     AS decimal(9,4))  AS rate_liq
INTO #bal_src
FROM alm.ALM.vw_balance_rest_all t WITH (NOLOCK)
OUTER APPLY
(
    SELECT TOP (1)
        r.rate
    FROM LIQUIDITY.liq.DepositContract_Rate r
    WHERE r.con_id = t.con_id
      AND CASE
              WHEN t.dt_open = t.dt_rep
                  THEN DATEADD(day, 1, t.dt_rep)
              ELSE t.dt_rep
          END BETWEEN r.dt_from AND r.dt_to
    ORDER BY
        r.dt_from DESC,
        r.dt_to DESC,
        r.rate DESC
) r
WHERE t.dt_rep BETWEEN DATEADD(day,-2,@Anchor) AND DATEADD(day,2,@Anchor)
  AND t.section_name = N'Накопительный счёт'
  AND t.block_name   = N'Привлечение ФЛ'
  AND t.od_flag      = 1
  AND t.cur          = '810'
  AND t.prod_id      = 654;
CREATE CLUSTERED INDEX IX_bal_src ON #bal_src(con_id, dt_rep);
IF OBJECT_ID('tempdb..#bal_prom') IS NOT NULL DROP TABLE #bal_prom;
;WITH rate_calc AS
(
    SELECT
        *,
        CASE
            WHEN rate_balance IS NULL THEN rate_liq
            WHEN rate_liq IS NULL THEN rate_balance
            WHEN rate_balance >= rate_liq THEN rate_balance
            ELSE rate_liq
        END AS rate_use
    FROM #bal_src
