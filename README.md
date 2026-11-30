;WITH t AS
(
    SELECT *
    FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ
    (
        '20261104',
        5,
        DEFAULT,
        DEFAULT,
        DEFAULT,
        DEFAULT,
        DEFAULT
    )
),

agg AS
(
    SELECT
        WeekStart,
        WeekEnd,

        SUM(CASE WHEN Segment = N'Итого'
                 THEN SegmentVolume ELSE 0 END) AS opened,

        SUM(CASE WHEN Segment = N'Закрывающиеся по сроку вклады'
                 THEN SegmentVolume ELSE 0 END) AS closed_plan,

        SUM(CASE WHEN Segment = N'Закрытые досрочно'
                 THEN SegmentVolume ELSE 0 END) AS closed_early

    FROM t

    GROUP BY WeekStart,WeekEnd
)

SELECT
    MIN(WeekStart) AS WeekStart,
    MAX(WeekEnd) AS WeekEnd,

    SUM(opened) AS opened,

    SUM(closed_plan) AS closed_plan,

    SUM(closed_early) AS closed_early,

    SUM(closed_plan + closed_early) AS closed_total,

    SUM(opened - closed_plan) AS net_without_early,

    SUM(opened - closed_plan - closed_early) AS net_with_early

FROM agg

GROUP BY GROUPING SETS
(
    (WeekStart,WeekEnd),
    ()
)

ORDER BY GROUPING(WeekEnd), MAX(WeekEnd);
