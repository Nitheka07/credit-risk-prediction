# 💳 Credit Risk Prediction — ML Classification

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![Sklearn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-Classifier-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> A machine learning project to predict credit risk (loan default) using Logistic Regression, Random Forest, XGBoost, and KNN classifiers on the Credit Risk Dataset from Kaggle.

---

## 📌 Overview

Credit risk assessment is critical for financial institutions to minimize loan defaults. This project builds and compares **4 ML classification models** to predict whether a loan applicant is likely to default, using thorough data preprocessing, outlier treatment, and model evaluation.

---

## 📂 Dataset

- **Source:** [Credit Risk Dataset — Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- **Features include:** Age, Income, Loan Amount, Interest Rate, Loan Intent, Loan Grade, Credit History Length, Home Ownership, and more
- **Target:** `loan_status` (0 = Non-default, 1 = Default)

---

## 🔄 Workflow

### Step 1 — Exploratory Data Analysis
- Scatter plots coloured by loan status
- Age vs. Income, Loan Amount vs. Interest Rate analysis
- Higher income & age → lower default likelihood
- Higher loan amount & interest rate → higher default risk

### Step 2 — Handling Missing Values
- Identified missing values across all features
- Addressed obvious errors (unrealistic age/employment length values → NaN)
- Imputation using `SimpleImputer`

### Step 3 — Outlier Detection & Treatment
- Features treated: `person_age`, `person_income`, `loan_amnt`, `loan_int_rate`, `loan_percent_income`, `cb_person_cred_hist_length`
- Winsorization applied using `scipy.stats.mstats`

### Step 4 — Modelling
- Label encoding for categorical features
- Standard scaling / Robust scaling
- Train-test split
- 4 models trained and compared

---

## 🤖 Models

| Model | Type |
|-------|------|
| Logistic Regression | Linear Classifier |
| Random Forest | Ensemble (Bagging) |
| XGBoost | Ensemble (Boosting) |
| K-Nearest Neighbors (KNN) | Instance-based |

---

## 📊 Evaluation Metrics

- Accuracy
- ROC-AUC Score
- Confusion Matrix (for all 4 models)

---

## 🛠️ Libraries Used

```python
pandas, numpy, matplotlib, seaborn
scikit-learn, xgboost, scipy
```


---

## 🏷️ Tags

`Machine Learning` `Classification` `Credit Risk` `XGBoost` `Random Forest` `Logistic Regression` `KNN` `Python` `Scikit-Learn` `Data Preprocessing` `EDA`
