# <p align="center">Diabetes Screening Prediction (Learning Project)</p>

This is a learning project, not a medical tool. Do not use its predictions for screening, diagnosis, or treatment decisions.

## Project Overview

This repository predicts a binary diabetes screening outcome (`1` = positive, `0` = negative) from historical tabular data (`diabetes_screening.csv`) and compares a simple logistic regression model against a majority-class baseline on unseen test data.

## Files in This Repository

- `diabetes_screening_prediction.ipynb`: End-to-end Jupyter notebook covering exploration, cleaning, 80/20 stratified train/test splitting, baseline vs. logistic regression training, evaluation, and plain-language interpretation.
- `README.md`: Project overview, reproduction steps, comparison table, and limitations.
- `diabetes_screening.csv`: Place your copy of the task dataset in the same folder before running the notebook.

## How to Run

1. Install dependencies: `pip install pandas numpy scikit-learn jupyter`
2. Place `diabetes_screening.csv` in the repository root folder (or upload it to Google Colab).
3. Open `diabetes_screening_prediction.ipynb` and run all cells from top to bottom.

## Data Cleaning & Validation

- Biologically impossible `0` readings in clinical measurement columns (glucose, blood pressure, skin thickness, insulin, BMI) are replaced with `NaN`.
- The data is split 80/20 into training and test sets using stratified sampling (`random_state=42`) so the test set remains completely unseen during fitting.
- Median imputation (`SimpleImputer(strategy="median")`) and standardization (`StandardScaler()`) sit inside a scikit-learn `Pipeline`, so statistics are learned from `X_train` only.

## Side-by-Side Test Results

Update the placeholders below after running the notebook on your local copy of `diabetes_screening.csv`:

| Model | Test Accuracy | Test Recall (Class 1) | Confusion Matrix `[[TN, FP], [FN, TP]]` |
| --- | --- | --- | --- |
| Baseline (most frequent class) | Run notebook | Run notebook | Run notebook |
| Logistic Regression | Run notebook | Run notebook | Run notebook |

## Plain-Language Summary & Fairness Risk

- The majority-class baseline predicts `0` for every record, so its recall on positive cases is `0.000` even when overall accuracy looks reasonable on an imbalanced dataset.
- Logistic regression uses standardized screening measurements to identify positive cases (increasing true positives and recall), trading off some false positives.
- **Fairness and error risk:** Historical clinic datasets often over-represent certain age brackets, clinics, or demographic groups, and skipped lab measurements (such as insulin) are rarely missing at random. As a result, recall can be lower for underrepresented groups or people with incomplete records.

This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes.
