# Churn Prediction Model Card

## 1. Intended Use
* **Primary Use Case:** To predict which active D2C customers are at high risk of churning within the next 60 days.
* **Primary Users:** The marketing and customer retention teams.

## 2. Data Used
* **Source:** `rfm_modeling_snapshot.csv` merged with `churn_labels.csv`
* **Features:** Historical order behavior, web events, and support tickets. 
* **Leakage Prevention:** Only features occurring *strictly before* the snapshot date were used. The target window (`churn_next_60d`) was isolated.

## 3. Model Approach
* **Baseline:** Logistic Regression.
* **Final Model:** Random Forest Classifier (balanced class weights).

## 4. Performance & Thresholding
* **Evaluation:** The model achieved ~86% Recall and an ROC-AUC of ~0.86.
* **Top Drivers:** `recency_days`, `last_visit_days_ago`, and `monetary_180d` were the strongest indicators of churn.
* **Decision Threshold:** Lowered to `0.40`. In this context, a False Negative (losing a customer entirely) is significantly more expensive than a False Positive (sending a small discount).

## 5. Limitations & Ethical Risks
* **Limitations:** The model relies heavily on behavioral data; it cannot account for external market factors.
* **Ethical Risks:** If the model disproportionately targets specific demographics for discounts, it could inadvertently create unfair pricing tiers. 

## 6. When NOT to use
* Do not use this model on brand new customers with less than 30 days of tenure, as they lack sufficient behavioral history for accurate predictions.