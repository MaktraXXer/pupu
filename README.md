SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Monthly_PQ
(
    '20261201',
    '20261222',
    DEFAULT,
    DEFAULT,
    DEFAULT
)
ORDER BY Segment;
