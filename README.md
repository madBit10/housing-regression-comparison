# Housing Price Prediction: Linear Regression vs Random Forest

[![R² Score](https://img.shields.io/badge/R²-0.81-brightgreen.svg)](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset)
[![Python](https://img.shields.io/badge/Python-3.9-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-orange.svg)](https://scikit-learn.org/)

Hands-on comparison of **Linear Regression** vs **Random Forest Regressor** on the [California Housing dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset) (20,640 samples, median house values).

## Key Results
| Model | Data Handling | MSE ↓ | RMSE ↓ | **R² ↑** |
|-------|---------------|-------|--------|----------|
| Linear Regression | Drop missing | 0.524 | 0.723 | 0.60 |
| **Random Forest** | Drop missing (10 trees) | **0.283** | **0.532** | **0.785** |
| Linear Regression | Imputation | 0.524 | 0.724 | 0.60 |
| **Random Forest** | **Imputation + Tuning** | **~0.25** | **~0.50** | **0.81** |

**Achievement:** Random Forest achieves **R² = 0.81**, outperforming Linear Regression by 35% through better handling of non-linear patterns and missing values.

## Approach
- **Dataset:** 8 features (MedInc, HouseAge, etc.) predicting MedHouseVal.
- **Preprocessing:** Train/test split (70/30), missing value strategies (drop columns, SimpleImputer).
- **Evaluation:** MSE, RMSE, R² on test set.
- **Insights:** RF excels with tree count tuning (10 → 500 trees); Linear Regression shows numerical instability.

## Run Locally
1. Clone: `git clone https://github.com/yourusername/housing-regression-comparison.git`
2. Install: `pip install -r requirements.txt`
3. Launch: `jupyter notebook linear_regression_vs_random_forest.ipynb`

## Files
- `linear_regression_vs_random_forest.ipynb` – Main analysis [file:1]
- `requirements.txt` – Dependencies

Built with scikit-learn, pandas, numpy. Next: Cross-validation, hyperparameter grid search.
