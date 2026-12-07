USE ALM_TEST;
SET NOCOUNT ON;

INSERT INTO WORK.promo_new_money_rate_dict
(
    date_from,
    date_to,
    term_bucket,
    term_min,
    term_max,
    conv_type,
    amount_from,
    amount_to,
    promo_rate,
    campaign_name,
    comment,
    is_active,
    load_dt
)
SELECT
    '20261202',
    '44440101',
    v.term_bucket,
    v.term_min,
    v.term_max,
    v.conv_type,
    v.amount_from,
    v.amount_to,
    v.promo_rate,

    CONCAT(N'Промо новые деньги / ', v.term_bucket, N' дней'),

    CONCAT(
        N'с 02.12.2026; ',
        CASE WHEN v.amount_from = 1500000
             THEN N'>=1.5 млн'
             ELSE N'<1.5 млн' END,
        N'; ',
        CASE WHEN v.conv_type = 'AT_THE_END'
             THEN N'в конце срока'
             ELSE N'ежемесячно' END
    ),

    1,
    GETDATE()

FROM (VALUES

    (124,120,140,'AT_THE_END',    0,1499999.999999,0.143000),
    (124,120,140,'AT_THE_END',    1500000,500000000000,0.145000),
    (124,120,140,'NOT_AT_THE_END',0,1499999.999999,0.139000),
    (124,120,140,'NOT_AT_THE_END',1500000,500000000000,0.141000),

    (151,141,170,'AT_THE_END',    0,1499999.999999,0.143000),
    (151,141,170,'AT_THE_END',    1500000,500000000000,0.145000),
    (151,141,170,'NOT_AT_THE_END',0,1499999.999999,0.138000),
    (151,141,170,'NOT_AT_THE_END',1500000,500000000000,0.140000),

    (181,175,200,'AT_THE_END',    0,1499999.999999,0.143000),
    (181,175,200,'AT_THE_END',    1500000,500000000000,0.145000),
    (181,175,200,'NOT_AT_THE_END',0,1499999.999999,0.137000),
    (181,175,200,'NOT_AT_THE_END',1500000,500000000000,0.139000)

) v (
    term_bucket,
    term_min,
    term_max,
    conv_type,
    amount_from,
    amount_to,
    promo_rate
)

WHERE NOT EXISTS (
    SELECT 1
    FROM WORK.promo_new_money_rate_dict d
    WHERE d.date_from = '20261202'
      AND d.term_bucket = v.term_bucket
      AND d.conv_type = v.conv_type
      AND d.amount_from = v.amount_from
);
