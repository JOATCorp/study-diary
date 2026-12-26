# 03. Academic Session 17 - Linear Regression - Concepts and Hands-On

- **Session ID:** `172292`
- **Date & Time:** 25 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-25`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1tX_qPUyhGCr4Z1XgYEB-djxYczyO8kRq?usp=sharing

---

## Official LMS AI Summary

### Overview of Linear Regression

This lecture provides a comprehensive introduction to linear regression, one of the most fundamental and in-demand machine learning topics for beginners.

---

## Understanding Linear Regression Fundamentals

**What is Linear Regression?**
- Linear regression finds a straight-line relationship between features (independent variables) and a target (dependent variable)
- It is based on the straight-line equation: **Y = MX + C**
  - Y = dependent variable (what we predict)
  - M = slope (coefficient)
  - X = independent variable (features)
  - C = intercept (bias)

**Supervised Learning Context**
- Linear regression falls under supervised learning with labeled data
- Supervised learning is divided into two types:
  - **Classification**: Predicting categorical outcomes
  - **Regression**: Predicting continuous numerical values

---

## Real-World Applications of Regression

Common regression problems include:
- Stock market price prediction
- House price prediction
- Delivery time estimation
- Salary prediction
- Height prediction from facial features
- Electricity consumption forecasting

**Example: House Price Prediction**
- Features: locality, BHK, parking, lighting, amenities, lift provision, building age, square footage
- Target: selling price of the house

---

## Key Concepts and Terminology

**Features vs. Target Variable**
- **Features**: Independent variables used for prediction (X)
- **Target/Label**: Dependent variable being predicted (Y)

**Percentiles**
- A percentile indicates the percentage of data below a certain value
- 25th percentile: 25% of data is below this value
- 50th percentile: Also known as median; 50% of data is below this value
- 75th percentile: 75% of data is below this value

**Best Fit Line**
- The line that captures the relationship between X and Y in the most optimal way
- Determined by minimizing errors/residuals

**Residual (Error)**
- The difference between actual and predicted values
- Residual = Actual Value - Predicted Value
- Residuals can be positive or negative
- Example: If actual = 100 and predicted = 90, residual = 10

**Sum of Squared Errors (SSE)**
- Formula: SSE = Σ(Yᵢ - Ŷᵢ)²
  - Yᵢ = actual value
  - Ŷᵢ = predicted value
  - n = number of observations
- Used to quantify how well a model fits the data
- Lower SSE indicates a better fit

---

## Data Preparation and Exploration

**Creating Features and Target**
- Use double brackets `[[]]` for features (X) to maintain 2D structure as scikit-learn expects
- Use single brackets `[]` for target (Y) which returns a pandas Series
- Example:
  ```
  X = df[['study_hours']]  # 2D structure
  Y = df['marks']          # 1D structure (Series)
  ```

**Exploratory Data Analysis**
- Use `df.describe()` to get statistical information: count, mean, standard deviation, min, max, and percentiles
- Create scatter plots to visualize the relationship between features and target
- Confirm linearity before building the model

---

## Building a Linear Regression Model

**Step 1: Import Required Library**
- From scikit-learn (SK-Learn), import linear regression:
  ```
  from sklearn.linear_model import LinearRegression
  ```

**Step 2: Create Model Object**
- Instantiate the linear regression model:
  ```
  model = LinearRegression()
  ```

**Step 3: Train the Model**
- Fit the model using training data (both X and Y):
  ```
  model.fit(X, Y)
  ```
- The model learns the relationship by determining the best M and C values

**Step 4: Extract Model Parameters**
- **Slope (Coefficient)**: `model.coef_` 
  - Returns a list of coefficients (one per feature)
  - For multiple features, each has its own coefficient
- **Intercept**: `model.intercept_`
  - Returns the bias term (C in the equation)

**Step 5: Make Predictions**
- Use the trained model to predict for new data:
  ```
  predicted_value = model.predict([[4.5]])
  ```
- The model uses the learned equation Y = MX + C to generate predictions

---

## Understanding Model Predictions

- After training, the model learns the optimal M and C values
- For any new unknown input (X), the model applies the learned equation: Y = MX + C
- Example: If M = 10, C = 5, and X = 4.5, then Y = (10 × 4.5) + 5 = 50
- The `predict()` method automates this calculation

---

## Important Considerations

**Why Double Brackets for Features?**
- Scikit-learn expects a 2D structure for features (even with a single feature)
- Single brackets would return a 1D Series, causing errors
- Double brackets maintain the 2D DataFrame structure

**Train-Test Split**
- Although not covered in detail in this lecture, it is an essential step before training
- Data should be split into training and testing sets to evaluate model performance properly

---

## Summary

Linear regression is a fundamental machine learning technique that:
- Establishes a linear relationship between independent and dependent variables
- Uses the equation Y = MX + C to make predictions
- Minimizes residuals to find the best fit line
- Can be implemented efficiently using scikit-learn library
- Serves as a foundation for understanding more complex machine learning algorithms
