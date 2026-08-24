# Jamboree Education — Graduate Admission Prediction

## Problem Statement

Jamboree Education helps students prepare for and apply to graduate programs abroad. This project analyzes applicant profiles to understand which factors are associated with their estimated **Chance of Admit** and builds a linear regression model to predict that probability.

The analysis focuses on three questions:

* Which applicant factors are most strongly associated with Chance of Admit?
* How are the applicant variables related to one another?
* Can a regression model provide reliable estimates of admission probability?

The ultimate goal is to use the model as a **decision-support tool** that can help students understand their profile, identify areas for improvement, and set more realistic expectations.

---

## Dataset

* **Dataset:** Jamboree Graduate Admission Dataset
* **Domain:** Education Analytics
* **Observations:** 500 applicants
* **Features:** 7 predictive variables
* **Target:** Chance of Admit
* **Target range:** 0–1

The predictors include GRE Score, TOEFL Score, University Rating, SOP, LOR, CGPA, and Research Experience. The `Serial No.` identifier was removed before modeling.

---

## Methodology

The analysis follows a complete machine learning workflow:

* Dataset understanding and descriptive statistics
* Data quality checks
* Missing-value and duplicate detection
* Exploratory Data Analysis
* Feature-target relationship analysis
* Correlation analysis
* Train-test split
* Ordinary Least Squares (OLS) Linear Regression
* Model coefficient and statistical significance analysis
* Linear regression assumption diagnostics
* Residual analysis
* Goldfeld-Quandt test for homoscedasticity
* Shapiro-Wilk test and Q-Q plot for residual normality
* Variance Inflation Factor (VIF) for multicollinearity
* Model performance evaluation using MAE, RMSE, R², and Adjusted R²
* Ridge and Lasso regression comparison

The dataset was divided into **80% training data and 20% test data**, using `random_state=42` for reproducibility.

---

## Key Findings

### 1. Academic performance is strongly associated with admission probability

CGPA has the strongest pairwise correlation with Chance of Admit at approximately **0.88**, followed by GRE Score (~0.81) and TOEFL Score (~0.79).

### 2. Research experience and LOR strength matter

Students with research experience show higher median admission chances, while stronger LOR ratings are positively associated with Chance of Admit. Both variables also have statistically significant coefficients in the OLS model.

### 3. University Rating and SOP require careful interpretation

Both variables show positive trends during EDA, but their individual coefficients are not statistically significant in the multivariate OLS model. This may be influenced by their relationships with other predictors rather than indicating that they are irrelevant.

### 4. The model generalizes well

The baseline Linear Regression model achieved:

| Metric      |  Train |   Test |
| ----------- | -----: | -----: |
| MAE         | 0.0425 | 0.0427 |
| RMSE        | 0.0594 | 0.0609 |
| R²          | 0.8211 | 0.8188 |
| Adjusted R² | 0.8179 | 0.8051 |

The very small gap between training and test performance indicates no meaningful evidence of overfitting. The model explains approximately **82% of the variation in Chance of Admit on unseen data**.

### 5. Regularization did not meaningfully improve the model

Ridge and Lasso produced almost identical results to the baseline Linear Regression model. Lasso achieved a marginally higher test R² of approximately **0.8192**, but the improvement was not practically meaningful.

Therefore, the simpler and more interpretable **Linear Regression model was selected as the final model**.

### 6. Model assumptions reveal an important limitation

The residuals showed no major systematic nonlinearity, and the Goldfeld-Quandt test found no statistically significant evidence of heteroscedasticity.

However, the Shapiro-Wilk test and Jarque-Bera statistic indicated that the residuals are **not normally distributed**. This limits the reliability of classical inferential procedures such as coefficient p-values and confidence intervals, although it does not prevent the model from having useful predictive performance.

---

## Business Recommendations

* Use the model as a **guidance and decision-support tool**, rather than presenting the predicted probability as a guaranteed admission outcome.
* Use predicted results to help counselors identify weaker areas in an applicant's profile and suggest targeted improvements.
* Consider research experience as an additional counseling dimension, particularly for students interested in research-oriented programs.
* Continue using SOP and LOR quality as counseling touchpoints even though their individual coefficient significance is affected by correlations with other variables.
* Collect richer applicant information—including target university/program, work experience, publications, GRE subsection scores, application year, and regional context—to build more granular models over time.

---

## Limitations

* The dataset contains only 500 observations and may not represent all applicant populations or admission contexts.
* The data represents a historical applicant pool and may not generalize perfectly to future applicants or institutions.
* `Chance of Admit` is an estimated continuous probability rather than an observed admitted/rejected outcome.
* Residuals are not normally distributed, limiting classical statistical inference.
* Correlation does not imply causation.
* Important admission factors such as program-specific requirements, application timing, detailed recommendation quality, and other contextual variables are not included.
* The model should therefore be treated as a probabilistic guidance tool rather than a definitive admission predictor.

---

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Scikit-learn
* Statsmodels

---

## Repository Structure

```text
jamboree-admission-prediction/
├── README.md
├── requirements.txt
├── data/
│   └── Jamboree_Admission.csv
├── notebooks/
│   └── analysis.ipynb
└── results/
    └── findings_summary.txt
```

---

## Getting Started

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Open the notebook inside the `notebooks` directory and run all cells.

---

## About This Project

This project was completed as part of my Machine Learning learning journey to understand how **linear regression moves beyond prediction into interpretation and statistical reasoning**.

Rather than treating the model as a black box, the analysis examines feature relationships, coefficient significance, regression assumptions, residual behavior, multicollinearity, and generalization performance before selecting the final model.

The final Linear Regression model provides a strong and interpretable baseline for estimating admission probability, while the limitations highlight why such predictions should support — not replace — informed admission counseling.
