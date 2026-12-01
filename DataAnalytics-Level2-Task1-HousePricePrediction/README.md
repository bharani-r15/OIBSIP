# Level 2 - Task 1: Predicting House Prices with Linear Regression

## Overview

This project was completed as part of the Oasis Infobyte (OIBSIP) Data Analytics Internship. The project focuses on predicting house prices using Linear Regression and identifying important factors associated with property prices.

## Objective

To build and evaluate a Linear Regression model that predicts house prices based on property features such as area, location, number of rooms, overall quality, and construction year.

## Dataset

- **Source:** Kaggle - House Prices: Advanced Regression Techniques
- **Total Records:** 1,460
- **Total Columns:** 81
- **Target Variable:** SalePrice

[Dataset Link](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Dataset Loading and Inspection
2. Exploratory Data Analysis (EDA)
3. Missing Value Analysis
4. Descriptive Statistics
5. Target Variable Distribution
6. Feature Selection
7. Missing Value Handling and One-Hot Encoding
8. Correlation Heatmap
9. Train-Test Split (80:20)
10. Linear Regression Model Training
11. Model Evaluation
12. Actual vs. Predicted Price Visualization
13. Residual Analysis
14. Coefficient Analysis
15. Ridge Regression and Model Comparison

## Model Performance

| Evaluation Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| MSE | 1,376,366,915.61 | 1,372,279,261.53 |
| RMSE | 37,099.42 | 37,044.29 |
| R² Score | 0.8206 | 0.8211 |

## Key Findings

- Overall quality and living area showed strong positive correlations with house prices.
- Property location plays an important role in predicting house prices.
- Garage capacity, basement area, and construction year are also relevant predictors.
- Linear Regression explained approximately 82.06% of the variation in house prices on the testing dataset.
- Ridge Regression achieved slightly better predictive performance than Linear Regression.

## Project Files

- `House Price Prediction.ipynb` - Complete analysis and machine learning implementation.
- `train.csv` - House price dataset (available from Kaggle).
- `README.md` - Project documentation.

## Conclusion

Successfully developed and evaluated a Linear Regression model for house price prediction. Performed data preprocessing, feature selection, visualization, and coefficient analysis to identify important predictors. Ridge Regression was also implemented as a regularized alternative and achieved slightly better performance.

## Internship Details

- **Organization:** Oasis Infobyte
- **Internship Track:** Data Analytics
- **Level:** 2
- **Task:** 1
- **Project:** Predicting House Prices with Linear Regression
