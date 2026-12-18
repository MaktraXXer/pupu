SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ
(
    DEFAULT, DEFAULT, DEFAULT, DEFAULT,
    DEFAULT, DEFAULT, DEFAULT
)
ORDER BY WeekEnd DESC, Segment;
