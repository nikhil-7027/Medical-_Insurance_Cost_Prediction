# Medical Insurance Cost Prediction

## Project Overview
This project uses Machine Learning to predict individual medical insurance charges based on personal information such as age, sex, BMI, number of children, smoking habits, and residential region.

## Problem Statement
To develop a regression model that predicts medical insurance costs using historical customer data.

## Dataset
- Source: [Kaggle – Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- Records: 1,337 after removing one duplicate
- Features: 6 input features
- Target: charges

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and exploration
2. Data cleaning and duplicate removal
3. Exploratory Data Analysis (EDA)
4. Outlier detection using IQR
5. Train-test split (80:20)
6. Numerical preprocessing using SimpleImputer and StandardScaler
7. Categorical preprocessing using SimpleImputer and OneHotEncoder
8. ColumnTransformer and Machine Learning Pipeline
9. Model training and evaluation
10. Feature importance analysis

## Algorithms Used
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Model Performance

| Algorithm | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 4177.05 | 5956.34 | 0.8069 |
| Decision Tree | 2794.84 | 6181.54 | 0.7921 |
| Random Forest | 2586.37 | 4678.88 | 0.8809 |

## Best Model
Random Forest Regressor achieved the best test performance with an R² score of approximately 88.09%.

## Key Learnings
- Learned how to perform EDA and detect outliers.
- Understood numerical and categorical preprocessing.
- Implemented OneHotEncoder and StandardScaler.
- Built an end-to-end Scikit-learn Pipeline.
- Compared regression algorithms using MAE, RMSE, and R².
- Learned to check model overfitting and feature importance.

## Conclusion
The Random Forest Regressor performed better than Linear Regression and Decision Tree on the test dataset. This project provided practical experience in developing an end-to-end regression machine learning workflow.



