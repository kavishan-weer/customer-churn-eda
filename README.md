# Customer Churn Analysis - EDA Project

A comprehensive exploratory data analysis project for customer churn prediction using machine learning preprocessing techniques.

## Project Overview

This project demonstrates a complete data preprocessing pipeline for customer churn analysis, including:
- Missing value handling
- Outlier detection and treatment
- Feature binning and encoding
- Feature scaling and normalization

## Dataset

The project uses a customer churn dataset with features including:
- Customer demographics (Age, Gender, Geography)
- Account information (CreditScore, Tenure, Balance)
- Product usage (NumOfProducts, HasCrCard, IsActiveMember)
- Financial data (EstimatedSalary)
- Target variable (Exited - churn indicator)

## Notebooks

1. **0_handle_missing_values.ipynb** - Data cleaning and missing value imputation
2. **1_handling_outliers.ipynb** - Outlier detection using statistical methods
3. **2_feature_binning.ipynb** - Credit score binning and categorical feature creation
4. **3_feature_encoding.ipynb** - One-hot encoding for nominal and label encoding for ordinal variables
5. **4_feature_scaling.ipynb** - StandardScaler normalization for numerical features

