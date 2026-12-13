<html>
<body>
<!--StartFragment--><h1><span>Machine Learning Methodology</span></h1><h2><span>Algorithm</span></h2><p><span>The project uses a Random Forest Regressor implemented through Scikit-learn.</span></p><p><span>Random Forest is an ensemble learning method that combines predictions from multiple decision trees.</span></p><h2><span>Input Features</span></h2>
Feature | Description
-- | --
Study Hours | Weekly study duration
Attendance | Attendance percentage
Previous CGPA | Previous semester CGPA
Sleep Hours | Average nightly sleep
Extracurricular | Participation indicator

<h2><span>Evaluation Methodology</span></h2><p><span>The project uses:</span></p><ul><li><p><span>80/20 training and holdout split.</span></p></li><li><p><span>Five-fold shuffled cross-validation within the training partition.</span></p></li><li><p><span>Mean Absolute Error.</span></p></li><li><p><span>Root Mean Squared Error.</span></p></li><li><p><span>R-squared.</span></p></li></ul><p><span>The holdout partition remains separate from cross-validation for final evaluation.</span></p><h2><span>Model Limitations</span></h2><p><span>The model learns relationships encoded in the synthetic dataset. Its performance should not be interpreted as evidence of real-world educational prediction accuracy.</span></p><!--EndFragment-->
</body>
</html>