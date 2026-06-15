# Part 3: Churn Prediction Model

## Project Overview
This repository contains Part 3 of the D2C Customer Churn Intelligence capstone. The objective is to build a machine learning pipeline that predicts 60-day customer churn risk using historical RFM and behavioral data.

## Repository Structure
* `churn_model.ipynb`: Data preparation, training of Baseline (Logistic Regression) and Stronger (Random Forest) models.
* `model.pkl`: The exported Random Forest classifier pipeline.
* `metrics.json`: Final performance metrics on the test split.
* `error_analysis.md`: Detailed breakdown of False Positives and False Negatives.
* `model_card.md`: Standardized documentation covering model limitations and intended use.
* `requirements.txt`: Required Python dependencies.

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Ensure `rfm_modeling_snapshot.csv` and `churn_labels.csv` are in the root directory.
3. Run all cells in `churn_model.ipynb`.