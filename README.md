☕ Predicting Coffee Shop Popularity in Pennsylvania
Overview

This project analyzes what drives the success of independent coffee shops in Pennsylvania using the Yelp Open Dataset, augmented with ZIP-code–level Census and college data. We study how business attributes, operating hours, amenities, and local demographics contribute to both popularity (review count) and perceived quality (star ratings).

To capture both dimensions, we define a composite target:

𝑦
=
log
⁡
(
1
+
review_count
)
×
stars
y=log(1+review_count)×stars

This score is high only when a shop has both strong engagement and high ratings.

Problem Statement

Which factors best predict a coffee shop’s combined popularity and quality in Pennsylvania?

We aim to identify actionable drivers of success that can help small businesses improve visibility and performance.

Data
Source: Yelp Open Dataset (filtered to PA coffee shops)
Augmentation:
Census data (income, demographics)
College presence by ZIP code
Methods

We compare four modeling approaches:

Baseline OLS Regression
Ridge Regression (with interaction features)
XGBoost (gradient boosting)
Random Forest
Results

Ridge Regression (with interactions) achieved the best balance:
Strong predictive performance (R² ≈ 0.63)
Low overfitting
Interpretable coefficients
XGBoost achieved the highest accuracy but showed signs of overfitting
Random Forest improved over baseline but underperformed compared to Ridge

👉 Final model: Ridge Regression with interaction terms

Key Insights
Both business features (categories, hours, amenities) and local context (income, college presence) matter
Interaction effects are important (e.g., hours × neighborhood characteristics)
Simple linear models miss important structure without feature engineering
