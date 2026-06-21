# Drug Delivery Analysis: Machine Learning Modeling

This repository contains a comprehensive analysis and machine learning modeling for drug delivery dissolution profiles. The project focuses on predicting drug release characteristics and modeling traditional kinetic parameters using both classical curve-fitting and advanced machine learning algorithms.

## Project Overview

The core objective of this project is to analyze synthetic drug dissolution datasets with different structural categorizations (Immediate Release (IR), Sustained Release (SR), and Delayed Release (DR)) and apply various modeling techniques to extract meaningful parameters and predict drug release over time.

### Phases of Analysis

1. **Phase 1: Data Preparation and Exploratory Data Analysis (EDA)**
   - Loading and verifying synthetic dataset containing 2000 formulations.
   - Categorizing data into Immediate (IR), Sustained (SR), and Delayed (DR) release profiles.
   - Visualizing dissolution profiles over different time points (0 to 480 minutes).
   - Performing EDA on Active Pharmaceutical Ingredient (API) percentages, polymer percentages, and filler percentages.

2. **Phase 2: Traditional Kinetic Modeling (Weibull)**
   - Applying the traditional Weibull model to extract kinetic parameters ($a$ - scale parameter, and $b$ - shape parameter) from the dissolution curves using SciPy's `curve_fit`.
   - Evaluating model fits across the entire dataset.

3. **Machine Learning Modeling** (Implemented further in the notebook)
   - Utilizing state-of-the-art regressors such as Random Forest, AdaBoost, K-Nearest Neighbors, Support Vector Regressors, XGBoost, and LightGBM.
   - Using MultiOutputRegressor to predict complex dissolution profiles simultaneously across multiple time points.

## Repository Contents

* `drug_delivery_ml_full.ipynb`: The main Jupyter Notebook containing the full end-to-end data preparation, analysis, traditional modeling, and machine learning pipeline.
* `drug_delivery_dataset_full.csv`: The dataset containing drug formulation features (API, polymer, filler, protocol, etc.) and corresponding drug release percentage values at various time steps.
* `README.md`: This project documentation file.

## Requirements

The project uses Python 3. Ensure you have the following libraries installed to run the Jupyter Notebook:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost lightgbm
```

## Usage

1. Clone or download this repository.
2. Open `drug_delivery_ml_full.ipynb` using Jupyter Notebook or Jupyter Lab.
3. Ensure `drug_delivery_dataset_full.csv` is in the same directory as the notebook.
4. Run the cells sequentially to reproduce the analysis and model training results.
