# Statistical Modelling & Regression Analysis — Wine Quality & Hip Fracture Prediction

> **MSc Data Science | Kingston University**
> Individual assignment | My work throughout

---

## Overview

This assignment applies regression and statistical modelling techniques in R across two real-world datasets, covering both continuous outcome prediction and binary classification using logistic regression.

---

## Question 1 — Red Wine Quality Prediction (Multiple Linear Regression)

### Objective
Investigate whether 11 physicochemical properties of red wine can predict expert quality ratings.

### Dataset
1,599 red wine samples | 11 predictor variables | no missing values  
Quality scores range from 3.1 to 8.9 (mean ≈ 6.1)

### Key Findings
- **Alcohol** (r ≈ 0.45) and **volatile acidity** (r ≈ −0.36) were the strongest predictors of quality
- Residual sugar, pH, and free SO₂ showed negligible correlation
- Full model built using all 11 predictors as baseline
- **Backward elimination (AIC)** reduced to a **final model of 8 predictors**
- Final model: Adjusted R² ≈ 0.318 — explains 32% of variation in quality
- **Test-set performance (75/25 split):** RMSE = 0.714 | Test R² = 0.285
- Residual diagnostics confirmed assumptions reasonably satisfied (VIF range: 1.26–2.14, no multicollinearity)

### Final Model Predictors
| Predictor | Effect on Quality |
|---|---|
| Alcohol | Strong positive |
| Sulphates | Positive |
| Volatile acidity | Negative |
| Chlorides | Negative |
| Total SO₂ | Negative |
| pH | Negative |
| Citric acid | Weak negative (borderline) |
| Free SO₂ | Weak positive (borderline) |

### Techniques
- Exploratory Data Analysis (EDA) and correlation analysis
- Scatterplot matrix (5 strongest predictors)
- Multiple linear regression (full and reduced model)
- Backward elimination using AIC for model selection
- Residual diagnostics: Residuals vs Predicted plot, Residual Distribution histogram
- VIF (Variance Inflation Factor) multicollinearity check
- 75/25 train-test split for predictive validation
- Actual vs Predicted plot

---

## Question 2 — Hip Fracture Prediction (Logistic Regression)

### Objective
Predict hip fracture risk using bone mineral density (BMD) and patient characteristics.

### Key Findings
- **BMD is the dominant predictor** — patients with lower BMD are significantly more likely to fracture
- Welch t-test: mean BMD 0.85 (no fracture) vs 0.62 (fracture), t = 11.72, p < 0.001
- Simple logistic regression: β = −15.79, p < 0.001
- Full model tested 7 predictors: BMD, age, sex, weight, height, waiting time, medication use
- **Backward AIC selection** reduced to **3-predictor best model**: BMD, height, medication use
- Final model AIC: 114.7 vs full model AIC: 120.9
- BMD: β = −19.04, p < 0.001 | Height: OR ≈ 1.08 per cm | Medication: OR ≈ 0.27
- **Hosmer-Lemeshow goodness-of-fit test**: p = 0.767 — model fits well
- Example prediction: patient with BMD = 0.70, height = 160 cm, on medication → fracture probability ≈ 19%

### Techniques
- Simple and multiple logistic regression
- Welch two-sample t-test
- Backward stepwise AIC model selection
- Odds ratios and 95% confidence intervals
- Hosmer-Lemeshow goodness-of-fit test
- Individual fracture probability prediction

---

## Tools & Technologies

- R (statistical computing)
- ggplot2 (data visualisation)
- Base R regression and statistical test functions

---

MSc Data Science, Kingston University, London
