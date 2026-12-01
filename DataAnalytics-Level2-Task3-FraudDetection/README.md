# Level 2 - Task 3: Fraud Detection Using Machine Learning

## Overview

This project was completed as part of the Oasis Infobyte (OIBSIP) Data Analytics Internship. It focuses on detecting fraudulent financial transactions using machine learning techniques while addressing the challenge of class imbalance.

## Objective

To develop and evaluate machine learning models that identify fraudulent transactions, handle class imbalance using SMOTE, and compare model performance using Precision, Recall, F1-Score, and AUC-ROC.

## Dataset

- **Dataset Name:** Credit Card Fraud Detection
- **Source:** Kaggle
- **Total Transactions:** 284,807
- **Original Dataset Columns:** 31
- **Non-Fraudulent Transactions:** 284,315
- **Fraudulent Transactions:** 492
- **Fraud Percentage:** 0.173%
- **Target Variable:** Class

[Download Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset is not included in this repository due to its large file size.

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Jupyter Notebook

## Project Workflow

1. Import Required Libraries
2. Dataset Loading and Inspection
3. Class Imbalance Analysis
4. Exploratory Data Analysis (EDA)
5. Transaction Amount Distribution
6. Time-of-Day Analysis
7. Discussion on Accuracy in Imbalanced Datasets
8. Feature Selection
9. Stratified Train-Test Split (80:20)
10. Feature Scaling using StandardScaler
11. Handling Class Imbalance using SMOTE
12. Logistic Regression Model Training
13. Random Forest Classifier Training
14. Model Evaluation
15. Confusion Matrix Visualization
16. ROC Curve and AUC Comparison
17. Model Performance Comparison
18. Precision vs. Recall Trade-Off
19. Feature Importance Analysis
20. Scalability Discussion

## Handling Class Imbalance

The original dataset contains only 0.173% fraudulent transactions, making it highly imbalanced.

SMOTE (Synthetic Minority Over-sampling Technique) was applied exclusively to the training dataset to balance the classes and prevent data leakage.

| Transaction Class | Before SMOTE | After SMOTE |
|---|---:|---:|
| Non-Fraud | 227,451 | 227,451 |
| Fraud | 394 | 227,451 |
| Total | 227,845 | 454,902 |

The original testing dataset was retained without oversampling to ensure reliable model evaluation.

## Machine Learning Models

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 5.78% | 87.10% |
| Recall | 91.84% | 82.65% |
| F1-Score | 10.88% | 84.82% |
| AUC-ROC | 0.9708 | 0.9685 |

Random Forest achieved a better balance between Precision and Recall, while Logistic Regression achieved higher Recall and a slightly higher AUC-ROC score.

## Key Findings

- The dataset is highly imbalanced, with only 0.173% fraudulent transactions.
- Fraudulent transactions have a higher mean transaction amount but a lower median amount than non-fraudulent transactions.
- Fraudulent transactions show noticeable peaks around relative hours 2 and 11.
- Accuracy alone is misleading when evaluating highly imbalanced datasets.
- Logistic Regression detects more fraudulent transactions but generates more false positives.
- Random Forest achieves a significantly higher Precision and F1-Score at the evaluated classification threshold.

## Feature Importance Analysis

The Random Forest model identified the following as the five most important features:

- V14
- V10
- V4
- V12
- V17

These features are anonymized PCA-transformed variables, so their original real-world meanings cannot be directly interpreted.

## Scalability Discussion

To support one million transactions per hour, the following strategies were proposed:

- Real-time transaction processing using Apache Kafka.
- Distributed processing using Apache Spark.
- Cloud deployment with automatic resource scaling.
- Efficient batch prediction.
- Regular model retraining.
- Continuous performance and data drift monitoring.

Actual processing capacity must be verified through load testing before production deployment.

## Project Files

| File Name | Description |
|---|---|
| `Fraud Detection.ipynb` | Complete fraud detection implementation |
| `README.md` | Project documentation |

## How to Run the Project

1. Download the dataset from the provided Kaggle link.
2. Extract the `creditcard.csv` file.
3. Place the dataset in the same folder as the Jupyter Notebook.
4. Install the required Python libraries.
5. Open `Fraud Detection.ipynb` in Jupyter Notebook.
6. Run all cells sequentially.

## Key Learnings

- Handling highly imbalanced datasets
- Exploratory Data Analysis
- Stratified train-test splitting
- Feature scaling and SMOTE oversampling
- Classification model development
- Model evaluation and comparison
- Precision and Recall trade-off
- Feature importance analysis
- Scalability strategies for fraud detection

## Conclusion

- Successfully developed fraud detection models using Logistic Regression and Random Forest, handled class imbalance using SMOTE, and evaluated model performance using Precision, Recall, F1-Score, and AUC-ROC.
- Random Forest provided a better balance between Precision and Recall at the current classification threshold. Identified important features and discussed scalability strategies for real-time fraud detection.

## Internship Details

- **Organization:** Oasis Infobyte
- **Internship Track:** Data Analytics
- **Level:** 2
- **Task:** 3
- **Project:** Fraud Detection Using Machine Learning
