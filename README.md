# Car Price Prediction – Machine Learning Project
## 1. Project Overview

This project aims to build a machine learning model that can accurately predict the price of cars based on their features.
The dataset contains technical, dimensional, and categorical characteristics of various car models.
Multiple regression algorithms were applied, and the performance of each model was compared to identify the best one.

## 2. Objectives

Perform complete data preprocessing

Handle missing values, duplicates, and outliers

Encode categorical variables

Train multiple regression models

Tune the Random Forest model

Evaluate models using R2 Score, MSE, and MAE

Identify the most important features affecting car price

## 3. Dataset Information

The dataset includes specifications of cars, such as:

Enginesize

Horsepower

Curbweight

Wheelbase

Car dimensions

Fuel system

Drive type

Car brand

Price (target variable)

The dataset contains both numerical and categorical features.

## 4. Preprocessing Steps
#### 4.1 Handling Missing Values

Checked null values in all columns

No critical missing values remained after cleaning

#### 4.2 Handling Duplicates

Duplicate rows were identified and removed

#### 4.3 Outlier Removal

Outliers in numeric features were detected using IQR

Extreme outliers removed to improve model performance

#### 4.4 Encoding Categorical Data

One-hot encoding was applied to all non-numeric features

#### 4.5 Feature Scaling

StandardScaler applied only for SVR

Other models used the original scale

## 5. Models Used

The following regression algorithms were applied:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

Support Vector Regressor (SVR)

## 6. Hyperparameter Tuning

Random Forest was tuned using GridSearchCV.

Tuned Random Forest Performance:

R2 Score: 0.8764

MSE: 2,611,130.88

MAE: 1239.09

This showed clear improvement over the default model.

## 7. Model Comparison
Model	R2 Score	MSE	MAE
Linear Regression	Good baseline	Moderate error	Moderate
Decision Tree	High variance	Overfits	Not reliable
Random Forest	Strong performance	Good stability	Low error
Gradient Boosting	Competitive results	Close to RF	Slightly better bias handling
SVR	Requires scaling	Works decently	But slower and less interpretable

#### Conclusion:
Gradient Boosting initially performed best, but after hyperparameter tuning, Random Forest Regressor became the best model.

## 8. Feature Importance (Random Forest)

The Random Forest model revealed that the most important features influencing car price are:

Curbweight

Highwaympg

Horsepower

Enginesize

Wheelbase

Car width

Citympg

Car brand dummy variables also contributed but with lower importance.

A feature importance bar chart was generated to visualize this.

## 9. Final Summary

A complete end-to-end regression project was implemented.

Preprocessing included null handling, duplicate removal, outlier removal, encoding, and scaling.

Multiple models were evaluated.

Random Forest was tuned and achieved the best final performance.

Important features affecting car price were successfully identified.

This model can be used by automobile companies for pricing analysis, cost estimation, and decision-making.
