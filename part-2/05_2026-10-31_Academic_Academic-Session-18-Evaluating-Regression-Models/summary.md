# 05. Academic Session 18 - Evaluating Regression Models

- **Session ID:** `172298`
- **Date & Time:** 31 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-31`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/152K84wEQ_OU3qVxNgKtXF66s8_vZ8cRr?usp=sharing

---

## Official LMS AI Summary

### Evaluating Regression Models

## Overview
This lecture covers the fundamentals of regression analysis, prediction errors, and key evaluation metrics used to assess model performance. The session includes practical coding examples and explores various methods to quantify how well regression models predict target variables.

## Key Topics

### Regression Basics
- **Definition**: Regression is a supervised learning task where the model learns from labeled data containing features and a target variable
- **Supervised Learning**: Requires both input features and output labels during training
- **Common Regression Examples**:
  - House price prediction (features: area, bedrooms, location)
  - Salary prediction (features: experience, education)
  - Sales forecasting (features: number of customers, advertising spend)
  - Student performance prediction (features: attendance, study hours)
  - Weather prediction (features: temperature, humidity, season)

### Actual vs Predicted Values
- **Actual Value**: The true or observed value from the dataset
- **Predicted Value**: The value estimated by the regression model
- **Need for Metrics**: Without quantifiable metrics, it is impossible to determine if a model performs well or poorly; a numerical reference point is necessary

### Error Calculation
- **Definition**: Error is the difference between actual and predicted values
- **Formula**: Error = Actual - Predicted
- **Characteristics**:
  - Errors can be positive (under-prediction) or negative (over-prediction)
  - Over-prediction occurs when predicted value exceeds actual value (negative error)
  - Under-prediction occurs when predicted value is less than actual value (positive error)
- **Code Implementation**: Create dataframes and calculate errors for each observation using Python lists or vectorized operations

### Absolute Error
- **Definition**: The magnitude of error without considering its sign
- **Purpose**: Focuses only on how far the prediction is from actual value, ignoring direction
- **Calculation**: Take the absolute value of each error

### Mean Absolute Error (MAE)
- **Formula**: MAE = (Sum of all absolute errors) / n, where n is the number of observations
- **Interpretation**: Average magnitude of prediction errors across all observations
- **Desirability**: Lower MAE values indicate better model performance
- **Implementation Methods**:
  - Manual calculation using loops
  - List comprehension for concise code
  - NumPy vectorized operations for efficiency
  - Scikit-learn's `mean_absolute_error()` function

### R-Squared (R²) Score
- **Definition**: Measures how much of the variation in the target variable is explained by the model
- **Range**: Can be positive or negative
- **Interpretation**: 
  - R² = 0.9 means the model explains 90% of the variation in the target variable
  - Higher values are desirable
  - Negative values indicate the model performs worse than a baseline mean model
- **Formula**: R² = 1 - (Sum of Squared Prediction Errors / Total Sum of Squares)
- **Implementation**: Use Scikit-learn's `r2_score()` function

### Squared Error and Mean Squared Error (MSE)
- **Squared Error**: The square of the difference between actual and predicted values, instead of absolute difference
- **Mean Squared Error (MSE)**: The average of all squared errors
- **Calculation**: MSE = (Sum of all squared errors) / n
- **Characteristics**: 
  - Penalizes larger errors more heavily than MAE
  - Always non-negative
- **Implementation**: Use Scikit-learn's `mean_squared_error()` function

### Model Comparison
- When comparing multiple models with identical conditions, prefer the model with:
  - **Lower MAE and MSE values**
  - **Higher R² scores**
- Use these metrics to quantify performance differences between models

### Best Practices for Implementation
- **Vectorization**: Convert Python lists to NumPy arrays to enable vectorized operations for better performance
- **Multiple Approaches**: Learn different coding methods (loops, list comprehension, NumPy, Scikit-learn) as each has specific advantages
- **Scikit-learn Usage**: Leverage pre-built functions in the `sklearn.metrics` library for standard metrics rather than manual calculations
- **Data Visualization**: Create bar plots to visualize errors and gain insights into model predictions across different observations
