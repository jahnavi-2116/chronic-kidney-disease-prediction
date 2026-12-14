# Chronic Kidney Disease Early Detection with Machine Learning

Team project for CIS 635 Knowledge Discovery and Data Mining, Grand Valley State University. Three team members; see the report for authors.

## Problem
Chronic kidney disease (CKD) is often found late, when dialysis or a transplant is the only option. Early detection from routine clinical tests allows treatment with medication, diet and lifestyle changes. This project asks which machine learning models predict CKD best from those tests.

## Data
Public CKD dataset from Kaggle: 400 patient records with 25 clinical features, such as blood pressure, blood urea, serum creatinine, hemoglobin and packed cell volume.

## Approach
1. **Cleaning:** fixed inconsistent labels and types, converted numeric fields, and imputed missing values.
2. **EDA:** distributions, correlations and class balance, with Matplotlib, Seaborn and Plotly.
3. **Models:** KNN, Decision Tree, Random Forest, Gradient Boosting and XGBoost.
4. **Evaluation:** test accuracy, confusion matrices and classification reports (precision, recall, F1).

## Results (test accuracy, from the notebook)
| Model | Test accuracy |
|---|---|
| Random Forest | 99.2% |
| XGBoost | 99.2% |
| Gradient Boosting | 98.3% to 99.2% |
| Decision Tree | 94.2% to 96.7% |
| KNN | 67.5% |

Tree-based ensembles clearly beat distance-based KNN on this mixed clinical data. With only 400 records, these results should be confirmed with cross-validation and an outside dataset.

## Files
- `notebooks/ckd_prediction.ipynb`: cleaning, EDA and models
- `reports/CKD_Prediction_Report.pdf`: final report

## Tools
Python, Pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Seaborn, Plotly
