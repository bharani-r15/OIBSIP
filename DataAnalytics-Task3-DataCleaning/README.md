# Task 3 - Data Cleaning Using Python

## Overview

This project was completed as part of the Oasis Infobyte (OIBSIP) Data Analytics Internship. It focuses on identifying and resolving data quality issues in a messy sales dataset using Python.

## Objective

To clean, preprocess, and standardize raw sales data by handling missing values, removing duplicates, correcting data types, and detecting outliers to prepare the dataset for further analysis.

## Dataset

- **Dataset Name:** Dirty Sales Data (Dirty Data Sample)
- **Source:** Kaggle
- **Dataset Creator:** Shiva Vashishtha
- **File Format:** Excel (.xlsx)

The dataset contains order IDs, customer segments, shipping modes, and sales values.

## Tools and Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process

### 1. Data Quality Assessment

- Inspected dataset structure, column names, and data types.
- Identified missing values, duplicate records, and numerical anomalies.
- Generated an initial data quality report.

### 2. Missing Value Handling

- Removed unnecessary header rows and records with missing Order IDs.
- Handled missing sales values based on the dataset structure.
- Avoided mean and median imputation to prevent introducing artificial sales values.

### 3. Duplicate Removal

- Identified duplicate records using `duplicated()`.
- Removed duplicate records using `drop_duplicates()`.

### 4. Data Standardization

- Renamed unnamed columns with meaningful names.
- Removed redundant subtotal columns.
- Standardized customer segment and shipping mode column names.

### 5. Outlier Detection

- Applied the Interquartile Range (IQR) method to detect potential outliers.
- Retained identified outliers because they may represent genuine sales transactions.

### 6. Data Type Correction

- Converted Order ID to string format.
- Converted sales columns to `float64`.
- Improved data consistency for further analysis.

### 7. Before vs. After Comparison

- Compared dataset structure before and after cleaning.
- Examined row counts, missing values, duplicate records, and data types.
- Documented important data cleaning decisions.

### 8. Export Cleaned Dataset

- Exported the cleaned dataset as `cleaned_sales_data.csv`.
- Verified the exported dataset using Pandas.

## Key Findings

- The original dataset contained structural and data quality issues.
- Missing values and duplicate records required appropriate handling.
- Column standardization and data type correction improved data consistency.
- Potential outliers were identified and retained to preserve potentially valid sales information.
- The cleaned dataset is better prepared for further analysis.

## Project Files

| File Name | Description |
|---|---|
| `Dirty_Data.xlsx` | Original sales dataset |
| `Cleaning Data.ipynb` | Complete data cleaning implementation |
| `cleaned_sales_data.csv` | Final cleaned dataset |
| `README.md` | Project documentation |

## Key Learnings

- Data quality assessment
- Missing value handling
- Duplicate detection and removal
- Data standardization
- Outlier detection using IQR
- Data type correction
- Exporting and validating cleaned datasets

## Conclusion

Successfully cleaned and preprocessed a messy sales dataset using Python, Pandas, and NumPy. Handled missing values, removed duplicates, standardized columns, corrected data types, and detected potential outliers. The resulting dataset has improved consistency and is better prepared for further analysis and visualization.

## Internship Details

- **Organization:** Oasis Infobyte
- **Internship Track:** Data Analytics
- **Level:** 1
- **Task:** 3
- **Project:** Data Cleaning Using Python
