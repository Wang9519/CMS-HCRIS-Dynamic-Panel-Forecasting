## Hospital Operational Efficiency Data Exploration and Dynamic Panel Forecasting

**Data Source:** Centers for Medicare & Medicaid Services (CMS)— Healthcare Cost Report Information System (HCRIS).

[**View Interactive HTML Report**](https://Wang9519.github.io/CMS-HCRIS-Dynamic-Panel-Forecasting/)

### Overview

This repository presents a reproducible longitudinal forecasting pipeline benchmarking **Dynamic Two-Way Fixed Effects (TWFE)** panel regressions against machine learning and deep learning models (**Random Forest**, **XGBoost**, and **Multi-Layer Perceptron**) to forecast U.S. hospital Cost-to-Charge Ratios (CCR) and profit margins.

### Methodology & Design

-   **Temporal Train / Validation / Test Split:** Trained on 2011–2018 panel observations (`2011–2017` training  / `2018` validation for hyperparameter tuning) and evaluated out-of-sample on the 2019 target.
-   **Lagged Predictor Framework:** All models rely on observable $t-1$ and $t-2$ hospital characteristics and lagged CCR dynamics (`ccr_lag1`, `ccr_lag2`) to prevent look-ahead bias.
-   **Econometric & ML/DL Benchmark:** Dynamic TWFE (`fixest`) and Random Forest (`ranger`) in R; gradient-boosted trees (`xgboost`) and neural network (`Residual MLP`) modeling in Python.

### Repository Structure

-   `index.html` — Standalone interactive R Markdown report.
-   `Hospital_ccr_EDA_Forecasting.Rmd` — R Markdown source code for exploratory data analysis, geospatial mapping, TWFE estimation, and Random Forest tuning/evaluation.
-   `XGBoost_MLP_Modeling.ipynb` — Python Notebook implementing feature pre-processing, hyperparameter tuning, and out-of-sample evaluation for XGBoost and Multi-Layer Perceptron (PyTorch) models.
