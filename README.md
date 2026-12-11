SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaMASS_Weekly_PQ
(
    '20261209', 1, DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT
)
ORDER BY Segment;

SELECT *
FROM ALM_TEST.reports.fn_NewAttractionVolumes_forDimaPRIVATE_Weekly_PQ
(
    '20261209', 1, DEFAULT, DEFAULT, DEFAULT, DEFAULT, DEFAULT
)
ORDER BY Segment;
