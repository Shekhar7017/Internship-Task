# Elevate Labs AI & ML Internship — Task 3: Linear Regression

## Objective
Implement and understand simple and multiple linear regression.

## Dataset
California Housing dataset from Scikit-learn. It downloads on the first notebook run and is saved as `dataset/california_housing.csv`. The target `MedHouseVal` is measured in units of $100,000.

## Notebook contents
- Dataset loading and exploration
- Feature and target selection
- Train-test split
- Simple Linear Regression using `MedInc`
- Regression-line visualization and coefficient interpretation
- Multiple Linear Regression using all input features
- MAE, MSE, R² and RMSE evaluation
- Coefficient interpretation
- Actual-vs-predicted and residual plots
- Correlation-based multicollinearity inspection
- Regression assumptions
- Export predictions, coefficients and metrics
- Answers to all eight internship interview questions

## Folder structure
```text
Task-3-Linear-Regression/
├── dataset/
├── images/
├── notebooks/
│   └── linear_regression.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Run
1. Open this folder in VS Code.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/linear_regression.ipynb`.
4. Select a Python kernel and run all cells from top to bottom.

Internet is needed on the first run to download the dataset. Later runs use the local CSV.

## Generated outputs
- `dataset/california_housing.csv`
- `dataset/linear_regression_predictions.csv`
- `dataset/multiple_regression_coefficients.csv`
- `dataset/model_evaluation_metrics.csv`

## Notes
- The train-test split uses a fixed random seed.
- The test set is held out from model fitting.
- Coefficients describe associations, not causal effects.
- Correlation is only an initial multicollinearity check.
- Metric values are generated when the notebook runs; they are not hard-coded.
