# Smartphone Price Prediction Using Machine Learning

##  Project Overview

This project focuses on predicting smartphone prices using machine learning models trained on a structured dataset of smartphone specifications.

The goal is to build a complete end-to-end regression pipeline that includes:

- Data exploration
- Feature engineering
- Data preprocessing
- Model training
- Model evaluation
- Model comparison

The project demonstrates practical machine learning engineering skills using Scikit-Learn pipelines and structured experimentation.

---

## Dataset Description

**Dataset:** Smartphone Specifications Dataset  
**Source:** Kaggle  

The dataset contains detailed information about various smartphones, including technical specifications and pricing information.

### Dataset Characteristics

- Contains both numerical and categorical features  
- Includes hardware specifications  
- Includes brand and release information  
- **Target variable:** Price  

### Example Features

- Brand name  
- Model name  
- Release year  
- Display size  
- Battery capacity  
- RAM  
- Storage  
- Camera resolution  
- Weight  
- Price (target variable)  

The dataset provides enough diversity in specifications to build predictive regression models.

---

## Exploratory Data Analysis (EDA)

Before modeling, the following steps were performed:

- Inspected dataset structure and data types  
- Checked for missing values  
- Reviewed summary statistics  
- Analyzed distribution of the target variable (price)  
- Measured skewness  
- Identified potential outliers  
- Examined feature correlations  

### Key Observation

The price distribution was right-skewed, which motivated applying a log transformation to improve model performance.

---

## Target Transformation

The target variable (price) was log-transformed to:

- Reduce skewness  
- Improve linear model stability  
- Make error distribution more uniform  

Predictions were later converted back to the original price scale for evaluation.

---

## Feature Engineering

Several new meaningful features were created to improve predictive performance:

- Battery capacity relative to weight  
- Combined camera megapixels  
- RAM to storage ratio  
- Device age (based on release year)  
- Lightweight/thin scoring metric  

These engineered features helped capture relationships that were not directly obvious from the raw dataset.

---

## Data Preprocessing

A structured preprocessing pipeline was implemented:

- Numerical features were standardized  
- Categorical features were encoded using one-hot encoding  
- A `ColumnTransformer` was used to manage different feature types  
- Everything was integrated into Scikit-Learn Pipelines  

This ensures:

- Clean training workflow  
- Reproducibility  
- No data leakage  
- Production-ready structure  

---

## Models Trained

Three regression models were trained and compared:

- Linear Regression  
- Random Forest Regressor  
- Gradient Boosting Regressor  

Each model was trained using the same preprocessing pipeline for fairness and consistency.

---

## Model Evaluation

Models were evaluated using:

- R² Score  
- Mean Absolute Error (MAE)  
- Root Mean Squared Error (RMSE)  

Evaluation was performed on a held-out test set to assess generalization performance.

Tree-based models showed stronger ability to capture nonlinear relationships compared to linear regression.

---

## Model Comparison

All models were compared side-by-side to determine:

- Which model performs best  
- Tradeoffs between interpretability and performance  
- Error distribution across models  

This structured comparison makes the project suitable for portfolio presentation and technical interviews.

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-Learn  
- Matplotlib / Seaborn  

---

## Project Outcome

This project demonstrates:

- End-to-end ML workflow  
- Feature engineering skills  
- Regression modeling expertise  
- Structured experimentation  
- Clean and production-style ML pipelines  

