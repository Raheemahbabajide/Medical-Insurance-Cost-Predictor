# Medical-Insurance-Cost-Predictor
Using Regression analysis to estimate healthcare premiums based on individual risk factors.
Project Overview
This project uses a dataset of 1,300+ insurance records to predict the annual medical charges for individuals. The goal was to build a model that can accurately estimate costs for new applicants and identify the primary drivers of healthcare spending.

Tech Stack
Regression Models: Linear Regression & Random Forest Regressor

Tools: Python, Scikit-Learn, Seaborn

Key Technique: Comparison of Baseline (Linear) vs. Ensemble (Random Forest) models.

Performance Comparison
Baseline (Linear Regression): MAE of $4,181 (Off by an average of $4k).

Final Model (Random Forest): MAE of $2,550 (Reduced error by ~39%).

R² Score: 0.87, indicating the model explains 87% of the variance in pricing.

Key Business Insights
The Smoking Penalty: Smoking is the single largest predictor of cost, adding an average of $25,971 to annual charges.

BMI & Smoking Interaction: While a high BMI increases costs for everyone, the combination of High BMI + Smoking creates an exponential "jump" in charges.

Age Factor: Charges show a steady, linear increase as age progresses, regardless of other factors.

Feature Importance
The Random Forest model prioritized features in this order:
Smoker
BMI
Age
