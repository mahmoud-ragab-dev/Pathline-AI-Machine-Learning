# Data Preprocessing – Loan Prediction Dataset

## Project Overview
This project focuses on cleaning and preparing a Loan Prediction dataset before applying Machine Learning algorithms.

## Dataset Description
The dataset contains 614 records and 13 columns describing loan applicants, including income, education, employment status, credit history, and loan status.

## Objectives
- Inspect dataset structure and data types.
- Detect duplicate records.
- Identify missing values.
- Separate numerical and categorical features.
- Handle missing values using appropriate imputation techniques.
- Analyze class imbalance.
- Prepare clean data for Machine Learning.

## Data Preprocessing Steps

1. **Data Inspection:** Examined dataset information, dimensions, and data types.
2. **Duplicate Detection:** Checked for duplicate records while excluding Loan_ID. No duplicates were found.
3. **Missing Values:** Identified missing values in different columns.
4. **Feature Separation:** Separated numerical and categorical columns.
5. **Missing Value Handling:** Used Median for numerical features and Mode for categorical features.
6. **Class Imbalance:** Analyzed the distribution of approved and rejected loans and used stratified splitting.

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Results
- Dataset size: 614 records.
- Number of columns: 13.
- Duplicate records: 0.
- Missing values were identified and handled.
- Stratified splitting preserved the target class distribution.

## What I Learned
- Data cleaning and preparation.
- Handling missing values.
- Numerical and categorical feature processing.
- Understanding class imbalance.
- Preparing datasets for Machine Learning.

**Status:** Completed
