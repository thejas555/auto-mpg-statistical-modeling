# Auto MPG Statistical Modeling & Regression Analysis

Statistical modeling and inferencing analysis of automobile fuel efficiency (`mpg`) using the classic Auto MPG dataset (398 vehicles produced between 1970 and 1982).

## Project Overview

This repository explores the physical, engineering, and temporal factors driving vehicle fuel economy through exploratory data analysis, systematic Ordinary Least Squares (OLS) regression modeling, multicollinearity diagnostics, assumption testing, and prediction uncertainty quantification.

### Key Highlights
- **Data Exploration & Preparation:** Distribution and correlation analysis (Pearson & Spearman), IQR outlier auditing, zero-leakage cylinder-grouped median imputation for the 6 missing `horsepower` values, and one-hot encoding of `origin` (`europe` as reference category).
- **Model Progression:** Compares five OLS specifications—Simple Linear (`weight`), Full Linear, VIF-Reduced Parsimonious Linear (`Max VIF < 3.1`), Quadratic `weight`, and Log-Linear (`ln(mpg)`).
- **Validation & Diagnostics:** Evaluated via an 80/20 holdout split, 5-fold cross-validation, Jacobian-adjusted AIC/BIC, Shapiro-Wilk normality test, Breusch-Pagan homoscedasticity test, Durbin-Watson statistic, and Cook's distance.
- **Best Model (`ln(mpg)`):** Achieves `R² = 0.876` (`Adjusted R² = 0.874`), lowest test RMSE (`2.42 mpg`), and satisfies OLS normality (`Shapiro-Wilk p = 0.249`) and homoscedasticity assumptions, with 95% confidence and prediction intervals.

## Repository Contents

| File | Description |
| --- | --- |
| `SMI_Assignment.ipynb` | Complete Jupyter Notebook with EDA, modeling, diagnostics, and insights |
| `mpg.csv` | Auto MPG dataset (398 rows, 9 features) |
| `SMI_Assignment.md` | Structured markdown reference of the problem specification |
| `SMI_Assignment.pdf` | Original assignment brief |

## Dataset Features

- **Target:** `mpg` (miles per gallon)
- **Predictors:** `cylinders`, `displacement`, `horsepower`, `weight`, `acceleration`, `model_year`, `origin` (`usa`, `europe`, `japan`), `name` (excluded from modeling)

## Getting Started

1. Clone the repository and navigate to the project directory:
   ```bash
   git clone <repo-url>
   cd auto-mpg-statistical-modeling
   ```
2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
   ```
3. Launch and run the notebook:
   ```bash
   jupyter notebook SMI_Assignment.ipynb
   ```
