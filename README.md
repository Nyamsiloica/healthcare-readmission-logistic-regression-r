Predictive Healthcare Analysis — Hospital Readmission Classification (R)


Project Overview

This project explores patient demographic and clinical metrics (n = 1,000 synthetic records across 8 variables: Age, Gender, BMI, BloodPressure, Cholesterol, Diabetes, HeartDisease, and Readmission) to evaluate predictors of hospital readmission using Logistic Regression (glm) in R.

Methodology & Workflow

1. Exploratory Data Analysis (EDA): Visualized patient Age distributions in 5-year intervals with overlaid density curves, compared BMI distributions across heart disease status via side-by-side box plots, and analyzed gender-stratified age distributions using faceted histograms.
   
2. Predictive Modeling (glm): Built a binomial logistic regression model (Readmission ~ Age + Gender + BMI + BloodPressure + Cholesterol + Diabetes + HeartDisease) to assess the statistical significance (Pr(>|z|)) and log-odds impact of each clinical variable.
   
3. Model Evaluation (pROC): Evaluated classification performance using a 0.50 probability cutoff, generating a confusion matrix, accuracy score, and ROC-AUC curve.

Key Findings & Model Diagnostics

• Exploratory Analysis: Age is uniformly distributed across adults (18–90) and balanced across both genders; BMI shows comparable medians (~27.5–28.0) and interquartile spreads (15–40) across heart disease status.

• Statistical Significance: All predictors yielded p-values above 0.05 (0.341 to 0.858), and residual deviance (1383.1) showed minimal reduction from null deviance (1384.9), confirming the absence of true predictive signal in the randomly generated synthetic dataset.

• Evaluation Metrics:

	• Confusion Matrix: 426 True Negatives, 101 True Positives, 93 False Positives, and 380 False Negatives.
	
	• Overall Accuracy: 52.7%
	
	• ROC-AUC Score: 0.527 (tracking closely along the 0.50 random-guessing baseline).
	
• Practical Conclusion: Because the model performs near random chance and misses ~79% of true readmissions (FN = 380), its predictions should not be relied upon clinically without training on correlated real-world electronic health records (EHR) and applying threshold tuning or tree-based ensemble methods (Random Forest / XGBoost).

Repository Contents

• healthcare_readmission_logistic_regression.ipynb — Complete R notebook with visualizations, model summary, confusion matrix, ROC-AUC curve, and interpretations.

Tools & Libraries

• Language: R
• Environment: Google Colab
• Libraries & Functions: pROC, glm(), predict(), roc(), hist(), boxplot(), table()
