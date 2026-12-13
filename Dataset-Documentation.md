<html>
<body>
<!--StartFragment--><h1><span>Dataset Documentation</span></h1><h2><span>Dataset Overview</span></h2><p><span>The default dataset is synthetically generated.</span></p><p><span>It is intended for experimentation, software testing and machine-learning demonstrations.</span></p><h2><span>Dataset Schema</span></h2>
Column | Data Type | Permitted Range
-- | -- | --
study_hours_per_week | Numeric | 0–40
attendance_percent | Numeric | 50–100
previous_sem_cgpa | Numeric | 4–10
sleep_hours_per_night | Numeric | 4–9
extracurricular | Binary | 0 or 1
final_exam_score | Numeric | 0–100

<h2><span>Validation</span></h2><p><span>The dataset validation utility checks:</span></p><ul><li><p><span>Missing values</span></p></li><li><p><span>Invalid numerical values</span></p></li><li><p><span>Infinite values</span></p></li><li><p><span>Out-of-range observations</span></p></li><li><p><span>Duplicate records</span></p></li><li><p><span>Required columns</span></p></li></ul><p><span>At least 100 complete records are required by the current validation utility.</span></p><h2><span>External Datasets</span></h2><p><span>External datasets must be lawfully obtained and appropriately de-identified.</span></p><p><span>Before using an external dataset, verify:</span></p><ul><li><p><span>Source and provenance</span></p></li><li><p><span>Licensing conditions</span></p></li><li><p><span>Feature definitions</span></p></li><li><p><span>Measurement units</span></p></li><li><p><span>Target-variable definition</span></p></li><li><p><span>Population characteristics</span></p></li><li><p><span>Collection methodology</span></p></li></ul><p><span>A random train-test split alone does not establish generalisation to other institutions or student populations.</span></p><!--EndFragment-->
</body>
</html>