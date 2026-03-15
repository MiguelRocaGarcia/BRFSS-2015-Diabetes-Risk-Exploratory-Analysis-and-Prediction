# BRFSS 2015: Diabetes Risk Exploratory Analysis and Prediction

Exploratory data analysis and logistic regression modeling using CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015 data to study health indicators and predict diabetes risk.

## Overview

This project uses the 2015 BRFSS survey data to explore relationships between health behaviors, demographics, and chronic conditions, with a focus on diabetes. The workflow consists of (1) loading and cleaning the raw CDC data, (2) exploratory analysis and visualization, and (3) building a logistic regression model with feature selection to predict diabetes status. The pipeline demonstrates data cleaning, EDA, and interpretable binary classification.

## Data Source

- **CDC BRFSS 2015**: [LLCP2015XPT.zip](https://www.cdc.gov/brfss/annual_data/2015/files/LLCP2015XPT.zip) — raw SAS transport file (not stored in this repo).
- **Related reference**: [Diabetes Health Indicators Dataset (Kaggle)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset) — similar derived dataset for comparison.

Raw data is not included in the repository. Instructions for obtaining and placing the data are in **How to run** below.

## Repository Structure

| File | Description |
|------|-------------|
| `01_brfss_exploratory_analysis.ipynb` | Load raw BRFSS data, feature selection, cleaning, EDA (distributions, missing values, correlations, relationships, outliers), and export of cleaned dataset. |
| `02_diabetes_risk_logistic_regression.ipynb` | Load cleaned data, exploratory relationships, logistic regression with forward/backward selection, and model evaluation. |
| `README.md` | This file. |
| `.gitignore` | Excludes data files, checkpoints, and cache. |

**Note on paths:** Notebook content and paths are unchanged. The first notebook expects `LLCP2015.XPT` in the **same folder** as the notebook and writes `BRFSS2015_cleaned.csv` there. The second notebook expects the cleaned CSV at `../Part 1/BRFSS2015_cleaned.csv`. To run the pipeline, use a folder layout that matches these paths (e.g. a parent directory containing both `Part 1/` and `GitHub Code/`, with the first notebook run from `Part 1/` or the XPT and CSV placed so the relative paths resolve).

## How to Run

1. **Environment:** Python 3 with pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn, and scipy.
2. **Get the data:** Download [LLCP2015XPT.zip](https://www.cdc.gov/brfss/annual_data/2015/files/LLCP2015XPT.zip), unzip, and place `LLCP2015.XPT` where the first notebook can read it (same directory as `01_brfss_exploratory_analysis.ipynb` if you run it from `GitHub Code/`, or in `Part 1/` if you keep the original layout).
3. **Run notebook 1:** Load and clean the data; this produces `BRFSS2015_cleaned.csv`. Save it so the path `../Part 1/BRFSS2015_cleaned.csv` from the second notebook points to this file (e.g. put the CSV in a folder named `Part 1` one level above the folder containing the second notebook).
4. **Run notebook 2:** Open `02_diabetes_risk_logistic_regression.ipynb` and run all cells to reproduce the modeling and evaluation.

## Results

### Exploratory Analysis (Notebook 1)

- **Dataset:** After cleaning and filtering (e.g. BMI 16–45, selected health and demographic variables), the analysis uses on the order of hundreds of thousands of rows and 22 features aligned with the Diabetes Health Indicators schema (e.g. Diabetes, HighBP, HighChol, BMI, PhysActivity, Sex, Age, Education, Income).
- **Main steps:** Feature selection from raw BRFSS, mapping of codes to readable categories, handling of missing and sentinel values (e.g. mental/physical health days), and removal of extreme BMI outliers.
- **Findings:** EDA covers distributions (categorical and continuous), missing-value patterns, correlations, and bivariate relationships (e.g. diabetes by BMI, high blood pressure, age, sex; heart disease and stroke; access to care and income). Visualizations support the choice of predictors and the need for cleaning.

### Model (Notebook 2)

- **Approach:** Logistic regression for binary diabetes outcome, with consideration of class imbalance, simple model (e.g. diabetes ~ BMI), and full models with forward and backward selection. Interaction terms are explored where appropriate.
- **Performance:** Final model achieves approximately **0.73 accuracy** and **AUC ~0.82** on the cleaned BRFSS 2015 data, with precision/recall trade-offs reported for the positive class.
- **Interpretation:** Selected predictors and interactions (e.g. BMI, high BP, age, sex, health access, lifestyle factors) are consistent with known risk factors for diabetes and support the use of BRFSS for risk profiling.

## Technologies

Python, pandas, NumPy, Matplotlib, Seaborn, statsmodels, scikit-learn, SciPy.
