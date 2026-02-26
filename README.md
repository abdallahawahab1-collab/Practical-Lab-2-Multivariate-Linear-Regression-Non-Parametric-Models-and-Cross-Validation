# Practical Lab 2 – Diabetes Regression & Screening

## Overview

This project builds and evaluates multiple machine learning models to
predict **diabetes disease progression one year after baseline** using
the Scikit-Learn Diabetes dataset.

The notebook includes: - Univariate Polynomial Regression (BMI only) -
Multivariate Polynomial Regression - Decision Trees (Regression) -
k-Nearest Neighbors (Regression) - Logistic Regression (Classification
framing for screening)

The dataset is loaded directly from: `sklearn.datasets.load_diabetes()`

------------------------------------------------------------------------

## Objective

Build a predictive model that can be used as a **screening tool** to
identify patients at higher risk of disease progression.

------------------------------------------------------------------------

## Evaluation Metrics

### Regression Metrics

-   R² (Variance Explained)
-   MAE (Mean Absolute Error)
-   MAPE (Mean Absolute Percentage Error)

### Classification Metrics (Screening)

-   Accuracy
-   F1 Score
-   ROC-AUC

------------------------------------------------------------------------

## Train / Validation / Test Split

-   Train: 75%
-   Validation: 10%
-   Test: 15%
-   Random State: 42

------------------------------------------------------------------------

## How to Run

### 1️⃣ Create Virtual Environment (Recommended)

``` bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate    # Windows
```

### 2️⃣ Install Requirements

``` bash
pip install -r requirements.txt
```

### 3️⃣ Launch Notebook

``` bash
jupyter notebook
```

Open: `Practical_Lab_2_Diabetes_Regression_Submission.ipynb`

------------------------------------------------------------------------

## Key Findings

-   BMI alone explains part of disease progression but is insufficient.
-   Multivariate Polynomial (degree 2) provided the best regression
    performance.
-   Logistic Regression achieved strong AUC (\~0.83) for screening
    classification.

------------------------------------------------------------------------

## Limitations

-   Dataset features are standardized (coefficients are not raw clinical
    units).
-   Model is predictive, not causal.
-   Real-world deployment would require calibration and external
    validation.

------------------------------------------------------------------------

## Author

Abdalla Mohamed
