USE ALM;
GO

SET NOCOUNT ON;
SET XACT_ABORT ON;

-- Проверь имя файла без .json. Дата 20261221 указана условно.
DECLARE @model_code VARCHAR(64) = 'model_params_20261221';

DECLARE @json NVARCHAR(MAX) = N'{
  "M": {
    "gamma": 0.033098866668818554,
    "rho": 1.2871119925728556,
    "lambda": 0.04740571601292832,
    "delta": 7.152482979969261,
    "alpha": 0.17550155630557274
  },
  "U": {
    "gamma": 0.08629117476743535,
    "rho": 0.7983328552275281,
    "lambda": 0.018537596221786908,
    "delta": 4.989966568503977,
    "alpha": 0.03302363895724388
  },
  "k1": {
    "gamma": 0.011932619307060079,
    "rho": 3.3950569358595692,
    "lambda": 0.08471654168890647,
    "delta": 2.975575714517544,
    "alpha": 1e-8
  },
  "k2": {
    "gamma": 0.10347101087100893,
    "rho": 5.953823242697973,
    "lambda": 0.06840612327009125,
    "delta": 3.0383434998117664,
    "alpha": 0.0419472492794136
  },
  "I1": {
    "gamma": 3.134382446442602,
    "rho": 0.24111273929947316,
    "lambda": 0.7668339337547192,
    "delta": 3.2601712704573345,
    "alpha": -0.14826781156772129,
    "c": -9.563009709140932
  },
  "I2": {
    "gamma": 0.6641583992200276,
    "rho": 1.3586599630908314,
    "lambda": 0.014746166728386847,
    "delta": 1.476789562096882,
    "alpha": -1.0000047786854724e-8,
    "c": -0.0663339940227549
  },
  "L": 8.808597290651848e-17,
  "r0": 7.5,
  "t0": 25
}';

DECLARE @now DATETIME2 = SYSDATETIME();

BEGIN TRY
    IF ISJSON(@json) <> 1 OR JSON_QUERY(@json, '$.M') IS NULL
        THROW 50000, N'Ожидается JSON-объект с параметрами модели CPR.', 1;

    BEGIN TRAN;

    UPDATE p
    SET
        model_code = @model_code,
        model_name = CONCAT(N'CPR — модель из файла ', @model_code, N'.json'),
        created_at = @now,
        updated_at = @now,

        L         = j.L,
        r0        = j.r0,
        t0        = j.t0,

        M_gamma   = j.M_gamma,
        M_rho     = j.M_rho,
        M_lam     = j.M_lam,
        M_delta   = j.M_delta,
        M_alpha   = j.M_alpha,

        U_gamma   = j.U_gamma,
        U_rho     = j.U_rho,
        U_lam     = j.U_lam,
        U_delta   = j.U_delta,
        U_alpha   = j.U_alpha,

        k1_gamma  = j.k1_gamma,
        k1_rho    = j.k1_rho,
        k1_lam    = j.k1_lam,
        k1_delta  = j.k1_delta,
        k1_alpha  = j.k1_alpha,

        k2_gamma  = j.k2_gamma,
        k2_rho    = j.k2_rho,
        k2_lam    = j.k2_lam,
        k2_delta  = j.k2_delta,
        k2_alpha  = j.k2_alpha,

        I1_gamma  = j.I1_gamma,
        I1_rho    = j.I1_rho,
        I1_lam    = j.I1_lam,
        I1_delta  = j.I1_delta,
        I1_alpha  = j.I1_alpha,
        I1_c      = j.I1_c,

        I2_gamma  = j.I2_gamma,
        I2_rho    = j.I2_rho,
        I2_lam    = j.I2_lam,
        I2_delta  = j.I2_delta,
        I2_alpha  = j.I2_alpha,
        I2_c      = j.I2_c
    FROM dbo.cpr_model_params AS p
    CROSS APPLY OPENJSON(@json)
    WITH (
        L         FLOAT 'strict $.L',
        r0        FLOAT 'strict $.r0',
        t0        FLOAT 'strict $.t0',

        M_gamma   FLOAT 'strict $.M.gamma',
        M_rho     FLOAT 'strict $.M.rho',
        M_lam     FLOAT 'strict $.M.lambda',
        M_delta   FLOAT 'strict $.M.delta',
        M_alpha   FLOAT 'strict $.M.alpha',

        U_gamma   FLOAT 'strict $.U.gamma',
        U_rho     FLOAT 'strict $.U.rho',
        U_lam     FLOAT 'strict $.U.lambda',
        U_delta   FLOAT 'strict $.U.delta',
        U_alpha   FLOAT 'strict $.U.alpha',

        k1_gamma  FLOAT 'strict $.k1.gamma',
        k1_rho    FLOAT 'strict $.k1.rho',
        k1_lam    FLOAT 'strict $.k1.lambda',
        k1_delta  FLOAT 'strict $.k1.delta',
        k1_alpha  FLOAT 'strict $.k1.alpha',

        k2_gamma  FLOAT 'strict $.k2.gamma',
        k2_rho    FLOAT 'strict $.k2.rho',
        k2_lam    FLOAT 'strict $.k2.lambda',
        k2_delta  FLOAT 'strict $.k2.delta',
        k2_alpha  FLOAT 'strict $.k2.alpha',

        I1_gamma  FLOAT 'strict $.I1.gamma',
        I1_rho    FLOAT 'strict $.I1.rho',
        I1_lam    FLOAT 'strict $.I1.lambda',
        I1_delta  FLOAT 'strict $.I1.delta',
        I1_alpha  FLOAT 'strict $.I1.alpha',
        I1_c      FLOAT 'strict $.I1.c',

        I2_gamma  FLOAT 'strict $.I2.gamma',
        I2_rho    FLOAT 'strict $.I2.rho',
        I2_lam    FLOAT 'strict $.I2.lambda',
        I2_delta  FLOAT 'strict $.I2.delta',
        I2_alpha  FLOAT 'strict $.I2.alpha',
        I2_c      FLOAT 'strict $.I2.c'
    ) AS j
    WHERE p.model_id = 1
      AND NOT EXISTS (
          SELECT 1
          FROM (VALUES
              (j.L), (j.r0), (j.t0),
              (j.M_gamma), (j.M_rho), (j.M_lam), (j.M_delta), (j.M_alpha),
              (j.U_gamma), (j.U_rho), (j.U_lam), (j.U_delta), (j.U_alpha),
              (j.k1_gamma), (j.k1_rho), (j.k1_lam), (j.k1_delta), (j.k1_alpha),
              (j.k2_gamma), (j.k2_rho), (j.k2_lam), (j.k2_delta), (j.k2_alpha),
              (j.I1_gamma), (j.I1_rho), (j.I1_lam), (j.I1_delta), (j.I1_alpha), (j.I1_c),
              (j.I2_gamma), (j.I2_rho), (j.I2_lam), (j.I2_delta), (j.I2_alpha), (j.I2_c)
          ) AS v(param_value)
          WHERE v.param_value IS NULL
      );

    IF @@ROWCOUNT <> 1
        THROW 50001, N'Ожидалась одна строка. Проверь model_id = 1 и отсутствие NULL в параметрах.', 1;

    COMMIT;

    SELECT *
    FROM dbo.cpr_model_params
    WHERE model_id = 1;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK;
    THROW;
END CATCH;
