# Zillow Home Valuation Pipeline (Team Project)

**Team project (3 people):** predicting a property's assessed tax value from **75,228 Zillow listings** (77,613 raw rows, 55 features), with an emphasis on a careful, leak-free pipeline.

## What we did

| Stage | Highlights |
|---|---|
| [Exploration and preprocessing](01_eda_and_preprocessing.ipynb) | Framed the business objective and success metric (MAE). Dropped identifiers and constant columns, removed 26 features above 50% missingness, removed rows with null targets or mostly missing features, imputed counts and indicators as 0 and continuous values with the median, re-encoded categoricals (land-use code, 3 counties) |
| [Modeling and feature engineering](02_modeling_and_feature_engineering.ipynb) | Linear, ridge, and LASSO baselines with 5×5 repeated cross-validation; engineered log square footage, square feet per room, and square feet per bath; forward selection; grid-searched regularization |

## Results

| Model | CV MAE (×$1K) | Test MAE (×$1K) |
|---|---|---|
| Linear regression | 171.20 ± 1.38 | — |
| LASSO (α = 0.1) | 171.18 ± 1.38 | — |
| **Ridge (α = 100), selected** | **171.18 ± 1.38** | **171.10** (R² = 0.39) |

**The honest takeaway:** test error matched cross-validation almost exactly, so the pipeline generalizes. But all three linear models landed at the same MAE, and the engineered features (all derived from square footage) added little. That pattern points to **underfitting**: home value depends on location and size in non-linear ways a linear model can't capture. The next step is tree ensembles (random forest, gradient boosting) and neighborhood-level external data.

---
<sub>Team project for Machine Learning Fundamentals (DX603), M.S. in Data Science and Artificial Intelligence, Boston University, Spring 2026. Dataset provided by the course (Zillow).</sub>
