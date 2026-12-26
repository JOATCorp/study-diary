# AI & ML Study Diary — Part 2 (Core ML, Robotics & Navigation) — Consolidated Study Diary & Skill Takeaways


---

## Entry: `01_2026-10-20_Tutorial_Tutorial-Session`

### `summary.md`

# 01. Tutorial Session

- **Session ID:** `172295`
- **Date & Time:** 20 Oct, 6:30 PM - 8:00 PM (IST) (`2026-10-20`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### No Lecture Content Available

The provided transcript does not contain any actual lecture content. The transcript consists entirely of repeated "Thank you" statements, which appears to be the instructor waiting for participants to join the session before beginning the lecture.

**Note:** A summary cannot be generated without substantive lecture material. Please provide the actual lecture transcript once the session begins and educational content is delivered.

### `skill.md`

# Skill Analysis (`skill.md`) — 01. Tutorial Session

- **Date:** 20 Oct, 6:30 PM - 8:00 PM (IST) (`2026-10-20`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 467 characters

## 1. Core Topics & Concepts Covered
- No Lecture Content Available

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 5. Chronological Study Flow
- **Before This:** _Start of Module 2_
- **After This:** [02. Academic Session 16 - Data Preprocessing and Feature Preparation ->](../02_2026-10-24_Academic_Academic-Session-16-Data-Preprocessing-and-Feature-Prep/links.md)


---

## Entry: `02_2026-10-24_Academic_Academic-Session-16-Data-Preprocessing-and-Feature-Prep`

### `summary.md`

# 02. Academic Session 16 - Data Preprocessing and Feature Preparation

- **Session ID:** `172291`
- **Date & Time:** 24 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-24`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1Hwz5s_FBTTL2lXPfARHo6EtWxSCIwvoK?usp=sharing

---

## Official LMS AI Summary

### Data Pre-processing: Converting Raw Data into Suitable Format for Machine Learning

## Overview
Data pre-processing is the foundational step in machine learning that converts raw, noisy data into a clean, consistent format suitable for training machine learning models. It addresses issues like missing values, inconsistent data types, duplicate records, and different numerical ranges that can negatively impact model accuracy and predictions.

## Key Concept: "Garbage In, Garbage Out"
The quality of input data directly determines the quality of output predictions. If improper or inconsistent data is provided to a model, accurate predictions cannot be expected. This principle emphasizes why data pre-processing is critical before model training.

## Main Problems in Raw Data

**Missing Values**
- Some algorithms cannot function with incomplete data; they require all values to be present
- Missing data must be identified and handled appropriately

**Inconsistent Data Types**
- Machine learning models require numerical format data
- Text or categorical data (like "pass" and "fail") needs to be converted to numerical representation
- Non-numerical formats prevent proper model training

**Different Numerical Ranges**
- Different columns may have vastly different scales (e.g., attendance 0-100, study hours 0-24)
- Models inherently assign higher importance to larger numerical values
- This creates unintended bias where higher-valued columns receive disproportionate weight regardless of actual importance
- Example: A model may prioritize attendance (range 0-100) over study hours (range 0-24) simply because attendance values are numerically larger

**Duplicate Records**
- Duplicate rows distort data distribution and model training
- Must be identified and removed

## Exploring Data with Pandas

**Basic Commands**
- `df.head(n)`: View first n rows
- `df.shape`: Returns tuple of (rows, columns)
- `df.dtypes`: Check data type of each column
- `df.info()`: Get comprehensive overview including non-null counts and data types
- `df.isnull().sum()`: Count null values per column

**Finding Missing Data Percentage**
```python
(df.isnull().sum() / len(df)) * 100
```
This calculation reveals what percentage of data is missing in each column.

**Identifying Duplicates**
- `df.duplicated().sum()`: Count total duplicate rows
- `df.drop_duplicates(inplace=True)`: Remove duplicate rows permanently

**Value Counts Analysis**
- `df.column_name.value_counts()`: Shows frequency of each unique value
- `df.column_name.value_counts(normalize=True)`: Returns proportions instead of counts
- Results are sorted by frequency (highest values appear first)

## Handling Missing Values

**Method 1: Dropping Missing Data**
- `df.dropna()`: Remove rows with any missing values
- `df.dropna(inplace=True)`: Make the change permanent
- Use `.copy()` function when creating a backup to avoid shallow copy issues: `df2 = df.copy()`

**Method 2: Filling Missing Values with Mean**
- `df.fillna(df.mean())`: Replace missing values with column averages
- Only missing values are affected; other data remains unchanged
- `df.fillna(df.mean(), inplace=True)`: Make changes permanent

**Method 3: Filling Missing Values with Median**
- Without using `inplace=True`: `df = df.fillna(df.median())`
- Assigns the result back to the variable to make changes permanent

## Simple Imputer: Industry-Standard Approach

Simple Imputer is a sophisticated sklearn tool for handling missing values that separates professional code from basic implementations.

**Advantages**
- Compute imputation strategy once, reuse it multiple times
- Can be applied to new datasets without recalculation
- Demonstrates industry-level coding knowledge

**Implementation Steps**
```python
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='mean')
filled_array = imputer.fit_transform(df)
df_filled = pd.DataFrame(filled_array, columns=df.columns)
```

**Key Features**
- `fit_transform()`: Learns the imputation strategy and applies it simultaneously
- `transform()`: Applies previously learned strategy to new data
- Strategy options include 'mean', 'median', 'most_frequent', etc.
- Applied to all columns at once, making it efficient for datasets with multiple missing values

## Important Pandas Concepts

**Copying DataFrames**
- `df.copy()`: Creates a true copy (deep copy) of the dataframe
- Without `.copy()`: Assignment creates a reference, changes affect both variables
- Use `.copy()` to preserve original data when experimenting

**Building Code Step-by-Step**
- Write complex operations incrementally rather than all at once
- Makes code more readable and easier to debug
- Example: First write `value_counts()`, then add `normalize=True`, then multiply by 100, then add `round(2)`

## Data Pre-processing Workflow

1. **Identify Issues**: Check missing values, data types, duplicates, and numerical ranges
2. **Handle Missing Data**: Use appropriate imputation strategy
3. **Remove Duplicates**: Eliminate duplicate rows
4. **Fix Data Types**: Convert text to numerical format where needed
5. **Scale/Normalize Data**: Adjust numerical ranges to prevent bias
6. **Verify Quality**: Confirm data is clean and consistent
7. **Input to Model**: Provide cleaned dataset to machine learning algorithm

The complete data pre-processing pipeline ensures that machine learning models receive high-quality, consistent input data, leading to more accurate predictions and better model performance.

### `skill.md`

# Skill Analysis (`skill.md`) — 02. Academic Session 16 - Data Preprocessing and Feature Preparation

- **Date:** 24 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-24`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,497 characters

## 1. Core Topics & Concepts Covered
- Data Pre-processing: Converting Raw Data into Suitable Format for Machine Learning
- Overview
- Key Concept: "Garbage In, Garbage Out"
- Main Problems in Raw Data
- Exploring Data with Pandas
- Handling Missing Values
- Simple Imputer: Industry-Standard Approach
- Important Pandas Concepts
- Data Pre-processing Workflow

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_172291_1Hwz5s_FBTTL2lXPfARHo6EtWxSCIwvoK.ipynb` (45 cells)
**Libraries / Imports:** `from sklearn.compose import ColumnTransformer`, `from sklearn.impute import SimpleImputer`, `from sklearn.model_selection import train_test_split`, `from sklearn.pipeline import Pipeline`, `from sklearn.preprocessing import (`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# Data pre-processing is the format of converting the raw data into suitable and consistent format for giving it as input to the ML model.
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- ALWAYS split `train_test_split` **before** fitting imputers, scalers, or encoders (`fit_transform` on train, `.transform` on test) to prevent data leakage.
- StandardScaler (`(x - mean)/std`) is sensitive to outliers; RobustScaler (median & IQR) handles skewed/outlier-heavy columns; MinMaxScaler bounds features to `[0, 1]`.
- Nominal categories use `OneHotEncoder(drop='first')` / `pd.get_dummies`; ordinal categories preserve order via `OrdinalEncoder`.

## 5. Chronological Study Flow
- **Before This:** [<- 01. Tutorial Session](../01_2026-10-20_Tutorial_Tutorial-Session/links.md)
- **After This:** [03. Academic Session 17 - Linear Regression - Concepts and Hands-On ->](../03_2026-10-25_Academic_Academic-Session-17-Linear-Regression-Concepts-and-Hand/links.md)


---

## Entry: `03_2026-10-25_Academic_Academic-Session-17-Linear-Regression-Concepts-and-Hand`

### `summary.md`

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

### `skill.md`

# Skill Analysis (`skill.md`) — 03. Academic Session 17 - Linear Regression - Concepts and Hands-On

- **Date:** 25 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-25`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,162 characters

## 1. Core Topics & Concepts Covered
- Overview of Linear Regression
- Understanding Linear Regression Fundamentals
- Real-World Applications of Regression
- Key Concepts and Terminology
- Data Preparation and Exploration
- Building a Linear Regression Model
- Understanding Model Predictions
- Important Considerations
- Summary

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_172292_1tX_qPUyhGCr4Z1XgYEB-djxYczyO8kRq.ipynb` (31 cells)
**Notebook Sections:** `Linear Regression`
**Libraries / Imports:** `from sklearn.linear_model import LinearRegression`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# classification --> predicting the outcome class/category
# regression --> predicting a continuous value.
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Simple/Multiple Linear Regression minimizes Sum of Squared Errors (OLS): `y_hat = b0 + sum(bi * xi)`.
- Gradient Descent learning rate (`alpha`): too large causes divergence/overshooting; too small converges slowly.
- Check multicollinearity (VIF / correlated features) — inflates coefficient variance without hurting raw predictions.

## 5. Chronological Study Flow
- **Before This:** [<- 02. Academic Session 16 - Data Preprocessing and Feature Preparation](../02_2026-10-24_Academic_Academic-Session-16-Data-Preprocessing-and-Feature-Prep/links.md)
- **After This:** [04. Tutorial Session ->](../04_2026-10-27_Tutorial_Tutorial-Session/links.md)


---

## Entry: `04_2026-10-27_Tutorial_Tutorial-Session`

### `summary.md`

# 04. Tutorial Session

- **Session ID:** `172293`
- **Date & Time:** 27 Oct 2026, 6:30 pm – 8:00 pm (`2026-10-27`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://drive.google.com/file/d/1PT7pBNrvohI_UAPZqQlY3zzPzBs9OYz0/view?usp=sharing
2. https://colab.research.google.com/drive/1lcbd0GRsokhVZWCfTszdzfaMM0jQsGE6?usp=sharing

---

## Official LMS AI Summary

### Overview of Machine Learning Fundamentals and Data Preprocessing

This tutorial session provided a comprehensive introduction to machine learning concepts, data preprocessing techniques, and practical hands-on experience with exploratory data analysis (EDA).

## Key Topics Covered

### Understanding Machine Learning

- **Definition**: Machine learning is a subset of artificial intelligence where machines are trained on past data to identify patterns and relationships, enabling them to make predictions or classifications on new data
- **Core Process**: Data → Model Training → Pattern Recognition → Prediction/Classification

### Types of Machine Learning

**Supervised Learning**
- Uses labeled data with clear input features and target output
- Two main categories:
  - **Regression**: Predicting continuous numerical values (e.g., house prices, insurance charges, temperature)
  - **Classification**: Predicting discrete classes or categories (e.g., spam/ham emails, disease presence/absence, rain/no rain)

**Unsupervised Learning**
- Works with unlabeled data without a specific target output
- Focuses on grouping or clustering data based on patterns and features (e.g., movie categorization, cricket player roles)

### ML Model Development Workflow

The standard process for developing any machine learning model follows these steps:

1. **Problem Statement Understanding**: Identify whether the problem is supervised or unsupervised
2. **Data Classification**: Determine if it's a regression or classification problem
3. **Exploratory Data Analysis (EDA)**: Analyze the dataset using pandas commands
4. **Data Cleaning**: Handle null values and duplicate values
5. **Data Preprocessing**: Prepare data for modeling
6. **Model Development**: Build and train the machine learning model

### Exploratory Data Analysis (EDA) Techniques

Essential pandas commands for analyzing data:

- `df.head()` / `df.tail()`: View first or last rows of the dataset
- `df.shape`: Check dimensions (rows and columns)
- `df.info()`: Get data types and non-null counts
- `df.describe()`: Generate statistical summary (mean, median, standard deviation, percentiles)

### Handling Missing Values

- **Identification**: Use `df.isnull().sum()` to count null values per column
- **Decision Making**: Calculate percentage of missing data to determine whether to remove or replace
- **Removal**: Use `df.dropna(inplace=True)` for columns with low null percentages
- **Example**: If null values represent less than 5% of data, they can typically be removed

### Removing Duplicate Records

- Use `df.duplicated()` to identify duplicate rows
- Remove duplicates with `df.drop_duplicates()` command
- Duplicates should be removed to ensure data quality

### Understanding Outliers

**Definition**: Outliers are extreme data points that deviate significantly from the normal range of values

**Identification Methods**:
- **Box Plot Visualization**: Visual representation showing data distribution and identifying extreme points
- Only applicable to numerical columns (not categorical/object data types)

**Outlier Detection Formula**:
- **Lower Boundary**: Q1 - (1.5 × IQR)
- **Upper Boundary**: Q3 + (1.5 × IQR)
- **IQR (Interquartile Range)**: Q3 - Q1

**Box Plot Components**:
- Q1 (25th percentile)
- Q2 (50th percentile/Median)
- Q3 (75th percentile)
- Data points outside these boundaries are considered outliers

**Outlier Removal**:
- Remove data points that fall below the lower boundary or above the upper boundary
- Only select data points that satisfy both conditions: (data ≥ lower bound) AND (data ≤ upper bound)
- Apply to feature columns only, not target columns

### Practical Application Example

Dataset analyzed: Insurance charges prediction
- **Problem Type**: Supervised Regression
- **Target Variable**: Medical charges (continuous numerical value)
- **Features**: Age, gender, BMI, number of children, smoker status, past consultations, hospital expenditure, annual salary, region
- **Data Shape After Cleaning**: Reduced from 1,338 to 1,287 rows after null removal; further reduced after outlier removal

## Key Takeaways

- Strong data quality is fundamental to model performance
- EDA and data preprocessing are critical steps that cannot be skipped
- Understanding data distribution through visualizations helps identify anomalies
- Systematic approach to handling missing values and outliers improves model accuracy
- Different problems require different treatment strategies—context matters when deciding whether to remove or retain outliers

### `skill.md`

# Skill Analysis (`skill.md`) — 04. Tutorial Session

- **Date:** 27 Oct 2026, 6:30 pm – 8:00 pm (`2026-10-27`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 4,558 characters

## 1. Core Topics & Concepts Covered
- Overview of Machine Learning Fundamentals and Data Preprocessing
- Key Topics Covered
- Understanding Machine Learning
- Types of Machine Learning
- ML Model Development Workflow
- Exploratory Data Analysis (EDA) Techniques
- Handling Missing Values
- Removing Duplicate Records
- Understanding Outliers
- Practical Application Example
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_172293_1lcbd0GRsokhVZWCfTszdzfaMM0jQsGE6.ipynb` (45 cells)
**Notebook Sections:** `Dataset Description`
**Libraries / Imports:** `from sklearn.linear_model import LinearRegression`, `from sklearn.metrics import* # * is shortcut to import all metrics from sklearn`, `from sklearn.model_selection import train_test_split`, `from sklearn.preprocessing import LabelEncoder`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`, `import seaborn as sns`

**Sample Code Block from Class Notebook:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 4. Key Session Takeaways
- Strong data quality is fundamental to model performance
- EDA and data preprocessing are critical steps that cannot be skipped
- Understanding data distribution through visualizations helps identify anomalies
- Systematic approach to handling missing values and outliers improves model accuracy
- Different problems require different treatment strategies—context matters when deciding whether to remove or retain outliers

## 5. Chronological Study Flow
- **Before This:** [<- 03. Academic Session 17 - Linear Regression - Concepts and Hands-On](../03_2026-10-25_Academic_Academic-Session-17-Linear-Regression-Concepts-and-Hand/links.md)
- **After This:** [05. Academic Session 18 - Evaluating Regression Models ->](../05_2026-10-31_Academic_Academic-Session-18-Evaluating-Regression-Models/links.md)


---

## Entry: `05_2026-10-31_Academic_Academic-Session-18-Evaluating-Regression-Models`

### `summary.md`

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

### `skill.md`

# Skill Analysis (`skill.md`) — 05. Academic Session 18 - Evaluating Regression Models

- **Date:** 31 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-31`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 4,353 characters

## 1. Core Topics & Concepts Covered
- Evaluating Regression Models
- Overview
- Key Topics
- Regression Basics
- Actual vs Predicted Values
- Error Calculation
- Absolute Error
- Mean Absolute Error (MAE)
- R-Squared (R²) Score
- Squared Error and Mean Squared Error (MSE)
- Model Comparison
- Best Practices for Implementation

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_172298_152K84wEQ_OU3qVxNgKtXF66s8_vZ8cRr.ipynb` (40 cells)
**Notebook Sections:** `linkedin: https://www.linkedin.com/in/aditya-jain-iit-bombay/` · `Regression` · `Actual value vs predicted value` · `Absolute Error` · `Mean Absolute Error (MAE)` · `R-Squred Score` · `Squared error` · `MSE --> Mean Squared Error`
**Libraries / Imports:** `from sklearn.metrics import mean_absolute_error`, `from sklearn.metrics import mean_squared_error`, `from sklearn.metrics import r2_score`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# supervised data --> labeled data.


# 1- House Price prediction:
# Features: Area, bedrooms, location
# Target: House price


# 2- Salary Prediction:
# Features: 	Years of Experience, education,  Domain of work
# Target: New Salary


# 3- Sales Prediction:
# Features: advertising budget, product d
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- MAE treats all errors linearly; MSE/RMSE penalize large errors more heavily (RMSE shares target units); MAPE fails when actual `y == 0`.
- R-squared (`R^2 = 1 - SS_res/SS_tot`) always increases or stays flat when adding irrelevant features; **Adjusted R-squared** penalizes useless predictors and can decrease!
- Residuals in good linear regression should have zero mean, constant variance (homoscedasticity), and no systematic pattern.

## 5. Chronological Study Flow
- **Before This:** [<- 04. Tutorial Session](../04_2026-10-27_Tutorial_Tutorial-Session/links.md)
- **After This:** [06. Academic Session 19 - Logistic Regression for Classification ->](../06_2026-11-01_Academic_Academic-Session-19-Logistic-Regression-for-Classificat/links.md)


---

## Entry: `06_2026-11-01_Academic_Academic-Session-19-Logistic-Regression-for-Classificat`

### `summary.md`

# 06. Academic Session 19 - Logistic Regression for Classification

- **Session ID:** `172294`
- **Date & Time:** 1 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-01`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1vl5H6JqPIbEjE8_9VV3OnWKNhjx_9OfN?usp=sharing

---

## Official LMS AI Summary

### Overview of Loss Functions and Introduction to Logistic Regression

## Loss Functions Review

The lecture began with a comprehensive review of loss functions discussed in the previous session:

- **Error**: Calculated as actual minus predicted (with the mnemonic "A comes before P")
- **Absolute Error**: The absolute difference between actual and predicted values, represented as |actual - predicted|
- **Mean Absolute Error (MAE)**: The average of all absolute errors
- **Squared Error**: The square of the error rather than the absolute value
- **Mean Squared Error (MSE)**: The average of all squared errors
- **R² Score**: Unlike other error metrics, R² is a score (not an error) where higher values are better; it represents how much variability is understood by the model

### Scikit-Learn Implementation

The instructor demonstrated how to implement these metrics using scikit-learn:

```python
from sklearn.metrics import mean_squared_error
actual = [3, 5, 7, 12, 10]
predicted = [4, 2, 9, 10, 10, 15]
mean_squared_error(actual, predicted)
```

The same approach applies to other error metrics by simply importing and passing the actual and predicted values.

---

## Classification vs. Regression Problems

### Key Differences

- **Regression**: Predicts continuous numerical values (e.g., predicting student marks)
- **Classification**: Predicts categorical outcomes or classes (e.g., predicting pass/fail)

### Important Insight

The same data and problem can be categorized as either regression or classification depending on the desired outcome:
- Predicting marks: Regression problem
- Predicting pass/fail based on the same data: Classification problem

---

## Binary Classification

### Definition

Binary classification is a classification problem with exactly two possible outcomes.

### Examples of Binary Classification

- Pass or fail
- Spam or not spam
- Disease present or not present
- Fraudulent transaction or legitimate transaction

### Target Variable Encoding

In binary classification, categorical outcomes are often encoded as numbers:
- Fail = 0
- Pass = 1

This numeric encoding is a custom mapping created by the data scientist, not a standard convention.

---

## Multi-Class Classification

When a classification problem has more than two possible outcomes, it is called multi-class classification:
- Weather prediction (sunny, rainy, windy, etc.)
- Fruit identification (banana, mango, orange, strawberry)
- Disease classification (among multiple diseases)

---

## Introduction to Logistic Regression

### The Core Paradox

Despite its name containing the word "regression," logistic regression is used to solve **classification problems**. This is one of the biggest sources of confusion in machine learning.

### Why "Regression"?

Logistic regression is called regression because it predicts a **continuous value between 0 and 1**, which represents **probability**. This probability indicates the likelihood that an observation belongs to the target class.

### Why Not Linear Regression for Classification?

Linear regression has no constraints on its output and can predict:
- Negative values
- Values greater than 1
- Any arbitrary number

Since probabilities must always be between 0 and 1, linear regression is unsuitable for classification tasks.

---

## The Sigmoid Function

### Mathematical Formula

**sigmoid(x) = 1 / (1 + e^(-x))**

Where:
- **e** (Euler's constant) ≈ 2.718
- **x** is the input to the sigmoid function

### Key Properties

- **Always Positive**: Since e^(-x) is always positive, the denominator (1 + e^(-x)) is always greater than 1, making the entire fraction positive
- **Range**: The output is always between 0 and 1
- **Shape**: The sigmoid function produces an S-shaped curve
- **Symmetry**: The curve is symmetric around y = 0.5

### Why Sigmoid is Essential for Logistic Regression

The sigmoid function guarantees that all outputs fall between 0 and 1, making them valid probabilities. This is why logistic regression uses the sigmoid function to transform linear regression outputs into probabilistic predictions.

### Python Implementation

```python
import numpy as np

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

# For a single value
output = sigmoid(2.5)

# For a numpy array of values
A = np.linspace(-10, 10, 100)
sigmoid_outputs = sigmoid(A)
```

When plotted, the sigmoid function produces a characteristic S-shaped curve where all values remain between 0 and 1.

---

## Building a Logistic Regression Model

### Data Preparation

Given sample data with features and target:

```python
import pandas as pd

# Load and examine data
df = pd.read_csv('data.csv')
df.head()
df.shape  # Check dimensions (rows, columns)
```

### Feature and Target Separation

```python
X = df[['study_hours']]  # Features (use double brackets for DataFrame)
y = df['result']          # Target (single bracket for Series)
```

### Train-Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.25,      # 25% test data, 75% training data
    random_state=42      # For reproducible results
)
```

### Model Training

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
model.fit(X_train, y_train)  # Train the model
```

### Making Predictions

```python
predictions = model.predict(X_test)
```

This generates predicted class labels (0 or 1) for the test data, which is the fundamental goal of classification: given unknown features, predict the corresponding target class.

### `skill.md`

# Skill Analysis (`skill.md`) — 06. Academic Session 19 - Logistic Regression for Classification

- **Date:** 1 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-01`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,591 characters

## 1. Core Topics & Concepts Covered
- Overview of Loss Functions and Introduction to Logistic Regression
- Loss Functions Review
- Scikit-Learn Implementation
- Classification vs. Regression Problems
- Key Differences
- Important Insight
- Binary Classification
- Definition
- Examples of Binary Classification
- Target Variable Encoding
- Multi-Class Classification
- Introduction to Logistic Regression
- The Core Paradox
- Why "Regression"?
- Why Not Linear Regression for Classification?
- The Sigmoid Function

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_172294_1vl5H6JqPIbEjE8_9VV3OnWKNhjx_9OfN.ipynb` (27 cells)
**Notebook Sections:** `Recap` · `Quiz` · `Sigmoid Function`
**Libraries / Imports:** `from sklearn.linear_model import LogisticRegression`, `from sklearn.metrics import mean_squared_error`, `from sklearn.model_selection import train_test_split`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
error = actual - predicted

1- Absolute error = | actual - predicted|
2 - Mean Absolute Error --> mean of absolute errors
3- Squared error = (actual - predicted)^2
4 - Mean Squared error = Mean of the squared errors
5 - R2 squared score
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Despite its name, Logistic Regression is a **classification** algorithm using sigmoid `1 / (1 + e^(-z))` to output probabilities `[0, 1]`.
- Minimizes **Log-Loss (Binary Cross-Entropy)**, NOT MSE (MSE makes logistic cost non-convex).
- Changing the classification threshold (default `0.5`) trades off Precision vs Recall.

## 5. Chronological Study Flow
- **Before This:** [<- 05. Academic Session 18 - Evaluating Regression Models](../05_2026-10-31_Academic_Academic-Session-18-Evaluating-Regression-Models/links.md)
- **After This:** [07. Tutorial Session - 11 ->](../07_2026-11-03_Tutorial_Tutorial-Session-11/links.md)


---

## Entry: `07_2026-11-03_Tutorial_Tutorial-Session-11`

### `summary.md`

# 07. Tutorial Session - 11

- **Session ID:** `174608`
- **Date & Time:** 3 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-03`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

[Colab file link](https://colab.research.google.com/drive/1lcbd0GRsokhVZWCfTszdzfaMM0jQsGE6?usp=sharing)

---

## Official LMS AI Summary

### Linear Regression Model Implementation and Data Encoding

This session covered the practical implementation of linear regression on an insurance dataset with a focus on data preprocessing, encoding techniques, and model evaluation metrics.

## Overview of the Session

The instructor reviewed the linear regression hands-on project from the previous session, where the insurance dataset (containing features like age, sex, BMI, children, and smoker status) was preprocessed and cleaned to 851 rows with 13 columns. The main objective is to predict insurance charges using linear regression.

## Data Encoding

**What is Encoding?**
- Encoding is the process of converting non-numeric (object/text) data into numerical format so that machine learning models can process it
- Identified columns requiring encoding: sex, smoker, and region (all object data types)

**Types of Encoding:**

- **Label Encoding**: Converts categorical values into numbers based on alphabetical order
  - Example: Female → 0, Male → 1 (F comes before M alphabetically)
  - Example: No → 0, Yes → 1 (N comes before Y alphabetically)
  - Use case: When there is no inherent order in the data
  - Implementation: Using `LabelEncoder()` from scikit-learn with `fit_transform()` method

- **Ordinal Encoding**: Assigns numbers based on a specific order where sequence matters
  - Example: Educational levels (Preschool → 0, School → 1, High School → 2, Engineering → 3)
  - Use case: When data has a hierarchical or sequential relationship
  - Note: Order must be manually specified

- **One-Hot Encoding**: Creates separate binary columns for each unique category
  - Example: City column (Bangalore, Delhi, Chennai, Kashmir) becomes 4 separate columns
  - Use case: When there are no implicit relationships between categories
  - Limitation: Increases data dimensionality

**Implementation Code:**
```python
from sklearn.preprocessing import LabelEncoder
for i in df.columns:
    if df[i].dtype == 'object':
        df[i] = LabelEncoder().fit_transform(df[i])
```

## Data Splitting for Model Training and Testing

**Conceptual Framework (Classroom Analogy):**
- Imagine an instructor with 10 questions total
- First 8 questions are for study/preparation phase
- Last 2 questions are reserved for the exam

**The Four Components:**
- **X_train**: Independent features for training (8 questions) - Features used during the learning phase
- **y_train**: Target values for training (8 answers) - Correct answers provided during learning
- **X_test**: Independent features for testing (2 questions) - Features for evaluation
- **y_test**: Target values for testing (2 answers) - Actual values to compare predictions against

**Train-Test Split Implementation:**
```python
from sklearn.model_selection import train_test_split
X = df.drop(columns=['charges'])  # All columns except target
y = df['charges']  # Target column
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

- **test_size=0.2**: Allocates 20% of data for testing and 80% for training (optimal ratio)
- **random_state**: Ensures consistent data split across multiple runs; same number always produces identical splits

## Model Training and Prediction

**Training Phase:**
```python
from sklearn.linear_model import LinearRegression
lr = LinearRegression()
lr.fit(X_train, y_train)  # Training with questions and answers
```

**Prediction Phase:**
```python
y_predict = lr.predict(X_test)  # Only pass questions (X_test), not answers
```

## Model Evaluation Metrics

**R-Squared (R²) Score:**
- Represents the proportion of variance explained by the model
- Range: 0 to 1 (or can be negative for poor models)
- Interpretation: Closer to 1 is better (higher values indicate better fit)
- Example: R² = 0.95 means 95% of variance in target variable is explained by the model

**Mean Absolute Error (MAE):**
- Calculates average absolute difference between predicted and actual values
- Formula: |Actual - Predicted|
- Interpretation: Lower values are better; represents average prediction error in original units
- Example: MAE = 5 lakhs means average error is 5 lakhs

**Mean Squared Error (MSE):**
- Squares the errors to eliminate negative values
- Formula: (Actual - Predicted)²
- Makes larger errors more significant
- Interpretation: Lower values are better

**Root Mean Squared Error (RMSE):**
- Takes the square root of MSE to return to original units
- Most accurate and commonly used metric
- Formula: √[Mean of (Actual - Predicted)²]
- Interpretation: Lower values are better

**Implementation:**
```python
from sklearn.metrics import r2_score, mean_absolute_error, mean_squared_error
import numpy as np

r2 = r2_score(y_test, y_predict)
mae = mean_absolute_error(y_test, y_predict)
mse = mean_squared_error(y_test, y_predict)
rmse = np.sqrt(mse)
```

## Visualization of Regression Line

**Regression Plot:**
```python
import seaborn as sns
sns.regplot(x=y_predict, y=y_test)
plt.show()
```
- Displays the best-fit line through the data points
- Visual representation of model's ability to capture the relationship between variables

## Model Performance Concepts

**Good Fit:**
- High accuracy on training data and maintained accuracy on test data
- Indicates the model has learned the underlying pattern

**Overfitting:**
- High accuracy on training data but low accuracy on test data
- Model memorized training data rather than learning patterns
- Does not generalize well to new data

**Underfitting:**
- Low accuracy on both training and test data
- Model is too simple to capture the relationship

## Practical Exercise

Students were given a hands-on task to implement the same linear regression process using "claim amount" as the target variable instead of "charges" to practice the complete workflow independently.

### `skill.md`

# Skill Analysis (`skill.md`) — 07. Tutorial Session - 11

- **Date:** 3 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-03`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 5,816 characters

## 1. Core Topics & Concepts Covered
- Linear Regression Model Implementation and Data Encoding
- Overview of the Session
- Data Encoding
- Data Splitting for Model Training and Testing
- Model Training and Prediction
- Model Evaluation Metrics
- Visualization of Regression Line
- Model Performance Concepts
- Practical Exercise

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 5. Chronological Study Flow
- **Before This:** [<- 06. Academic Session 19 - Logistic Regression for Classification](../06_2026-11-01_Academic_Academic-Session-19-Logistic-Regression-for-Classificat/links.md)
- **After This:** [08. Program Coordinator Connect ->](../08_2026-11-06_Connect_Program-Coordinator-Connect/links.md)


---

## Entry: `08_2026-11-06_Connect_Program-Coordinator-Connect`

### `summary.md`

# 08. Program Coordinator Connect

- **Session ID:** `174607`
- **Date & Time:** 6 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-06`)
- **Type:** Connect — Policy & Updates (Non-Exam)
- **Instructor / Host:** Himanshu Sagar
- **Tags:** Live, Engagement, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.read.ai/pp

---

## Official LMS AI Summary

### Program Coordinator Connect Session Overview

This session was an informal program coordinator connect meeting held during the Diwali week, primarily focused on announcements, community engagement, and addressing student queries before an upcoming 8 p.m. master class session on robotics.

## Main Topics Discussed

### Upcoming 8 P.M. Master Class Session
- An exciting master class session on robotics featuring a renowned industry mentor is scheduled for 8 p.m.
- This session is part of a revisiting initiative for previous master classes
- The identity of the speaker is being kept as a surprise to maintain excitement
- Students are strongly encouraged to attend and provide feedback through a feedback poll after the session

### First Evaluation Details
- **Syllabus Coverage:** Modules 1 and 2 combined will be covered in the first evaluation
- **Timeline:** The first evaluation is expected to be conducted in the first week of December
- **Communication Plan:** Detailed information will be shared 7-10 days prior to the exam date through multiple channels including:
  - LMS announcements
  - Email
  - WhatsApp direct messages
- Any confusion or clarification needed can be addressed by calling the program coordinator between 1-7 p.m. (WhatsApp calls available for international students)

### School Background and Philosophy
- The school name "Study" is inspired by the Study tribe from Study Mara in Africa
- The working philosophy is motivated by practical, military-style execution with focus on maintaining high spirits and determination
- Documentary recommendations:
  - Study Program documentary on Hot Star
  - "The Indian Ed Tech Story" series available on Google

### Community Support and Engagement
- The coordinator is available for student support and queries
- Emphasis on maintaining interactive communication with students
- Contact details shared for direct assistance during working hours
- Students are encouraged to share their experiences and participate actively in group discussions

### Safety and Fraud Awareness
- A student raised concerns about a suspicious job opportunity link
- Advice given: Always verify that opportunities come from official sources with legitimate email IDs and company websites
- Warning about current scams and fraudulent opportunities in the market
- Genuine opportunities typically involve a filtering process with specific selection criteria

### `skill.md`

# Skill Analysis (`skill.md`) — 08. Program Coordinator Connect

- **Date:** 6 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-06`)
- **Session Type:** `Connect` (Policy & Updates (Non-Exam))
- **Instructor / Host:** Himanshu Sagar
- **AI Summary Coverage:** 2,416 characters

## 1. Core Topics & Concepts Covered
- Program Coordinator Connect Session Overview
- Main Topics Discussed
- Upcoming 8 P.M. Master Class Session
- First Evaluation Details
- School Background and Philosophy
- Community Support and Engagement
- Safety and Fraud Awareness

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Program Coordinator Connect covers batch schedules, exam rules, Construct Day workshops, and progression criteria (non-exam policy guidance).

## 5. Chronological Study Flow
- **Before This:** [<- 07. Tutorial Session - 11](../07_2026-11-03_Tutorial_Tutorial-Session-11/links.md)
- **After This:** [09. Revisiting: Introduction to Autonomous Vehicles ->](../09_2026-11-06_Revisiting-Masterclass_Revisiting-Introduction-to-Autonomous-Vehicles/links.md)


---

## Entry: `09_2026-11-06_Revisiting-Masterclass_Revisiting-Introduction-to-Autonomous-Vehicles`

### `summary.md`

# 09. Revisiting: Introduction to Autonomous Vehicles

- **Session ID:** `175692`
- **Date & Time:** 6 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-06`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Introduction to Autonomous Robotics and Intelligent Motion

This lecture explores how to impart intelligence to motion by bridging the gap between artificial intelligence and physical AI, demonstrating how autonomous robots can operate in real-world environments alongside humans.

## Overview of the Problem: From Digital to Physical AI

- **Current State of AI**: Modern AI systems (ChatGPT, Gemini, Claude) excel at answering questions and processing information, but they exist only in digital environments
- **The Challenge**: When intelligence leaves the screen and enters the physical world, it must contend with unpredictable human movement, constantly changing spaces, and dynamic environments
- **Key Insight**: Physical environments are fundamentally different from digital ones—robots must sense, decide, and act in spaces they cannot fully predict
- **Design Philosophy**: Robots should be designed around people, not the other way around, ensuring they move predictably and naturally within human spaces

## What is a Robot?

A robot is defined as a device that can:
- **Perceive** its environment through sensors
- **Decide** what actions to take based on perception
- **Perform** physical actions to achieve goals autonomously, without human intervention

This definition applies to both mobile robots and autonomous vehicles, which follow the same operational principles.

## The Architecture of an Autonomous Mobile Robot (AMR)

An autonomous system operates through three integrated layers:

### 1. Perception Layer (Sensing the World)
Sensors gather information about the environment and the robot's state:
- **LIDAR** (Light Detection and Ranging): Rotates 360 degrees, emitting laser pulses to detect obstacles and build distance maps
  - Principle: Distance = (Speed of Light × Time) / 2
  - Advantages: Accurate, works in darkness, enables mapping
  - Limitations: Cannot detect glass, mirrors, or black surfaces; 2D LIDARs see only one plane
  
- **Depth Cameras**: Use stereo vision or structured light to detect both obstacles and their distance
  - Principle: Uses focal length, baseline distance between cameras, and disparity to calculate depth
  - Advantages: Provides RGB images and 3D point clouds; can detect obstacles at various heights
  - Limitations: Poor performance in low lighting; depth accuracy decreases with distance
  
- **Ultrasonic Sensors**: Emit sound waves to detect nearby obstacles (within 4-5 meters)
  - Principle: Distance = (Speed of Sound × Time) / 2
  - Advantages: Very inexpensive (₹50); can detect glass; good for proximity safety
  - Limitations: Short range; wide detection cone; prone to cross-talk interference; unreliable for mapping
  
- **Inertial Measurement Unit (IMU)**: Measures acceleration and angular velocity
  - Components: Accelerometer (measures acceleration in x, y, z axes) and Gyroscope (measures rotation rates)
  - Advantages: Detects stability, tilt, and collisions; helps fuse with wheel odometry
  - Limitations: Prone to bias and noise; affected by magnetic interference from steel
  
- **Wheel Encoders**: Count rotations to measure distance traveled
  - Principle: Detect slots on rotating wheel disk; count pulses to determine wheel rotation
  - Calculation: Distance = (Counts Per Revolution × Distance Per Count) / Number of Ticks
  - Essential for: Estimating robot movement and building accurate maps

### 2. Decision-Making Layer (Planning the Path)
The computational system determines the optimal route:
- **Localization**: Understanding where the robot is within the environment
- **Mapping**: Building a spatial representation of the environment using occupancy grids
- **Path Planning**: Finding the optimal route by optimizing parameters such as:
  - Distance (shortest path)
  - Time (fastest route)
  - Energy (most efficient movement)
- **Sensor Fusion**: Combining data from multiple sensors to make robust decisions

### 3. Action Layer (Executing Movement)
Actuators convert decisions into physical motion:
- **Motors**: Powered by battery, driven by motor controllers
- **Gearbox**: Reduces motor speed and increases torque
- **Wheels**: Enable movement across terrain
- **Velocity Control**: Commands sent to individual wheels to achieve desired trajectory

## Key Components of an Autonomous Mobile Robot

**Sensing Components**: LIDAR, depth camera, ultrasonic sensors, IMU, wheel encoders

**Computational Components**: Controller (Jetson Nano, Raspberry Pi, Arduino, ESP32), onboard computer running SLAM and planning algorithms

**Actuators**: Motor drivers, DC/brushless motors, gearbox

**Power and Safety**: Battery (24V typical), power electronics, emergency stop button

## The Sense-Think-Act Feedback Loop

The core operational cycle of autonomous robots:

1. **Sense**: Collect data from all sensors simultaneously
2. **Think**: Process information to understand the environment, determine robot location, and plan the next action
3. **Act**: Execute motor commands to move toward the goal
4. **Feedback**: Continuous loop as the robot moves and perceives new information

## Building a Map Through Simultaneous Localization and Mapping (SLAM)

- **Mapping Requirement**: The robot must know two things simultaneously:
  - What is it seeing at each moment?
  - How much has it moved and in what direction?
  
- **Process**: As the robot moves from point A to point B, it records sensor readings at each position and the amount of movement between positions, creating an occupancy grid
- **Localization**: By superimposing current sensor readings onto the known map, the robot determines its exact location
- **Automation**: Once a map is created, the robot can navigate autonomously by using path planning algorithms to find optimal routes

## Autonomous vs. Semi-Autonomous vs. Programmed Systems

- **Programmed Movement**: Robot follows pre-defined paths and stops when encountering obstacles (e.g., factory line followers)
- **Semi-Autonomous**: System makes limited decisions (e.g., cruise control in vehicles)
- **Autonomous**: System makes independent decisions to reach goals, adapts to dynamic environments, and requires no human intervention

## Practical Implementation: The Robotics Lab Simulation

The simulation environment allows step-by-step robot development:
1. Start with basic components: chassis, wheels, motors, battery
2. Add sensing capability: install LIDAR for environmental perception
3. Add depth awareness: install depth camera for obstacle detection
4. Add proximity safety: install ultrasonic sensors
5. Add orientation sensing: install IMU
6. Add movement tracking: install wheel encoders
7. Subscribe to sensor data in the control system
8. Enable autonomous navigation: activate path planning algorithms

## Real-World Challenges in Physical AI

- **Unpredictable human motion**: Pedestrians move randomly; robots must predict and adapt
- **Dynamic environments**: Objects appear, disappear, and move; spaces reconfigure
- **Motion naturalness**: Robots must move smoothly and predictably to avoid alarming humans
- **Sensor limitations**: Each sensor has blind spots; multiple sensors provide redundancy
- **Real-time processing**: Decisions must be made quickly as the environment changes
- **Cost optimization**: Balancing expensive sensors (LIDAR) with cheaper alternatives (ultrasonic) based on requirements

## Next Steps for Learning

- Install Ubuntu Linux and Robot Operating System (ROS 2 - Jazzy version)
- Install Gazebo (harmonic version) for physics-based simulation
- Study SLAM algorithms and navigation algorithms in depth
- Implement practical examples in actual robotics simulation environments
- Explore sensor fusion techniques to combine multiple sensor inputs

### `skill.md`

# Skill Analysis (`skill.md`) — 09. Revisiting: Introduction to Autonomous Vehicles

- **Date:** 6 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-06`)
- **Session Type:** `Revisiting-Masterclass` (Exam-Tested (AVT Domain Revision))
- **Instructor / Host:** Amit Tiwari
- **AI Summary Coverage:** 7,743 characters

## 1. Core Topics & Concepts Covered
- Introduction to Autonomous Robotics and Intelligent Motion
- Overview of the Problem: From Digital to Physical AI
- What is a Robot?
- The Architecture of an Autonomous Mobile Robot (AMR)
- 1. Perception Layer (Sensing the World)
- 2. Decision-Making Layer (Planning the Path)
- 3. Action Layer (Executing Movement)
- Key Components of an Autonomous Mobile Robot
- The Sense-Think-Act Feedback Loop
- Building a Map Through Simultaneous Localization and Mapping (SLAM)
- Autonomous vs. Semi-Autonomous vs. Programmed Systems
- Practical Implementation: The Robotics Lab Simulation
- Real-World Challenges in Physical AI
- Next Steps for Learning

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Review AV Stack (Sense -> Understand -> Decide -> Act), SAE levels (L0–L5), sensor fusion trade-offs (Camera, LiDAR, Radar, Ultrasonic), and domain definitions for MCQs.
- Note negative marking (`+4 / -1 / 0`): double-check subtle distractors in Autonomous Vehicle domain MCQs.

## 5. Chronological Study Flow
- **Before This:** [<- 08. Program Coordinator Connect](../08_2026-11-06_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [10. Academic Session 20 - Decision Trees - How They Work and When to Use Them ->](../10_2026-11-07_Academic_Academic-Session-20-Decision-Trees-How-They-Work-and-Wh/links.md)


---

## Entry: `10_2026-11-07_Academic_Academic-Session-20-Decision-Trees-How-They-Work-and-Wh`

### `summary.md`

# 10. Academic Session 20 - Decision Trees - How They Work and When to Use Them

- **Session ID:** `174613`
- **Date & Time:** 7 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-07`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1LkaTjP8oOWJuxPEzCmOJ_Sq2I6KEdZtb?usp=sharing

---

## Official LMS AI Summary

### Decision Trees: Classification, Splitting, and Implementation

## Overview
This lecture covers decision trees as a machine learning algorithm used for classification and regression tasks. The session focuses on understanding how decision trees work, their key components, how they split data to make predictions, and practical implementation using Python libraries.

## Classification vs Regression Review

- **Classification**: Predicting a category or class label (e.g., spam/not spam, pass/fail)
- **Regression**: Predicting numerical values (e.g., house price prediction, student performance scores)
- Both are supervised learning techniques
- **Decision Trees** can be used for both classification and regression purposes

## Decision Tree Fundamentals

### What is a Decision Tree?
- A tree-structured model that makes decisions by asking sequential questions
- Each node represents a question that splits data into smaller groups
- Resembles an actual tree with a root, branches, and leaves
- Real-world example: predicting whether to play badminton outdoors based on weather conditions

### Key Terminologies

- **Root Node**: The first node/question at the top of the tree from which all splits begin
- **Decision Node**: Any internal node other than the root node
- **Branch**: The outcome or result of a question (e.g., yes/no, sunny/cloudy/rainy)
- **Leaf Node**: Terminal node that contains the final prediction; no further splits occur
- **Depth**: The maximum number of decisions from root to leaf node

## Core Principle of Decision Trees

At every decision/split, the number of possibilities should narrow down. The goal is to reduce complexity by progressively filtering data until reaching a clear conclusion. For example:
- Start with 100 possible decisions → reduce to 50 → reduce to 20, and so on

## Practical Example: Animal Classification

To classify animals into fish, bird, or mammal:
- First question: Does it live primarily in water? (Separates fish from others)
- Second question: Does it have feathers? (Separates birds from mammals)
- This hierarchical questioning reduces ambiguity at each level

## Data Splitting Logic

### Example Dataset
A dataset showing study hours vs placement status:
- Students with ≤3 study hours: Not placed
- Students with >3 study hours: Placed

### Decision Tree Splitting Process

The algorithm evaluates all possible splits and selects the one that produces **cleanest groups** (least mixed/impure groups). A clean split means:
- Minimal overlap between classes
- Maximum separation between different categories

## Gini Impurity

### Definition
Gini impurity measures how mixed different classes are within a group:
- **Pure group** (all same class): Gini = 0
- **Mixed group** (multiple classes): Gini > 0

### Gini Formula
```
Gini = 1 - Σ(Pi)²
where Pi = proportion of observations in class i
```

### Example Calculations

**Example 1**: 5 placed, 0 unplaced students
- Gini = 1 - (1)² - (0)² = 0 (perfectly pure)

**Example 2**: 3 placed, 2 unplaced students
- Gini = 1 - (3/5)² - (2/5)² = 1 - 0.36 - 0.16 = 0.48 (impure)

### Weighted Gini (Gini Split)
Calculates the weighted impurity after a split:
```
Gini Split = (NL/N) × Gini(Left) + (NR/N) × Gini(Right)
where NL = left group size, NR = right group size, N = total size
```

## Information Gain

- **Definition**: The reduction in entropy/impurity when a split is made
- **Formula**: Information Gain = Entropy(Parent) - Weighted Entropy(Children)
- The algorithm selects splits that maximize information gain
- Higher information gain indicates better feature for splitting

## Implementation Steps

### Step 1: Data Preparation
Separate features (X) and target variable (Y):
```python
X = df.drop('placement', axis=1)  # Features
Y = df['placement']                # Target
```

### Step 2: Train-Test Split
```python
from sklearn.model_selection import train_test_split
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2, random_state=42)
```

### Step 3: Model Creation
```python
from sklearn.tree import DecisionTreeClassifier
model = DecisionTreeClassifier(criteria='gini', max_depth=3, random_state=42)
```
- **Criteria='gini'**: Uses Gini impurity for splitting
- **max_depth=3**: Limits tree depth to maximum 3 levels
- **random_state=42**: Ensures reproducibility

### Step 4: Model Training
```python
model.fit(X_train, Y_train)
```

### Step 5: Make Predictions
```python
y_pred = model.predict(X_test)
```

## Key Parameters in Decision Tree Classifier

- **Criteria**: Measurement for split quality (Gini or entropy)
- **Max_depth**: Maximum number of levels in the tree
- **Random_state**: Controls randomization for reproducibility

## Summary of End-to-End Process

1. Understand problem as classification or regression
2. Identify target variable and features
3. Split data into training and testing sets
4. Create decision tree classifier with appropriate parameters
5. Train the model on training data
6. Make predictions on test data
7. Evaluate model performance

### `skill.md`

# Skill Analysis (`skill.md`) — 10. Academic Session 20 - Decision Trees - How They Work and When to Use Them

- **Date:** 7 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-07`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,040 characters

## 1. Core Topics & Concepts Covered
- Decision Trees: Classification, Splitting, and Implementation
- Overview
- Classification vs Regression Review
- Decision Tree Fundamentals
- What is a Decision Tree?
- Key Terminologies
- Core Principle of Decision Trees
- Practical Example: Animal Classification
- Data Splitting Logic
- Example Dataset
- Decision Tree Splitting Process
- Gini Impurity
- Definition
- Gini Formula
- Example Calculations
- Weighted Gini (Gini Split)

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_174613_1LkaTjP8oOWJuxPEzCmOJ_Sq2I6KEdZtb.ipynb` (28 cells)
**Notebook Sections:** `Recap` · `Information Gain and Gini Impurity`
**Libraries / Imports:** `from sklearn.model_selection import train_test_split`, `from sklearn.tree import DecisionTreeClassifier`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# 1- Classificaiton - predicting a category
# 2- Regression --> predicting a numerical value
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Splitting criteria: Gini Impurity (`1 - sum(p_i^2)`) vs Entropy (`-sum(p_i log2 p_i)`); lower impurity / higher Information Gain wins.
- Unconstrained decision trees easily **overfit** (`max_depth=None`); control via `max_depth`, `min_samples_split`, `min_samples_leaf`.
- Decision trees are scale-invariant (monotonic transformations / StandardScaler generally aren't needed for splits).

## 5. Chronological Study Flow
- **Before This:** [<- 09. Revisiting: Introduction to Autonomous Vehicles](../09_2026-11-06_Revisiting-Masterclass_Revisiting-Introduction-to-Autonomous-Vehicles/links.md)
- **After This:** [11. Tutorial Session - 12 ->](../11_2026-11-10_Tutorial_Tutorial-Session-12/links.md)


---

## Entry: `11_2026-11-10_Tutorial_Tutorial-Session-12`

### `summary.md`

# 11. Tutorial Session - 12

- **Session ID:** `174616`
- **Date & Time:** 10 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-10`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

[Tutorial Session - 12 Colab file
](https://colab.research.google.com/drive/1kNUjI6spS0ELSAo7mOPaCT7qNtwZlhMK?usp=sharing)

---

## Official LMS AI Summary

### Logistic Regression and Bank Deposit Classification

## Overview
This lecture focused on implementing logistic regression for a practical classification problem using bank marketing data. The goal was to predict whether customers will subscribe to a term deposit based on their banking and personal information.

## Main Topics Covered

### 1. **Introduction to Logistic Regression**
- **Purpose**: Solves classification problems (yes/no, binary outcomes) in supervised machine learning
- **Key Concept**: Predicts the probability that an input belongs to a specific class
- **Why "Regression" in the Name**: Despite the name, it performs classification by converting continuous scores into probabilities (0 to 1) using the sigmoid function
- **Decision Boundary**: If probability > 0.5, assign to Class A; otherwise, Class B
- **Common Applications**: Email spam detection, loan approval/rejection, customer purchase prediction

### 2. **Data Loading and Preprocessing**
- **Data Source**: Bank marketing campaign dataset with 41,199 rows and multiple features
- **Handling CSV Format Issues**: 
  - Default separator is comma; if data uses semicolon, specify `sep=';'` parameter in `pd.read_csv()`
  - Always validate data loading by checking output format
- **Data Cleaning Steps**:
  - **Null Values**: Identified 76 null values (0.18% of data); removed using `df.dropna(inplace=True)`
  - **Duplicates**: Found 13 duplicate rows; removed using `df.drop_duplicates(inplace=True)`
  - **Outliers**: Visualized using box plots; decision to remove depends on data context (e.g., medical data is sensitive and requires careful handling)

### 3. **Data Encoding**
- **Objective**: Convert categorical (object) data to numerical format for model compatibility
- **Method**: Used `LabelEncoder` from sklearn
- **Process**: Applied encoding to all columns with object data type
- **Result**: All data successfully converted to numerical format for model training

### 4. **Model Implementation**
- **Required Imports**: `train_test_split`, `LogisticRegression` from sklearn
- **Feature Separation**:
  - **X (Independent Features)**: All columns except target variable (y)
  - **Y (Target Variable)**: Only the column indicating subscription decision
- **Train-Test Split**: 
  - 80% training data, 20% testing data
  - `random_state=42` ensures reproducibility
  - Follows the same format as linear regression

### 5. **Model Training and Prediction**
- **Training Phase**: `model.fit(X_train, Y_train)` - Fits the model to training data
- **Testing Phase**: `model.predict(X_test)` - Makes predictions on test data
- **Storage**: Predictions stored in `Y_pred` variable for evaluation

### 6. **Model Evaluation**
- **Classification vs. Regression Metrics**:
  - **For Regression Models**: Use R² score, Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE)
  - **For Classification Models**: Use Accuracy Score (NOT R² score - this is a common mistake)
- **Accuracy Achieved**: ~90% accuracy on the bank deposit prediction task
- **Important Note**: Using R² score for classification is incorrect; always use accuracy score for evaluating classification models

### 7. **Confusion Matrix (Not Yet Covered)**
- **Concept**: Foundation for understanding classification model performance
- **Related Metrics**: Precision, Recall, and Accuracy are derived from confusion matrix
- **When Covered**: Will be explained in upcoming tutorials after formal lecture coverage
- **Importance**: Essential for proper evaluation of classification models

## Key Takeaways

1. **Model Selection**: Choose logistic regression for binary classification problems; use appropriate evaluation metrics
2. **Data Preprocessing**: Always check for and handle null values, duplicates, and outliers before modeling
3. **Encoding Requirement**: Convert all categorical data to numerical format before training
4. **Train-Test Consistency**: Use same encoding and preprocessing on both training and testing data
5. **Metric Selection**: Never confuse regression and classification evaluation metrics
6. **Context Matters**: Data handling decisions (e.g., outlier removal) depend on domain knowledge and data characteristics
7. **Hands-On Practice**: Similar structure to linear regression makes logistic regression easier to implement with practice

## Recommended Practice
- Implement logistic regression on different datasets to strengthen understanding
- Review linear regression concepts as foundation for logistic regression
- Wait for confusion matrix lecture coverage for deeper evaluation insights
- Experiment with outlier removal to see impact on model performance

### `skill.md`

# Skill Analysis (`skill.md`) — 11. Tutorial Session - 12

- **Date:** 10 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-10`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 4,679 characters

## 1. Core Topics & Concepts Covered
- Logistic Regression and Bank Deposit Classification
- Overview
- Main Topics Covered
- 1. Introduction to Logistic Regression
- 2. Data Loading and Preprocessing
- 3. Data Encoding
- 4. Model Implementation
- 5. Model Training and Prediction
- 6. Model Evaluation
- 7. Confusion Matrix (Not Yet Covered)
- Key Takeaways
- Recommended Practice

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_174616_1kNUjI6spS0ELSAo7mOPaCT7qNtwZlhMK.ipynb` (33 cells)
**Notebook Sections:** `problem statement`
**Libraries / Imports:** `from sklearn.linear_model import LogisticRegression`, `from sklearn.metrics import *`, `from sklearn.model_selection import train_test_split`, `from sklearn.preprocessing import LabelEncoder`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`, `import seaborn as sns`

**Sample Code Block from Class Notebook:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 4. Key Session Takeaways
1. **Model Selection**: Choose logistic regression for binary classification problems; use appropriate evaluation metrics
2. **Data Preprocessing**: Always check for and handle null values, duplicates, and outliers before modeling
3. **Encoding Requirement**: Convert all categorical data to numerical format before training
4. **Train-Test Consistency**: Use same encoding and preprocessing on both training and testing data
5. **Metric Selection**: Never confuse regression and classification evaluation metrics
6. **Context Matters**: Data handling decisions (e.g., outlier removal) depend on domain knowledge and data characteristics
7. **Hands-On Practice**: Similar structure to linear regression makes logistic regression easier to implement with practice

## 5. Chronological Study Flow
- **Before This:** [<- 10. Academic Session 20 - Decision Trees - How They Work and When to Use Them](../10_2026-11-07_Academic_Academic-Session-20-Decision-Trees-How-They-Work-and-Wh/links.md)
- **After This:** [12. Program Coordinator Connect ->](../12_2026-11-13_Connect_Program-Coordinator-Connect/links.md)


---

## Entry: `12_2026-11-13_Connect_Program-Coordinator-Connect`

### `summary.md`

# 12. Program Coordinator Connect

- **Session ID:** `174615`
- **Date & Time:** 13 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-13`)
- **Type:** Connect — Policy & Updates (Non-Exam)
- **Instructor / Host:** Himanshu Sagar
- **Tags:** Live, Engagement, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Program Interconnect Session Overview

This session was a general announcement and Q&A meeting for the Program Interconnect participants. The instructor addressed key program updates, upcoming evaluations, and participant concerns while managing technical difficulties.

## Key Announcements

- **Masterclass Session**: A revisiting of Masterclass 2 focusing on sensors and actuators is scheduled, with details available on the LMS (Learning Management System). Participants are encouraged to join this session as they did previously.

- **Masterclass Timing**: The session is scheduled for 1:8:3M (1:30 PM) sharp.

## First Evaluation Details

- **Tentative Date**: The first evaluation is expected in the **first week of December**. This is a tentative timeframe subject to confirmation.

- **Confirmation Timeline**: Exact dates and complete evaluation details will be communicated 7-10 days prior to the evaluation through multiple channels:
  - Email (primary channel with detailed information)
  - LMS announcements
  - WhatsApp direct messages

- **Syllabus Coverage**: The evaluation will cover **Module 1 and Module 2**. A separate PDF with specific lecture IDs and relevant lectures will be provided in the formal communication.

## Evaluation Format and Structure

- **Question Types**: The evaluation will include multiple question formats:
  - MCQ (Multiple Choice Questions)
  - MSQ (Multiple Select Questions)
  - NAD type questions
  - Other standard question formats used across different batches

- **Question Bank**: A specific question bank will not be provided; participants are expected to prepare based on the covered modules and lecture materials.

- **Additional Details**: Any format changes or additional information will be communicated in writing via detailed email 7-10 days before the evaluation date.

## General Guidelines

- Participants are encouraged to reach out directly with any concerns or conflicts regarding evaluation dates and college exam schedules.
- The instructor remains available for queries and clarifications throughout the program.

### `skill.md`

# Skill Analysis (`skill.md`) — 12. Program Coordinator Connect

- **Date:** 13 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-13`)
- **Session Type:** `Connect` (Policy & Updates (Non-Exam))
- **Instructor / Host:** Himanshu Sagar
- **AI Summary Coverage:** 2,088 characters

## 1. Core Topics & Concepts Covered
- Program Interconnect Session Overview
- Key Announcements
- First Evaluation Details
- Evaluation Format and Structure
- General Guidelines

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Program Coordinator Connect covers batch schedules, exam rules, Construct Day workshops, and progression criteria (non-exam policy guidance).

## 5. Chronological Study Flow
- **Before This:** [<- 11. Tutorial Session - 12](../11_2026-11-10_Tutorial_Tutorial-Session-12/links.md)
- **After This:** [13. Revisiting Masterclass: Sensors and Activation ->](../13_2026-11-13_Revisiting-Masterclass_Revisiting-Masterclass-Sensors-and-Activation/links.md)


---

## Entry: `13_2026-11-13_Revisiting-Masterclass_Revisiting-Masterclass-Sensors-and-Activation`

### `summary.md`

# 13. Revisiting Masterclass: Sensors and Activation

- **Session ID:** `176228`
- **Date & Time:** 13 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-13`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.linkedin.com/in/amit-tiwari-0b1284227/

---

## Official LMS AI Summary

### Introduction to Robotics: Actuation, SLAM, and Autonomous Navigation

This session builds on foundational concepts of autonomous mobile robots, diving deeper into how robots physically move and navigate through their environments using advanced algorithms and controllers.

## Recap of Previous Session

- **Autonomous Robot Definition**: A robot that independently decides how to move from point A to point B
- **Three-Layer Architecture**: 
  - Perception (understanding the environment)
  - Decision Making (planning paths)
  - Navigation (executing movement)
- **Sensors Covered**: LIDAR (2D and 3D), RGB/depth cameras, ultrasonic sensors, IMUs, and wheel encoders
- **Key Concepts**: Localization and SLAM (Simultaneous Localization and Mapping)

## Live Demonstration of Autonomous Navigation

The instructor demonstrated a real robot in a lab environment performing autonomous navigation:
- **Dashboard System**: A mapped environment with marked locations (tables T1-T6)
- **Autonomous Movement**: Robot autonomously navigated from one table to another by receiving a goal coordinate
- **Path Planning**: The robot planned optimal routes and followed them while avoiding obstacles and people
- **Optimization**: Robot was optimized for minimum time navigation

## Actuation: How Robots Move

### Overview of Actuators
Actuators convert electrical signals into mechanical energy, enabling robot movement. Motors are the primary actuators in robotics.

### Types of Motors

**Brushed DC Motors**
- Simple, cheap, and easy to drive
- Disadvantages: brushes wear out, creates sparks, noisy
- Applications: Small toy robots, line followers, maze solvers

**BLDC Motors (Brushless DC Motors)**
- Highly efficient, durable, and power-dense
- Requires a controller and rotor position sensing
- Hall sensors provide feedback signals (100, 110, 010, etc.) to track motor rotation
- Applications: Drones, e-bikes, AMRs (Autonomous Mobile Robots)
- Three-phase windings (U, V, W) require three-phase electrical input

**Hub Motors**
- Motor integrated directly inside the wheel tire
- Advantages: Compact, everything self-contained, no separate tire attachment needed
- No gear reduction, so speed control is direct
- Cost-effective (₹2,000-4,000 for standard sizes)
- Best for AMRs with limited chassis space

**Servo Motors**
- Equipped with gears and precise angle control
- Limited range and torque
- Applications: Robotic arms, joint control, steering mechanisms, grippers

**Stepper Motors**
- Move in discrete steps rather than smoothly
- Require high precision
- Applications: 3D printers, CNC machines

**Linear Actuators**
- Push or pull in straight lines
- Can be screw-based or linear motor-based

### Motor Selection for Autonomous Vehicles

- **Heavy vehicles with precision requirements**: BLDC motors with optical encoders and separate tires
- **Compact AMRs**: Hub motors (self-contained, space-efficient)
- **Electric vehicles (EVs)**: Hub motors exclusively
- **Drones**: BLDC motors with very high speeds

### Motor Controllers and Drivers

- **Purpose**: Convert low-voltage control signals (5V) into high-voltage power (12-24V) needed by motors
- **Hub Motor Controller**: Manages three-phase power input and receives hall sensor feedback
- **DC Motor Controller**: Amplifies signals using pulse width modulation (PWM)

## Encoders and Feedback Systems

### Why Encoders Are Essential

**Open Loop Problem**: Without feedback, commands don't guarantee execution:
- Motor told to rotate 5 times but only rotates 3 times due to friction or load
- Robot has no knowledge of actual movement

**Feedback Solution**: Encoders provide real-time motor rotation data, enabling:
- Accurate odometry (distance traveled measurement)
- Load compensation
- Precision course correction
- Path accuracy for autonomous navigation

### Types of Encoders

**Incremental Optical Encoders**
- Uses IR sensors detecting light through slots
- High precision and accuracy
- Higher cost
- Minimal electromagnetic interference

**Incremental Magnetic Sensors**
- Counts magnet passes as wheel rotates
- Good accuracy at lower cost
- Sensitive to external magnetic fields

**Absolute/Gray Coded Motors**
- Per-angle movement measurement
- Very high accuracy
- Applications: Robotic arms requiring precise positioning

**Hall Effect Sensors**
- Built into BLDC motors
- Three sensors (H1, H2, H3) detect shaft position
- Signals: 100, 110, 010, 011, 001 represent rotation steps
- Affected by external magnetic interference

### Distance Calculation Formula

**Distance = (Number of Counts / Counts per Revolution) × 2πr**

Where r is the wheel radius. This calculation determines total distance traveled based on encoder feedback.

## SLAM: Simultaneous Localization and Mapping

### Definition and Purpose

SLAM enables robots to:
- **Localize**: Determine current position and orientation
- **Map**: Build environmental map simultaneously
- Create map without pre-existing knowledge of the space

### Two Navigation Approaches

**1. Pre-Built Map Method**
- Create and save a map during initial exploration
- Robot navigates using saved map
- Requires training/calibration phase

**2. Real-Time Mapping (Free Roam)**
- Simultaneously create map while navigating
- No pre-existing map required
- Cannot direct robot to specific locations (free movement only)

### SLAM Configuration Parameters

Essential sensor data for SLAM:
- **Odometry**: Robot movement distance (from wheel encoders)
- **Base Link**: Robot's central reference frame with all sensor connections
- **LIDAR Scan Data**: Environmental perception from laser scanner

Key configurable parameters:
- **Resolution**: Map grid size (e.g., 5cm = 0.05)
- **Maximum Laser Range**: 6-12 meters depending on environment size
- **Minimum Laser Range**: Typically 20cm to ignore nearby obstacles
- **Minimum Travel Distance**: Frequency of map updates (e.g., 10cm)
- **Loop Closing**: Corrects drift when robot returns to starting point

### SLAM Algorithms

**Slam Toolbox**
- Works with 2D LIDAR and odometry
- Produces 2D occupancy grid
- Best for standard indoor AMRs with Nav2
- Efficient pose estimation

**Cartographer**
- Supports larger environments and 3D LIDARs
- Suitable for extensive outdoor mapping
- Creates 2D grids with enhanced accuracy

**RTAB-Map (Appearance-based Loop Closure)**
- Uses RGB-D cameras or depth cameras
- Produces both 2D grids and 3D point clouds
- Enables full 3D environment mapping
- Applications: Complex indoor/outdoor environments

## NAV2: Navigation Stack

### Purpose and Architecture

NAV2 (Navigation 2) takes multiple inputs to produce autonomous navigation:

**Inputs:**
- Map (static environment)
- Current pose (robot position and orientation)
- Odometry (movement data)
- Sensor data (LIDAR scans)
- Goal coordinates (destination)

**Output:**
- Command velocity (linear velocity: V)
- Angular velocity (ω/omega)
- Motor commands for movement execution

### Key NAV2 Components

**Motion Planning**
- Computes optimal path from current position to goal
- Optimization options: minimum time, minimum distance, minimum energy
- Outputs velocity commands (V and ω pairs)

**Path Optimization**
- Plans route considering environmental constraints
- Can optimize for different objectives based on configuration

**Path Smoothing**
- Converts zigzag paths into smooth curves
- Reduces jerky movements
- Improves user experience

**Controllers**
- **MPPI Controller**: Can re-plan paths if robot gets stuck; uses MPC (Model Predictive Control) with custom cost functions
- **DWA Controller**: Dynamic Window Approach for obstacle avoidance

**Behavior Trees**
- Define robot behavior in various situations:
  - What to do when stuck
  - Recovery strategies (rotate, back up, replan)
  - Fallback procedures

**Velocity Smoother**
- Prevents abrupt acceleration changes
- Reduces mechanical stress
- Example: Smooth acceleration from 5 cm/s to 10 cm/s in increments

**Collision Monitor**
- Maintains safety distances
- Implements safety patterns
- Prevents collisions with obstacles

**Differential Drive Model**
- Each tire controlled independently
- Enables smooth turning and precise maneuvers
- Standard for most AMRs

### NAV2 Navigation Parameters

**Velocity Control**
- Minimum velocity: 1 cm/s
- Maximum velocity: Configurable (robot demo uses 0.5 m/s)
- Minimum acceleration: -0.4 m/s²
- Acceleration rate: 0.2 m/s²

**Goal Alignment Tuning**
- Weight parameters control precision
- Higher weight: strict goal adherence
- Lower weight: allows compromises for faster navigation
- Forward preference: Controls reverse movement tendency

### Navigation Framework Workflow

1. **Waypoint Follower**: Enables multi-point navigation to marked locations (tables, stations)
2. **Behavior Tree Navigator**: Plans paths between poses (x, y, θ coordinates)
3. **Path Smoother Server**: Smooths navigation paths
4. **Controller Server**: Manages velocity during movement
5. **Behavior Server**: Handles recovery and contingency situations

## Practical Implementation

### Configuration Files (YAML Format)

Robot parameters are configured in YAML files specifying:
- Hardware requirements (LIDAR type, motor specifications)
- Sensor topics (data streams from sensors)
- Navigation objectives (optimization criteria)
- Safety thresholds
- Plugin selections

### Software Stack Integration

- All components (SLAM, NAV2, controllers, behaviors) run in **Robot Operating System (ROS)**
- Pre-built libraries and plugins eliminate need for custom coding
- Parameters adjusted through configuration files for different hardware/environments
- Open-source community provides extensive documentation and examples

## Key Takeaways

- **Actuators**: Motors convert electrical to mechanical energy; BLDC and hub motors are industry standard for AMRs
- **Feedback**: Encoders enable precise movement tracking and autonomous control
- **SLAM**: Robots build maps while determining their position using LIDAR and odometry fusion
- **NAV2**: Comprehensive framework handling path planning, obstacle avoidance, velocity control, and behavior management
- **Integration**: Modern robotics leverages pre-built ROS libraries requiring parameter tuning rather than from-scratch development
- **Hardware-Software Balance**: Understanding both hardware capabilities and software configurations essential for effective autonomous navigation

### `skill.md`

# Skill Analysis (`skill.md`) — 13. Revisiting Masterclass: Sensors and Activation

- **Date:** 13 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-13`)
- **Session Type:** `Revisiting-Masterclass` (Exam-Tested (AVT Domain Revision))
- **Instructor / Host:** Amit Tiwari
- **AI Summary Coverage:** 10,416 characters

## 1. Core Topics & Concepts Covered
- Introduction to Robotics: Actuation, SLAM, and Autonomous Navigation
- Recap of Previous Session
- Live Demonstration of Autonomous Navigation
- Actuation: How Robots Move
- Overview of Actuators
- Types of Motors
- Motor Selection for Autonomous Vehicles
- Motor Controllers and Drivers
- Encoders and Feedback Systems
- Why Encoders Are Essential
- Types of Encoders
- Distance Calculation Formula
- SLAM: Simultaneous Localization and Mapping
- Definition and Purpose
- Two Navigation Approaches
- SLAM Configuration Parameters

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Review AV Stack (Sense -> Understand -> Decide -> Act), SAE levels (L0–L5), sensor fusion trade-offs (Camera, LiDAR, Radar, Ultrasonic), and domain definitions for MCQs.
- Note negative marking (`+4 / -1 / 0`): double-check subtle distractors in Autonomous Vehicle domain MCQs.

## 4. Key Session Takeaways
- **Actuators**: Motors convert electrical to mechanical energy; BLDC and hub motors are industry standard for AMRs
- **Feedback**: Encoders enable precise movement tracking and autonomous control
- **SLAM**: Robots build maps while determining their position using LIDAR and odometry fusion
- **NAV2**: Comprehensive framework handling path planning, obstacle avoidance, velocity control, and behavior management
- **Integration**: Modern robotics leverages pre-built ROS libraries requiring parameter tuning rather than from-scratch development
- **Hardware-Software Balance**: Understanding both hardware capabilities and software configurations essential for effective autonomous navigation

## 5. Chronological Study Flow
- **Before This:** [<- 12. Program Coordinator Connect](../12_2026-11-13_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees ->](../14_2026-11-14_Academic_Academic-Session-21-Random-Forests-Stronger-Predictions/links.md)


---

## Entry: `14_2026-11-14_Academic_Academic-Session-21-Random-Forests-Stronger-Predictions`

### `summary.md`

# 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees

- **Session ID:** `176225`
- **Date & Time:** 14 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-14`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1B8yyF2N7dxQoiCeaHnxQ58G-yBGtUvUr?usp=sharing

---

## Official LMS AI Summary

### Overview of Evaluation Metrics, Classification Performance, and Random Forest

## Introduction to Model Evaluation

When creating machine learning models, it is essential to validate and evaluate their performance. **Evaluation metrics** serve as performance measures to understand the quality and effectiveness of a model. Rather than just knowing the percentage of correct predictions, we need to understand the types of mistakes the model makes and categorize different error scenarios.

## Confusion Matrix and Classification Terms

A **confusion matrix** is a representation that segregates different types of mistakes a model makes by showing all possible combinations of actual vs. predicted values for binary classification problems.

### Four Key Terms:

- **True Positive (TP)**: Actual positive and predicted positive (correctly identified positive case)
- **True Negative (TN)**: Actual negative and predicted negative (correctly identified negative case)
- **False Positive (FP)**: Actual negative but predicted positive (incorrectly predicted as positive)
- **False Negative (FN)**: Actual positive but predicted negative (incorrectly predicted as negative)

**Example Use Case**: In disease prediction, True Positive means the model correctly predicted the patient has the disease, while False Negative means the model missed identifying a patient who actually has the disease.

## Evaluation Metrics for Classification Models

### Accuracy
- **Definition**: Percentage of total predictions that were correct
- **Formula**: (TP + TN) / (TP + TN + FP + FN)
- **Limitation**: Accuracy alone is insufficient, especially when dealing with imbalanced classes (where one class significantly outnumbers another)

### Precision
- **Definition**: Of all positive predictions made, how many were actually correct?
- **Formula**: TP / (TP + FP)
- **Use Case**: Prefer precision when you need to reduce false positives
- **Example**: In email spam detection, precision measures what percentage of emails marked as spam are actually spam

### Recall
- **Definition**: Of all actual positive cases, how many did the model correctly identify?
- **Formula**: TP / (TP + FN)
- **Use Case**: Prefer recall when you need to reduce false negatives
- **Example**: In disease detection, recall measures what percentage of actual disease cases were correctly identified

### F1 Score
- **Definition**: Harmonic mean of precision and recall, providing a balanced combination of both metrics
- **Formula**: 2 × (Precision × Recall) / (Precision + Recall)
- **Importance**: Useful when you need to consider both precision and recall equally

## Class Imbalance Problem

When one class is significantly more frequent than another (e.g., 99% genuine transactions vs. 1% fraudulent transactions), high accuracy alone is misleading. A model could achieve 99% accuracy by always predicting the majority class while missing all fraud cases. This is why precision, recall, and F1 score become critical evaluation metrics.

## Random Forest - Ensemble Learning Approach

### Concept of Ensemble Learning

**Ensemble learning** combines multiple machine learning models together to predict a final outcome, similar to seeking multiple opinions before making a decision. This approach is more robust than relying on a single model.

### Decision Tree vs. Random Forest

| Aspect | Decision Tree | Random Forest |
|--------|--------------|---------------|
| Number of Trees | Uses one tree | Uses multiple trees |
| Model Predictions | One model makes prediction | Multiple models make predictions |
| Sensitivity | Highly sensitive to training data | Comparatively more stable |
| Training Speed | Faster to train | Slower to train |
| Overfitting Risk | Higher | Lower |

### How Random Forest Works

**Bootstrap Sampling**
- Randomly select observations from the original dataset **with replacement**
- This means the same data point can be picked multiple times
- Create multiple different samples for different decision trees

**Training Process**
- Train separate decision trees on each bootstrap sample
- Each tree considers only a **random subset of features** at each split
- This ensures diversity among trees—each tree learns slightly different patterns

**Feature Selection**
- Unlike traditional decision trees that consider all features, random forest randomly selects a subset of features for each split
- This random feature selection ensures that different trees focus on different aspects of the data
- Example: Tree 1 might use features 2, 5, 6; Tree 2 might use features 1, 3, 4; Tree 3 might use features 8, 9, 10

**Combining Predictions**
- For **classification problems**: Use majority voting to determine the final class
- For **regression problems**: Use average (or other aggregation methods) of predictions from all trees

### Bagging (Bootstrap Aggregating)

**Definition**: Combination of bootstrapping and aggregation
- **Bootstrapping**: Creating different samples from the original dataset using sampling with replacement
- **Aggregation**: Combining predictions from different models

**Random Forest as an Example of Bagging**: Random forest implements bagging by first bootstrapping data samples and then aggregating predictions from multiple decision trees trained on these samples.

## Key Takeaways

- Evaluation metrics (accuracy, precision, recall, F1 score) are fundamental to assessing model performance throughout your career
- Understanding confusion matrix and the four classification outcomes (TP, TN, FP, FN) is essential
- Random forest improves upon single decision trees by combining multiple diverse trees through bootstrap sampling and random feature selection
- Ensemble learning provides more stable and robust predictions compared to single models
- Different metrics serve different purposes depending on the business problem and the cost of different types of errors

### `skill.md`

# Skill Analysis (`skill.md`) — 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees

- **Date:** 14 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-14`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,906 characters

## 1. Core Topics & Concepts Covered
- Overview of Evaluation Metrics, Classification Performance, and Random Forest
- Introduction to Model Evaluation
- Confusion Matrix and Classification Terms
- Four Key Terms:
- Evaluation Metrics for Classification Models
- Accuracy
- Precision
- Recall
- F1 Score
- Class Imbalance Problem
- Random Forest - Ensemble Learning Approach
- Concept of Ensemble Learning
- Decision Tree vs. Random Forest
- How Random Forest Works
- Bagging (Bootstrap Aggregating)
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_176225_1B8yyF2N7dxQoiCeaHnxQ58G-yBGtUvUr.ipynb` (20 cells)

**Sample Code Block from Class Notebook:**
```python
# total = 10
# correct = 7
# incorrect = 3
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Random Forest = **Bagging** (bootstrap sampling with replacement) + **Feature Randomness** (`max_features` per split) to decorrelate trees and reduce **variance**.
- Out-of-Bag (OOB) samples (~36.8% unused per tree) act as built-in validation.
- Feature importance can be biased toward high-cardinality continuous features; permutation importance is more reliable.

## 4. Key Session Takeaways
- Evaluation metrics (accuracy, precision, recall, F1 score) are fundamental to assessing model performance throughout your career
- Understanding confusion matrix and the four classification outcomes (TP, TN, FP, FN) is essential
- Random forest improves upon single decision trees by combining multiple diverse trees through bootstrap sampling and random feature selection
- Ensemble learning provides more stable and robust predictions compared to single models
- Different metrics serve different purposes depending on the business problem and the cost of different types of errors

## 5. Chronological Study Flow
- **Before This:** [<- 13. Revisiting Masterclass: Sensors and Activation](../13_2026-11-13_Revisiting-Masterclass_Revisiting-Masterclass-Sensors-and-Activation/links.md)
- **After This:** [15. Academic Session 22 - Classification Metrics and Model Comparison ->](../15_2026-11-15_Academic_Academic-Session-22-Classification-Metrics-and-Model-Co/links.md)


---

## Entry: `15_2026-11-15_Academic_Academic-Session-22-Classification-Metrics-and-Model-Co`

### `summary.md`

# 15. Academic Session 22 - Classification Metrics and Model Comparison

- **Session ID:** `176227`
- **Date & Time:** 15 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-15`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1dRGOyqeVYgkME3nU411o__vpwcjGWPGo?usp=sharing

---

## Official LMS AI Summary

### Classification Metrics and Decision Tree Implementation

## Overview
This lecture covers the practical implementation of decision tree classification models with a focus on evaluation metrics. The session combines theoretical understanding with hands-on coding, including data preprocessing, model training, predictions, and comprehensive performance evaluation.

## Dataset Preparation and Exploration

- **Data Type Identification**: The dataset is classification-based (placement data with placed/unplaced target variable)
- **Data Analysis Methods**:
  - Use `.head()` to view first five rows
  - Use `.shape` to determine dataset dimensions
  - Use `.info()` for consolidated information including null values and data types
  - Use `.value_counts()` to identify class distribution
  - Use `.value_counts(normalize=True)` to calculate class proportions as percentages (industrial-standard approach)

- **Feature vs Target Separation**:
  - Features (X): Study hours and attendance
  - Target (Y): Placement status
  - Index should never be included as a feature since it adds no descriptive value
  - X is a pandas DataFrame; Y is a pandas Series

## Train-Test Split with Stratification

- **Basic Split**: Use `train_test_split()` with `test_size=0.25` for 25% test data
- **Key Parameters**:
  - `random_state=42`: Enables reproducible results across multiple runs
  - `stratify=y`: Maintains the same class proportion in both train and test sets as the original dataset, preventing random imbalance
  - Example: If original data is 40% positive and 60% negative, stratified split preserves this ratio in both sets
- **Output Dimensions**: Train and test sets split accordingly (e.g., 12×2 features for training, 4×2 for testing)

## Decision Tree Model Creation and Configuration

- **Model Initialization**: `DecisionTreeClassifier(random_state=42, max_depth=4, criterion='gini')`
- **Hyperparameter Explanation**:
  - `criterion='gini'`: Uses Gini impurity for selecting optimal splits
  - `max_depth=4`: Limits tree to maximum of 4 levels
  - `random_state=42`: Ensures reproducibility

- **Purpose of max_depth**:
  - Prevents overfitting by limiting model complexity
  - Without depth restrictions, trees create increasingly specific branches
  - Excessive branching leads to memorization of noise rather than learning general patterns
  - More levels = more specific conditions = higher risk of overfitting

## Model Training and Prediction

- **Training**: `model.fit(X_train, y_train)` - Trains the model on training data
- **Prediction**: `y_pred = model.predict(X_test)` - Generates predictions only on test data (X_test, never y_test)
- **Output**: Returns predicted class labels (e.g., 'no', 'yes', 'no', etc.)

## Classification Metrics and Evaluation

### Confusion Matrix Components
- **True Positives (TP)**: Correctly predicted positive cases
- **True Negatives (TN)**: Correctly predicted negative cases
- **False Positives (FP)**: Incorrectly predicted as positive
- **False Negatives (FN)**: Incorrectly predicted as negative
- **Access via**: `from sklearn.metrics import confusion_matrix`

### Key Performance Metrics

- **Accuracy**: (TP + TN) / (TP + TN + FP + FN)
  - Measures overall correctness of predictions
  - Calculated using `accuracy_score(y_test, y_pred)`

- **Precision**: TP / (TP + FP)
  - Measures accuracy of positive predictions
  - Indicates how many predicted positives were actually correct

- **Recall**: TP / (TP + FN)
  - Measures coverage of actual positive cases
  - Indicates what proportion of actual positives were correctly identified

- **F1 Score**: 2 × (Precision × Recall) / (Precision + Recall)
  - Harmonic mean of precision and recall
  - Useful when classes are imbalanced

### Classification Report
- Use `classification_report(y_test, y_pred)` to get precision, recall, and F1 score for each class simultaneously
- Provides class-wise performance metrics in a single output
- Eliminates need for manual metric calculation

## Important Considerations

- **Defining Positive and Negative**: Always establish what constitutes positive vs negative outcome before error analysis
- **Error Types Depend on Definition**: 
  - Same prediction error can be classified differently based on positive/negative definition
  - False Positive: Model predicts positive when actual is negative
  - False Negative: Model predicts negative when actual is positive
- **Model Evaluation Purpose**: To understand how accurately the model makes predictions on unseen data

## Code Imports Summary
Essential libraries: Pandas, NumPy, Matplotlib (data analytics); DecisionTreeClassifier (model); train_test_split (data splitting); accuracy_score, classification_report (metrics); confusion_matrix (error analysis)

### `skill.md`

# Skill Analysis (`skill.md`) — 15. Academic Session 22 - Classification Metrics and Model Comparison

- **Date:** 15 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-15`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 4,765 characters

## 1. Core Topics & Concepts Covered
- Classification Metrics and Decision Tree Implementation
- Overview
- Dataset Preparation and Exploration
- Train-Test Split with Stratification
- Decision Tree Model Creation and Configuration
- Model Training and Prediction
- Classification Metrics and Evaluation
- Confusion Matrix Components
- Key Performance Metrics
- Classification Report
- Important Considerations
- Code Imports Summary

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_176227_1dRGOyqeVYgkME3nU411o__vpwcjGWPGo.ipynb` (35 cells)
**Notebook Sections:** `Linkedin: https://www.linkedin.com/in/aditya-jain-iit-bombay/`
**Libraries / Imports:** `from sklearn import tree`, `from sklearn.metrics import accuracy_score`, `from sklearn.metrics import classification_report`, `from sklearn.metrics import confusion_matrix`, `from sklearn.model_selection import train_test_split`, `from sklearn.tree import DecisionTreeClassifier`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.metrics import classification_report
from sklearn import tree
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Confusion matrix layout: `TP`, `FP` (Type I error / False Alarm), `FN` (Type II error / Miss), `TN`.
- `Precision = TP / (TP + FP)` (how reliable positive flags are); `Recall = TP / (TP + FN)` (how few positives were missed); `F1 = 2*P*R / (P + R)`.
- Accuracy is misleading on **imbalanced classes**; inspect PR-AUC vs ROC-AUC (`ROC` plots `TPR` vs `FPR`).

## 5. Chronological Study Flow
- **Before This:** [<- 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees](../14_2026-11-14_Academic_Academic-Session-21-Random-Forests-Stronger-Predictions/links.md)
- **After This:** [16. Tutorial Session - 13 ->](../16_2026-11-17_Tutorial_Tutorial-Session-13/links.md)


---

## Entry: `16_2026-11-17_Tutorial_Tutorial-Session-13`

### `summary.md`

# 16. Tutorial Session - 13

- **Session ID:** `176229`
- **Date & Time:** 17 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-17`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Overview of Machine Learning Concepts and Decision Tree Implementation

This lecture provided a comprehensive review of supervised learning concepts, with a focus on decision trees, confusion matrices, and practical hands-on implementation.

## Machine Learning Hierarchy

- **Supervised Learning**: Divided into two main categories
  - Regression: Linear Regression
  - Classification: Logistic Regression, Decision Trees, Random Forest
- **Unsupervised Learning**: Yet to be covered
- Note: Decision Trees and Random Forest support both regression and classification tasks

## Decision Trees: Core Concepts

### Definition and Structure
- A decision tree is a flowchart-like structure that makes decisions by asking sequential yes/no questions
- **Real-world example**: Loan approval process checks income → credit score → final decision
- **Components**:
  - **Root Node**: Initial question/condition
  - **Decision Nodes**: Intermediate questions
  - **Branches**: Paths based on answers
  - **Leaf Nodes**: Final outcomes/decisions

### Three Critical Concepts

**1. Entropy**
- Measures how mixed or impure the data is
- Range: 0 to 1
  - Entropy = 0: Pure data (clear decision)
  - Entropy = 1: Maximum confusion (50-50 split)
- Lower entropy indicates better data purity and easier decision-making
- Example: If 90% prefer destination A and 10% prefer B, entropy is low (good); if 50-50 split, entropy is high (confusing)

**2. Information Gain**
- Identifies which question/feature reduces confusion the most
- Determines which feature becomes the root node or next decision point
- Higher information gain = more important feature for splitting
- Selection criterion: Feature with highest information gain reduces impurity most effectively

**3. Gini Impurity (Gini Index)**
- Similar purpose to entropy but different formula
- Range: 0 to 0.5
- Both measure impurity in data
- **Key Differences**:
  - Gini Index: Splits on lowest Gini impurity
  - Entropy: Splits on highest information gain
  - Gini Index is computationally faster than entropy
  - Gini Index is more commonly used in practice

## Confusion Matrix: Understanding Model Performance

### Structure and Components
- **Actual vs Predicted**: Matrix compares true labels against model predictions
- **Four Outcomes**:
  - **True Positive (TP)**: Correctly predicted positive (spam predicted as spam)
  - **True Negative (TN)**: Correctly predicted negative (not spam predicted as not spam)
  - **False Positive (FP)**: Incorrectly predicted positive (not spam predicted as spam)
  - **False Negative (FN)**: Incorrectly predicted negative (spam predicted as not spam)

### Key Performance Metrics

**Accuracy**
- Formula: (TP + TN) / (TP + TN + FP + FN)
- Represents overall correctness of predictions
- **Limitation**: Unreliable with imbalanced datasets
  - Example: 950 genuine and 50 fraudulent transactions; predicting all as genuine gives 95% accuracy but is a poor model

**Precision**
- Formula: TP / (TP + FP)
- Answers: "Of positive predictions, how many were correct?"

**Recall (Sensitivity)**
- Formula: TP / (TP + FN)
- Answers: "Of actual positives, how many did we find?"

### Critical Insight on Imbalanced Data
- Accuracy can be misleading with imbalanced datasets
- Use Precision and Recall instead to evaluate model performance accurately
- Classification Report: Provides comprehensive metrics in one place

## Linear Regression Assumptions

Understanding assumptions helps identify when linear regression is appropriate:

1. **Linearity**: Linear relationship between independent and dependent variables
2. **Independence of Errors**: Errors should not depend on each other
3. **Homoscedasticity**: Constant variance of residuals across all levels
4. **Normality of Errors**: Errors should follow normal distribution
5. **No Multicollinearity**: Independent variables should not be correlated with each other

### Multicollinearity Issue
- Occurs when independent variables are highly correlated
- **Consequence**: Unstable coefficient estimates
- **Example**: House price prediction where square footage, area, and dimensions are related
- **Solution**: Variance Inflation Factor (VIF) helps identify and remove problematic correlated variables

## Practical Hands-On: Decision Tree Implementation

### Dataset: Heart Disease Prediction
- **Target Variable**: 0 (no heart disease) or 1 (has heart disease)
- **Problem Type**: Binary Classification
- **Features**: Age, sex, chest pain, blood pressure, and other medical indicators

### Implementation Steps
1. Load and explore dataset
2. Handle missing values and duplicates
3. Identify and treat outliers
4. Apply label encoding where needed
5. Build Decision Tree Classifier
6. Evaluate using accuracy and classification report

### Hyperparameter Tuning
- Adjusting parameters like `max_depth` and `criterion` to optimize model performance
- Not about finding single correct values, but optimizing for best accuracy
- Example: `max_depth = 5` and `random_state = 42` are configurable parameters

## Key Takeaways

- Decision trees work by recursively splitting data to minimize impurity (entropy/Gini Index)
- Information gain guides feature selection for splits
- Confusion matrix provides detailed insight into classification performance beyond simple accuracy
- Accuracy alone is insufficient for imbalanced datasets; use Precision and Recall
- Understanding linear regression assumptions prevents model misuse
- Hands-on practice with real datasets reinforces theoretical concepts
- Interactive tools and simulators enhance learning effectiveness

### `skill.md`

# Skill Analysis (`skill.md`) — 16. Tutorial Session - 13

- **Date:** 17 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-17`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 5,605 characters

## 1. Core Topics & Concepts Covered
- Overview of Machine Learning Concepts and Decision Tree Implementation
- Machine Learning Hierarchy
- Decision Trees: Core Concepts
- Definition and Structure
- Three Critical Concepts
- Confusion Matrix: Understanding Model Performance
- Structure and Components
- Key Performance Metrics
- Critical Insight on Imbalanced Data
- Linear Regression Assumptions
- Multicollinearity Issue
- Practical Hands-On: Decision Tree Implementation
- Dataset: Heart Disease Prediction
- Implementation Steps
- Hyperparameter Tuning
- Key Takeaways

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 4. Key Session Takeaways
- Decision trees work by recursively splitting data to minimize impurity (entropy/Gini Index)
- Information gain guides feature selection for splits
- Confusion matrix provides detailed insight into classification performance beyond simple accuracy
- Accuracy alone is insufficient for imbalanced datasets; use Precision and Recall
- Understanding linear regression assumptions prevents model misuse
- Hands-on practice with real datasets reinforces theoretical concepts
- Interactive tools and simulators enhance learning effectiveness

## 5. Chronological Study Flow
- **Before This:** [<- 15. Academic Session 22 - Classification Metrics and Model Comparison](../15_2026-11-15_Academic_Academic-Session-22-Classification-Metrics-and-Model-Co/links.md)
- **After This:** [17. Program Coordinator Connect ->](../17_2026-11-20_Connect_Program-Coordinator-Connect/links.md)


---

## Entry: `17_2026-11-20_Connect_Program-Coordinator-Connect`

### `summary.md`

# 17. Program Coordinator Connect

- **Session ID:** `177050`
- **Date & Time:** 20 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-20`)
- **Type:** Connect — Policy & Updates (Non-Exam)
- **Instructor / Host:** Himanshu Sagar
- **Tags:** Live, Engagement, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### PC Connect Session - Program Updates and Evaluation Guidelines

## Overview
This session focused on providing students with important updates regarding module evaluations, exam patterns, project requirements, and scheduling information. The instructor emphasized the importance of utilizing remaining tutorial sessions for concept clarification and exam preparation.

## Module Evaluation Details

**Evaluation Schedule:**
- Module 1 and 2 evaluations scheduled for **20th December** (tentative date)
- Confirmed details will be communicated via email, WhatsApp, and LMS announcement 7-10 days prior to the exam
- Students should regularly check LMS announcements for updates

**Exam Format:**
- Question types include MCQ (Multiple Choice Questions), MSQ (Multiple Select Questions), NAD (Numerical Answer Questions), and potentially coding questions
- Full syllabus covers Module 1 and 2 content
- Detailed syllabus, lecture IDs, and lecture names will be provided in the pre-exam communication

**Important Exam Policies:**
- Module examinations are **online on LMS** platform
- Each module exam has **only one attempt** - no retakes available
- A demo evaluation will be provided before the actual exam to familiarize students with the proctoring setup and identify any technical difficulties

## Preparation Recommendations

**Students are encouraged to:**
- Utilize the remaining 3-4 tutorial sessions with the instructor (Divi Ma'am)
- Begin revising Module 1 content immediately
- Identify weaker concepts that require additional guidance
- Ask questions during tutorial sessions to clarify doubts
- Use the gap period effectively before the evaluation date

## Capstone Project Information

**Project Structure:**
- Only **one capstone project** will be completed throughout the course
- Timeline: Capstone project comes after module evaluations but before the final offline exam
- Students will receive **14-15 days** to complete the project
- Full guidance and communication mechanism will be provided for project completion
- Project is substantial enough to be valuable for resume and interview purposes

## One-on-One Guidance

- Students can book one-on-one sessions with Chandu (Curriculum Coordinator) or the instructor
- Instructions for scheduling one-on-one sessions are available in LMS announcements
- Support available for academic concerns and exam preparation strategies

## LMS and Schedule Updates

**Recent Issues Addressed:**
- Schedule visibility issues on LMS have been reported for the past two weeks
- These issues are being resolved by Monday or Tuesday of the upcoming week
- Complete December schedule will be visible on LMS, allowing students to plan accordingly
- All future schedule updates will be communicated in advance
- Students advised to check LMS announcements daily for schedule changes and important updates

**Content Access:**
- Course notes and content cannot be downloaded from LMS as per policy
- LMS access will remain available for minimum 6 months after program completion
- Students can revisit content multiple times during this period

## Student Feedback and Program Improvements

- October monthly feedback was positive and resulted in constructive changes
- Master classes have been revisited based on student feedback
- November feedback form will be sent via email and WhatsApp in 1-3 days
- Instructor requests continued student support and feedback for ongoing program improvements

## Important Reminders

- Attend all scheduled Saturday and Sunday classes (master classes and academic sessions)
- Check LMS announcements regularly - at minimum once daily before sleeping
- For quick issue resolution, reach out to the instructor directly via provided contact number during working hours
- Stay in communication channels (email, WhatsApp, LMS) for all announcements and updates

### `skill.md`

# Skill Analysis (`skill.md`) — 17. Program Coordinator Connect

- **Date:** 20 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-20`)
- **Session Type:** `Connect` (Policy & Updates (Non-Exam))
- **Instructor / Host:** Himanshu Sagar
- **AI Summary Coverage:** 3,849 characters

## 1. Core Topics & Concepts Covered
- PC Connect Session - Program Updates and Evaluation Guidelines
- Overview
- Module Evaluation Details
- Preparation Recommendations
- Capstone Project Information
- One-on-One Guidance
- LMS and Schedule Updates
- Student Feedback and Program Improvements
- Important Reminders

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Program Coordinator Connect covers batch schedules, exam rules, Construct Day workshops, and progression criteria (non-exam policy guidance).

## 5. Chronological Study Flow
- **Before This:** [<- 16. Tutorial Session - 13](../16_2026-11-17_Tutorial_Tutorial-Session-13/links.md)
- **After This:** [18. Masterclass 3: Introduction to ROS ->](../18_2026-11-21_Masterclass_Masterclass-3-Introduction-to-ROS/links.md)


---

## Entry: `18_2026-11-21_Masterclass_Masterclass-3-Introduction-to-ROS`

### `summary.md`

# 18. Masterclass 3: Introduction to ROS

- **Session ID:** `177047`
- **Date & Time:** 21 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-21`)
- **Type:** Masterclass — Exam-Tested (AVT Domain)
- **Instructor / Host:** Ms. G. Sakthipriya
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Introduction to Robot Operating System (ROS)

## Overview

This lecture provides a comprehensive introduction to Robot Operating System (ROS), covering its core advantages, computational graph architecture, applications in autonomous mobile robots, and practical workspace setup and development. ROS is presented as a meta-operating system that runs on top of standard operating systems and provides essential services for robotic applications through a distributed computing framework.

---

## Core Concepts and Advantages of ROS

### What is ROS?

- **Meta Operating System**: ROS is an open-source meta-operating system for robots that runs on top of Linux or Windows, adding robot-specific services rather than replacing the host OS
- **Key Services Provided**:
  - Hardware abstraction
  - Low-level device control
  - Message passing between processes
  - Package management
  - Tools for building and testing across multiple computers

### Primary Advantages

- **Free and Open Source**: No licensing fees; source code is accessible, modifiable, and shareable
- **Hardware Abstraction**: Enables code reusability across different robot platforms
- **Distributed Architecture**: Allows multiple programs (sensor drivers, perception, planning, control) to run on separate computers while functioning as a unified system
- **Extensive Tooling**: Provides command-line tools, graph viewers, and 3D visualizers (RViz) for debugging and visualization
- **Community Support**: Large global community with extensive documentation, tutorials, and thousands of available packages on Ross.org
- **Third-party Libraries**: Integration with computer vision, point cloud processing, and other specialized libraries
- **Ready-Made Functionality**: Pre-built packages for navigation, mapping, localization, and motion planning
- **Easy Prototyping**: Quickly assemble systems from existing components and refine only unique aspects
- **Simulation Support**: Tools like Gazebo enable software testing before deployment on real robots

### ROS Ecosystem Components

**Plumbing**: Publish-subscribe messaging infrastructure where publishers send data on named topics (e.g., camera images, LIDAR scans) and subscribers receive data without needing to know the publisher's identity

**Tools**: Configuration, launching, introspecting, debugging, visualizing, logging, and testing tools including ROS topic commands, ROS node commands, graph viewers, and RViz for 3D visualization

**Capabilities**: Ready-made robot functionality including:
  - Mobility: Navigation and path planning
  - Manipulation: Robot arm control
  - Perception: Object detection and map building from sensor data

**Community**: Global network of users and developers providing continuous improvement, integration, and documentation support

---

## ROS History and Evolution

### Development Timeline

- **2007**: ROS prototype created by Morgan at Stanford AI Lab as a research project to better connect robot software components
- **2010**: Official ROS 1.0 release (January), followed by distributions named alphabetically (Box Turtle, C Turtle, Diamond Back, Electric, Fuerte, Groovy, Hydro, Indigo, Jade, Kinetic)
- **2012-2015**: Community growth marked by RossCon annual developer conferences
- **2013**: ROS transitioned to Open Robotics Foundation (non-profit organization) to ensure long-term development independent of single companies
- **Community-Driven Development**: Each distribution maintains regular updates and improvements

### Motivation for ROS

ROS was created to break a problematic cycle in robotics research where:
1. Researchers publish papers with proof-of-concept robots
2. Code is written quickly but with poor quality prioritization
3. Subsequent labs attempt to build on previous work but struggle with messy, poorly documented code
4. Each lab rewrites software from scratch, creating redundancy and wasting research effort
5. The cycle repeats with no code reuse

ROS enables code sharing, reusability, and collaborative development across institutions.

---

## ROS Computational Graph

### Key Components

The computational graph is a network of ROS processes that process data together, consisting of:

**Nodes**: Executable programs within ROS packages that use client libraries to communicate with other nodes. Nodes can be:
  - Publishers (send data)
  - Subscribers (receive data)
  - Service servers (provide functionality)
  - Action servers (handle goal-based requests)

**Topics**: Named buses/channels where ROS nodes send messages. Any number of publishers and subscribers can connect to the same topic using standard message formats.

**Messages**: Data structures sent through topics, defined in `.msg` files. Messages can contain standard types (integers, floats, strings) or custom combinations.

**Services**: Request-reply communication mechanism where a client node sends a request to a service node, which responds. Used for one-time operations rather than continuous data flow.

**Actions**: Goal-based communication with feedback and results, suitable for long-running tasks.

**Parameters**: Configuration values stored on the ROS Master accessible to all nodes. Can be set as public (accessible by all nodes) or private (accessible only by specific nodes).

**ROS Master**: Central registry and coordinator that:
  - Connects all ROS nodes
  - Acts as DNS for nodes to locate one another
  - Handles parameter service management
  - Enables nodes to establish direct communication

**ROS Bag**: Data logging tool that records data from any ROS topics into `.bag` files for later analysis and playback, enabling data-driven debugging and testing.

### Communication Architecture

- Publishers inform the ROS Master when publishing to a topic
- Subscribers request the ROS Master to identify where to receive data
- Once connected, nodes communicate directly with each other
- Parameter server provides centralized configuration management

---

## ROS Applications: Autonomous Mobile Robots

### Workflow for Autonomous Navigation

The autonomous mobile robot system integrates environmental perception, mapping, and navigation:

1. **LIDAR Point Cloud Collection**: 3D point clouds with X (forward/backward), Y (left/right), and Z (vertical) coordinates capture spatial information about the environment and surrounding obstacles
2. **Floor Map Generation**: 2D reference layout of the environment (rooms, walls, grid) serves as input for mapping processes
3. **SLAM (Simultaneous Localization and Mapping)**: Algorithms combine point cloud data and floor maps to generate environmental representations
4. **Occupancy Grid Mapping**: Environment divided into individual cells, each marked as free (0), occupied (100), or unknown (-1)
5. **Autonomous Navigation**: Robot uses local and global cost maps to determine position and plan obstacle-free paths from point A to destination point B

### Map Types and Comparison

**2D Occupancy Grid Map**:
  - Top-down representation with cells indicating free/occupied space
  - Smaller data size and lower processing cost
  - Limited height information
  - Localization challenges if environment changes between mapping and navigation
  - Suitable for structured indoor environments

**3D SLAM Map**:
  - Complete spatial representation including height information (buildings, trees, overhead structures)
  - Larger data requirements and higher processing cost
  - Better obstacle detection and representation
  - Improved localization accuracy
  - Essential for autonomous vehicles navigating real-world environments

### LIDAR Sensor Specifications

- **2D LIDAR**: Lower point cloud density
- **3D LIDAR**: Point clouds at 50+ per second with detailed obstacle features
- **4D LIDAR**: Advanced systems providing 100-150 point clouds per second over extended ranges (up to 1000 meters), enabling detection of small objects at high vehicle speeds

### Path Planning and Navigation

- Robots use cost maps to identify safe routes
- Distance-based algorithms (e.g., A* algorithm) calculate optimal paths
- Real-time path adjustment when obstacles are encountered
- Visualization in RViz shows navigation stack, robot planning, and movement

---

## ROS Packages and Available Libraries

### Common ROS Packages by Functionality

**Motion Planning**: Computing collision-free paths or trajectories (e.g., MoveIt)

**Mapping and Localization**: Building maps and determining robot position (e.g., GMapping, AMCL)

**Navigation**: Moving robots from point A to point B while avoiding obstacles (e.g., move_base)

**Perception**: Processing sensor data from cameras and LIDAR for image processing and point cloud analysis (e.g., OpenCV, PCL)

**Coordinate Frame Representation**: Tracking relationships between coordinate frames over time (e.g., TF, TF2)

**Simulation**: Virtual environment testing before real-world deployment (e.g., Gazebo)

---

## Robots Using ROS

- **Boxer Mini 2.0**: Inspection and terrain measurement robot
- **RPA Carry Orders**: Autonomous mobile manipulator for indoor payload transport
- **Farm NG**: Autonomous electric micro tractor for agricultural applications
- **RoboVi**: Customizable humanoid platform for human-robot interaction research

---

## When to Use and When Not to Use ROS

### Beneficial Applications

- Multi-sensor, multi-actuator systems requiring distributed architecture
- Educational purposes for comprehensive robotics understanding
- Research projects seeking to avoid reinventing wheels and enable faster prototyping
- Long-term projects benefiting from community support and stability

### Limitations and Challenges

- **Steep Learning Curve**: Complex new concepts unfamiliar to many developers
- **Robot Modeling Difficulty**: Time-consuming URDF file creation for robot representation
- **Simulation Learning**: Gazebo integration with ROS requires significant effort
- **Multi-robot Complexity**: Challenges implementing distributed multi-robot applications
- **Real-time Limitations**: Limited support for real-time application development

---

## ROS File System and Package Structure

### File System Hierarchy

**Metapackages**: Collections of related packages

**Packages**: Primary ROS software units containing:
  - **Package Manifest** (`package.xml`): File format with package details including name, description, license, and dependencies
  - **Message Types** (`.msg` files): Data structure definitions for ROS messages stored in `msg/` folders
  - **Service Types** (`.srv` files): Request-response data structure definitions stored in `srv/` folders
  - Configuration files, documentation, and executable code

---

## ROS Workspace Creation and Development

### Workspace Structure

A standard ROS workspace contains three main directories:

- **src/**: Source code folder containing packages
- **build/**: Automatically generated by build tools, contains CMake and intermediate build files
- **devel/**: Automatically generated folder containing usable files from package builds and shell scripts to add workspace to ROS_PACKAGE_PATH

### Creating a ROS Workspace

**Step-by-step process**:

1. Create workspace directory: `mkdir -p <workspace_name>`
2. Create src subdirectory inside workspace
3. Navigate to src: `cd <workspace_name>/src`
4. Initialize workspace: `catkin_init_workspace`
5. Navigate to workspace root: `cd ..`
6. Build workspace: `catkin_make`
7. Source workspace environment: `source devel/setup.bash`

### Workspace Contents

Inside the src folder:
- `CMakeLists.txt`: Top-level build configuration
- Individual package folders, each containing:
  - `CMakeLists.txt`: Build instructions
  - `package.xml`: Package information
  - `src/`: Source code files
  - `include/`: Header files

### Creating ROS Packages

Packages can be created using `catkin_create_pkg` command and cloned from GitHub repositories containing pre-configured packages and dependencies.

---

## ROS Node Development

### ROS Client Libraries

**ROS C++ (roscpp)**:
  - Recommended for high-performance applications
  - Requires inclusion of header files and node initialization
  - More complex implementation

**ROS Python (rospy)**:
  - Ideal for quick prototyping
  - Simpler syntax and faster development
  - Lower performance compared to C++
  - Automatic node handling without explicit node handle creation

**ROS Lisp (rosdll)**: Primarily used for motion libraries, less popular than C++ and Python

### Node Implementation Steps

1. **Include Header Files/Modules**:
   - C++: `#include <ros/ros.h>` for ROS functionality and `#include <std_msgs/String.h>` for message types
   - Python: `import rospy` and import specific message types

2. **Initialize ROS Node**:
   - C++: `ros::init(argc, argv, "node_name");` followed by node handle creation `ros::NodeHandle nh;`
   - Python: `rospy.init_node('node_name')`

3. **Create Node Handling**:
   - C++: Requires explicit node handle for all operations (publishing, subscribing)
   - Python: Automatic handling through rospy module

4. **Logging Messages**:
   - Multiple severity levels available: `ROS_INFO`, `ROS_WARN`, `ROS_ERROR`, `ROS_DEBUG`, `ROS_FATAL`
   - Used for monitoring and debugging node execution

### Launch Files and Topics

Launch files enable launching multiple nodes together, and topics facilitate inter-node communication with published and subscribed data.

---

## Practical Implementation Tips

### LIDAR Integration and Mapping

- Identify LIDAR model and obtain driver packages from manufacturer or open-source repositories
- Connect LIDAR via Ethernet (preferred) or Wi-Fi using network settings
- Configure IP addresses correctly
- Launch LIDAR drivers before point cloud visualization
- Use RViz to add LIDAR point cloud topics and verify data
- Install mapping packages (e.g., GMapping) for SLAM operations

### Development Workflow

1. Create and source ROS workspace
2. Install required driver and navigation packages
3. Configure IP settings for hardware connections
4. Launch sensor drivers and nodes
5. Visualize in RViz to verify correct data flow
6. Test navigation stack with recorded data
7. Deploy on real robot platform

### Learning Resources

- **Ross.org**: Primary resource for packages, documentation, and tutorials
- **GitHub**: Source repositories for pre-trained models and driver implementations
- **Community Forums**: Support for troubleshooting and best practices

### `skill.md`

# Skill Analysis (`skill.md`) — 18. Masterclass 3: Introduction to ROS

- **Date:** 21 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-21`)
- **Session Type:** `Masterclass` (Exam-Tested (AVT Domain))
- **Instructor / Host:** Ms. G. Sakthipriya
- **AI Summary Coverage:** 14,421 characters

## 1. Core Topics & Concepts Covered
- Introduction to Robot Operating System (ROS)
- Overview
- Core Concepts and Advantages of ROS
- What is ROS?
- Primary Advantages
- ROS Ecosystem Components
- ROS History and Evolution
- Development Timeline
- Motivation for ROS
- ROS Computational Graph
- Key Components
- Communication Architecture
- ROS Applications: Autonomous Mobile Robots
- Workflow for Autonomous Navigation
- Map Types and Comparison
- LIDAR Sensor Specifications

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- ROS pub/sub architecture: **ROS Master** handles registration/lookup, then **Nodes** talk peer-to-peer over **Topics** (async one-to-many) or **Services** (sync request-response `.srv`).
- Workspace structure (`src/`, `build/`, `devel/`) + `catkin_init_workspace` -> `catkin_make` -> `source devel/setup.bash`; know `package.xml` vs `CMakeLists.txt`.

## 5. Chronological Study Flow
- **Before This:** [<- 17. Program Coordinator Connect](../17_2026-11-20_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [19. Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction ->](../19_2026-11-22_Academic_Academic-Session-23-Unsupervised-Learning-Clustering-an/links.md)


---

## Entry: `19_2026-11-22_Academic_Academic-Session-23-Unsupervised-Learning-Clustering-an`

### `summary.md`

# 19. Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction

- **Session ID:** `177049`
- **Date & Time:** 22 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-22`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1xM7p2va197BWGUrAgA69716Vvm1jq0nJ?usp=sharing

---

## Official LMS AI Summary

### ### Overview of Unsupervised Learning

This lecture provides an introduction to unsupervised learning, contrasting it with supervised learning, and explores two major techniques: K-means clustering and Principal Component Analysis (PCA).

---

## Supervised vs. Unsupervised Learning

**Supervised Learning:**
- Works with **labeled data** (features + target variable)
- Used for **classification** and **regression** problems
- Output/target is known in advance
- Primary goal: **prediction**

**Unsupervised Learning:**
- Works with **unlabeled data** (features only, no target)
- Output/target is unknown
- Primary goal: **pattern recognition**
- Types of problems: clustering, association, and dimensionality reduction

---

## Understanding Unsupervised Learning

Unsupervised learning is a machine learning problem where you work with unlabeled data and must discover patterns, similarities, and relationships without predefined labels. The algorithm identifies similarity and organizes observations into different groups based on inherent patterns in the data.

**Example:** Given customer data with monthly income and spending patterns (without labels indicating "high earner" or "low earner"), the algorithm can automatically identify and group customers with similar characteristics.

---

## Types of Unsupervised Learning Problems

**1. Clustering**
- Groups similar items or observations together
- Major use case: Customer segmentation
- Enables businesses to apply different strategies to different customer groups to attract customers and reduce churn

**2. Association**
- Discovers relationships and connections between different items
- Identifies patterns in how items relate to one another

**3. Dimensionality Reduction**
- Reduces the number of features in a dataset
- Removes redundant and irrelevant features
- In machine learning context, dimensions refer to the number of features

---

## K-Means Clustering

**Definition:** An unsupervised learning algorithm that divides data points into K clusters, where K is the number of clusters specified by the user.

**Key Concept - Centroid:** The center point of a cluster, typically calculated as the mean of all data points in that cluster.

### K-Means Algorithm Steps:

1. **Fix K:** Decide the number of clusters you want (e.g., K=3 means three clusters)

2. **Initialize Centroids:** Start with random centroid positions (one centroid per cluster)

3. **Assign Points to Nearest Centroid:** 
   - Calculate the distance of each data point from every centroid
   - Assign each point to its closest centroid
   - This is the most critical step in the algorithm

4. **Recalculate Centroids:** 
   - Compute the new mean of all data points assigned to each cluster
   - Centroids may move to new positions based on newly added points

5. **Repeat:** 
   - Continue steps 3 and 4 until centroids stabilize (no significant changes)
   - Algorithm converges when cluster assignments stop changing

### Implementation in Python:

```python
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)
kmeans.fit(X)
labels = kmeans.labels_
```

**Parameters:**
- `n_clusters`: Number of clusters (the value of K)
- `random_state`: Ensures reproducibility of results
- `n_init`: Number of different initial centroid initializations to try (default: 10); the algorithm tests multiple random initializations and selects the best result

**Output:** Labels indicating which cluster (0, 1, 2, etc.) each data point belongs to

---

## Real-World Application: Customer Segmentation

Using the clustering example with income and spending data:
- **Red Cluster:** High income, high spending (premium customers)
- **Green Cluster:** Mid income, mid spending (regular customers)
- **Yellow Cluster:** Low income, high spending (at-risk customers)
- **Blue Cluster:** Low income, low spending (budget customers)

This segmentation allows businesses to develop targeted marketing strategies and customer retention approaches for each group.

---

## Dimensionality Reduction and PCA

**Problems with High-Dimensional Data:**
- **Difficult to visualize:** Humans can effectively understand up to 3 dimensions; beyond that, visualization becomes challenging
- **High computational complexity:** More features require significantly more computational resources
- **Redundant information:** Multiple features may represent the same information (e.g., age and date of birth)
- **Irrelevant features:** Some features contribute nothing to the analysis (e.g., student ID number)
- **Curse of Dimensionality:** As dimensions increase, data becomes increasingly sparse, making patterns harder to identify

**Principal Component Analysis (PCA):** A dimensionality reduction technique that transforms the original features into a new set of features called principal components.

### PCA Concept:

PCA selects principal components that capture the highest variance in the data. The goal is to retain maximum information while reducing the number of features.

**Example:**
- Original data: 5 principal components
  - PCA1: captures 70% variance
  - PCA2: captures 25% variance
  - PCA3: captures 3% variance
  - PCA4: captures 2% variance

- **Dimensionality reduction to 2 features:**
  - Select PCA1 and PCA2
  - Total variance captured: 95%
  - Dimensionality reduction: 50% (from 4 to 2 features)
  - Information loss: Only 5%

**Result:** By reducing dimensions by half, only 5% of information is lost—a worthwhile trade-off in many applications.

---

## Key Takeaways

- Unsupervised learning discovers patterns in unlabeled data without predefined outcomes
- K-means clustering automatically groups similar data points into K clusters through iterative centroid calculation and point assignment
- Principal Component Analysis reduces data complexity while retaining maximum variance, enabling better visualization and reduced computational requirements
- Both techniques are valuable for exploratory data analysis and feature engineering in machine learning projects

### `skill.md`

# Skill Analysis (`skill.md`) — 19. Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction

- **Date:** 22 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-22`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 6,058 characters

## 1. Core Topics & Concepts Covered
- ### Overview of Unsupervised Learning
- Supervised vs. Unsupervised Learning
- Understanding Unsupervised Learning
- Types of Unsupervised Learning Problems
- K-Means Clustering
- K-Means Algorithm Steps:
- Implementation in Python:
- Real-World Application: Customer Segmentation
- Dimensionality Reduction and PCA
- PCA Concept:
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_177049_1xM7p2va197BWGUrAgA69716Vvm1jq0nJ.ipynb` (25 cells)
**Notebook Sections:** `Unsupervised Learning` · `Clustering` · `K-means Clustering` · `Dimensionality Reduction`
**Libraries / Imports:** `from sklearn.cluster import KMeans`, `from sklearn.datasets import make_blobs`

**Sample Code Block from Class Notebook:**
```python
# supervised: features + target (labeled data)
# unsupervised: features (no target) ( unlabeled data)
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- K-Means requires scaling features first, depends on initial centroids (`k-means++`), and assumes spherical clusters; Elbow method / Silhouette score picks `k`.
- PCA finds orthogonal Principal Components maximizing variance; always **standardize features before PCA** so high-scale columns don't dominate PC1.

## 4. Key Session Takeaways
- Unsupervised learning discovers patterns in unlabeled data without predefined outcomes
- K-means clustering automatically groups similar data points into K clusters through iterative centroid calculation and point assignment
- Principal Component Analysis reduces data complexity while retaining maximum variance, enabling better visualization and reduced computational requirements
- Both techniques are valuable for exploratory data analysis and feature engineering in machine learning projects

## 5. Chronological Study Flow
- **Before This:** [<- 18. Masterclass 3: Introduction to ROS](../18_2026-11-21_Masterclass_Masterclass-3-Introduction-to-ROS/links.md)
- **After This:** [20. Tutorial Session - 14 ->](../20_2026-11-24_Tutorial_Tutorial-Session-14/links.md)


---

## Entry: `20_2026-11-24_Tutorial_Tutorial-Session-14`

### `summary.md`

# 20. Tutorial Session - 14

- **Session ID:** `177048`
- **Date & Time:** 24 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-24`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1E4Fb6a2W7vByiObiDbYehFE0Qb1nzaf1?usp=sharing

---

## Official LMS AI Summary

### ### Introduction to Unsupervised Machine Learning and K-Means Clustering

This lecture provides an overview of unsupervised machine learning, clustering concepts, and the K-means algorithm, along with a practical hands-on implementation using a cricket player dataset.

## Unsupervised Machine Learning Overview

- **Definition**: Unsupervised machine learning involves working with unlabeled data to discover patterns and group similar data together based on their characteristics and behavior.
- **Key Concept**: Unlike supervised learning, there are no predefined labels; instead, the algorithm identifies inherent structures within the data.

## Clustering Fundamentals

- **Clustering Definition**: The process of grouping similar data points together based on their patterns and behaviors.
- **Purpose**: Each data point is evaluated to determine which group or cluster it belongs to based on similarity metrics.
- **Application Example**: The session uses a cricket dataset to group players based on their batting records and performance metrics.

## K-Means Algorithm: Step-by-Step Process

The K-means clustering algorithm follows a systematic five-step approach:

1. **Choose the Number of Clusters (K)**: Decide how many groups you want to partition the data into (e.g., 2, 3, or 4 clusters).

2. **Initialize Random Centroids**: Randomly select K initial centroids that serve as the center points for each cluster.

3. **Calculate Distance**: Compute the distance between each data point and every centroid to determine proximity. This helps identify which cluster each point is nearest to.

4. **Assign Data Points to Clusters**: Based on the calculated distances, assign each data point to its nearest cluster (the one with the minimum distance).

5. **Update Centroids**: Calculate the mean of all data points within each cluster and update the centroid positions accordingly.

- **Iterative Process**: Steps 3-5 are repeated until centroids stabilize and no significant changes occur between iterations.

## Data Preparation and Cleaning

Before applying K-means clustering, the following data quality checks were performed:

- **Null Values Check**: Verified that the dataset contained no missing values using `df.is_null().sum()`.
- **Duplicate Records Check**: Confirmed no duplicate rows existed using `df.duplicated().sum()`.
- **Data Type Inspection**: Used `df.info()` to examine data types and identify inconsistencies.

### Data Type Issue Resolution

- **Problem Identified**: The "Highest Score" (HS) column was stored as an object data type despite containing numerical values, due to asterisk symbols (*) indicating "not out" batsmen.
- **Solution**: Removed the asterisk symbols using string replacement and converted the column to integer format using `df['HS'].str.replace('*', '').astype(int)`.

## Feature Scaling (Standard Scaler)

**Importance**: Feature scaling is essential in clustering algorithms because different columns may have vastly different ranges of values, which can mislead the model.

**Problem Example**: 
- Runs scored: Range in thousands (e.g., 10,000-18,000)
- Experience: Range in single digits (e.g., 1-30 years)
- Duck-outs: Often single or double digits

**Solution - Standard Scaler**:
- Transforms all features to have a mean of 0 and standard deviation of 1.
- **Formula**: (X - μ) / σ, where:
  - X = individual data point
  - μ = mean of the column
  - σ = standard deviation of the column

**Implementation**:
```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
df_scaled = sc.fit_transform(df.copy())
df_scaled = pd.DataFrame(df_scaled, columns=df.columns)
```

**Result**: After scaling, all values are normalized to a similar range, preventing larger-ranged columns from dominating the distance calculations.

**Why Scaling Matters for K-Means**: K-means uses Euclidean distance to measure proximity between points and centroids. This distance metric is sensitive to feature ranges; therefore, scaling ensures equal contribution from all features.

## Dataset Preparation Steps

1. **Load Data**: Import the cricket player dataset using `pd.read_csv()`.
2. **Create Working Copy**: Create a copy of the original dataframe to preserve the original data.
3. **Remove Non-Numeric Columns**: Drop the "Player Name" column as it doesn't contribute to clustering decisions.
4. **Apply Feature Scaling**: Use StandardScaler to normalize all numerical features.
5. **Verify Readiness**: Ensure all data is numerical and in the same range before model application.

## Important Considerations

- **Elbow Method**: While not covered in this session due to incomplete theoretical coverage, the elbow method is used to determine the optimal number of clusters (K) by plotting inertia against different K values.
- **Euclidean Distance**: The fundamental distance metric used in K-means to calculate proximity between data points and centroids (covered in upcoming theory classes).

## Practical Application

The hands-on session demonstrated how to prepare a real-world cricket dataset for K-means clustering by:
- Cleaning data and handling inconsistencies
- Converting all features to numerical format
- Applying standard scaling to normalize feature ranges
- Creating a dataset ready for clustering algorithm implementation

The complete K-means implementation, including determining the optimal number of clusters and visualizing results, would continue in the next session once the remaining theoretical concepts are covered.

### `skill.md`

# Skill Analysis (`skill.md`) — 20. Tutorial Session - 14

- **Date:** 24 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-24`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 5,515 characters

## 1. Core Topics & Concepts Covered
- ### Introduction to Unsupervised Machine Learning and K-Means Clustering
- Unsupervised Machine Learning Overview
- Clustering Fundamentals
- K-Means Algorithm: Step-by-Step Process
- Data Preparation and Cleaning
- Data Type Issue Resolution
- Feature Scaling (Standard Scaler)
- Dataset Preparation Steps
- Important Considerations
- Practical Application

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_177048_1E4Fb6a2W7vByiObiDbYehFE0Qb1nzaf1.ipynb` (36 cells)
**Libraries / Imports:** `from sklearn.cluster import KMeans`, `from sklearn.preprocessing import StandardScaler`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`, `import plotly.express as px`, `import seaborn as sns`

**Sample Code Block from Class Notebook:**
```python
# 1, choose the number of clusters
# 2, initialize centroids
# 3, caluculate distances
# 4, assign data points to clusters
# 5, update centroids
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 5. Chronological Study Flow
- **Before This:** [<- 19. Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction](../19_2026-11-22_Academic_Academic-Session-23-Unsupervised-Learning-Clustering-an/links.md)
- **After This:** [21. Program Coordinator Connect ->](../21_2026-11-27_Connect_Program-Coordinator-Connect/links.md)


---

## Entry: `21_2026-11-27_Connect_Program-Coordinator-Connect`

### `summary.md`

# 21. Program Coordinator Connect

- **Session ID:** `177548`
- **Date & Time:** 27 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-27`)
- **Type:** Connect — Policy & Updates (Non-Exam)
- **Instructor / Host:** Himanshu Sagar
- **Tags:** Live, Engagement, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.read.ai/pp

---

## Official LMS AI Summary

### Program Coordinator Session - Student Kit and Course Updates

This evening's program coordinator session focused on addressing student concerns and providing important updates regarding course materials and upcoming learning activities.

## Student Kit Distribution Update

- **Current Status**: The student kit dispatch process has resumed after previous delays. Many students have already received their kits, and distribution is now actively ongoing.
- **For Students Who Have Received the Kit**: No further action is required.
- **For Students Awaiting the Kit**: 
  - If you have already filled the student kit form, expect an update within the next 7-10 working days
  - Kit dispatch will continue during this period
- **For Students Who Haven't Filled the Form Yet**:
  - The student kit form is available through multiple channels: email, LMS announcements, and WhatsApp
  - Complete the form immediately to be added to the dispatch queue
  - Once submitted, you can expect to receive your kit within 7-10 working days

## Logistics and Support

- All vendor and logistics issues have been resolved, enabling smooth kit distribution to resume
- The program coordinator is available until 7 p.m. for any questions or concerns
- Contact information has been provided in the chat for quick resolution of queries via WhatsApp

## Upcoming Masterclass Session

- **Important Reminder**: A revisiting session of Masterclass 3 titled "Introduction to ROS" (Robot Operating System) is scheduled for today at 8 p.m.
- **Instructor**: Amit Tiwari
- **Action Required**: All students are encouraged to attend this important review session

### `skill.md`

# Skill Analysis (`skill.md`) — 21. Program Coordinator Connect

- **Date:** 27 Nov 2026, 6:30 pm – 7:00 pm (`2026-11-27`)
- **Session Type:** `Connect` (Policy & Updates (Non-Exam))
- **Instructor / Host:** Himanshu Sagar
- **AI Summary Coverage:** 1,639 characters

## 1. Core Topics & Concepts Covered
- Program Coordinator Session - Student Kit and Course Updates
- Student Kit Distribution Update
- Logistics and Support
- Upcoming Masterclass Session

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Program Coordinator Connect covers batch schedules, exam rules, Construct Day workshops, and progression criteria (non-exam policy guidance).

## 5. Chronological Study Flow
- **Before This:** [<- 20. Tutorial Session - 14](../20_2026-11-24_Tutorial_Tutorial-Session-14/links.md)
- **After This:** [22. Revisiting Masterclass: Introduction to ROS ->](../22_2026-11-27_Revisiting-Masterclass_Revisiting-Masterclass-Introduction-to-ROS/links.md)


---

## Entry: `22_2026-11-27_Revisiting-Masterclass_Revisiting-Masterclass-Introduction-to-ROS`

### `summary.md`

# 22. Revisiting Masterclass: Introduction to ROS

- **Session ID:** `177781`
- **Date & Time:** 27 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-27`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Introduction to ROS 2 and Robot Operating System Framework

## Overview

ROS 2 (Robot Operating System 2) is a middleware framework built on top of Linux that enables communication between different layers of robotic systems. It provides tools, libraries, and conventions for building modular robot applications by connecting sensors, processors, and actuators through a standardized communication protocol.

## What is ROS 2?

- **Not an Operating System**: Despite its name, ROS 2 is a middleware framework, not a true operating system
- **Built on Linux**: Most robotic coding happens in Linux due to its superior hardware connectivity and abundant open-source resources
- **Communication Foundation**: Built on Data Distribution Service (DDS) for real-time, reliable communication between processes
- **Modularity**: Enables separation of concerns where each component operates independently

## Why ROS 2 Over ROS 1

| Feature | ROS 1 | ROS 2 |
|---------|-------|-------|
| Communication | Custom | Industry Standard (DDS) |
| Real-time Capabilities | Not supported | Fully supported |
| Multi-Robot Control | Not available | Supported |
| Security | Not built-in | Built-in DDS Security |
| Operating Systems | Linux only | Linux, macOS, Windows |
| Node Lifecycle | No managed states | Managed node lifecycle |
| Status | Ended (May 2025) | Active Development |

## Installation and Setup

### Installation Steps on Linux

1. **Add Repository**: Use `sudo` commands to add ROS software properties and repositories
2. **Fetch ROS Distro**: Use `curl` command to call GitHub repository containing ROS distribution
3. **Update System**: Run system update after adding repository
4. **Install ROS 2 Jazzy**: Execute `sudo apt install ros-jazzy-desktop`
5. **Source Setup Script**: Run `source /opt/ros/jazzy/setup.bash` each time, or add to shell permanently

### Recommended System
- **Ubuntu 24.04 LTS** for ROS 2 Jazzy (latest recommended distribution)
- Can be installed alongside existing operating system without deleting it

## Core Concepts of ROS 2

### 1. Nodes

- **Building Blocks**: Fundamental units of ROS 2 applications; every independent process is built as a node
- **Single Purpose Design**: Each node performs one specific task (e.g., camera node captures images, LIDAR node reads distance data)
- **Language Agnostic**: Can be written in Python or C++
- **Independent Operation**: If one node fails, others continue functioning, ensuring system resilience
- **Communication**: Nodes communicate with each other through topics by publishing and subscribing

### 2. Topics

- **Data Channels**: Nodes publish data through topics and subscribe to receive continuous data streams
- **Examples**:
  - Depth camera publishes: `image_raw`, `depth_points`, `camera_info`
  - LIDAR publishes: `scan`, `point_cloud`
  - IMU publishes: `imu_data`
  - Motors publish: `odom` (odometry)
- **Multiple Publishers/Subscribers**: One topic can have many publishers and subscribers simultaneously
- **Message Types**: Each topic carries specific message types with defined data structures
- **Publisher Anonymity**: Publishers don't know who subscribes to their data; subscribers don't know the origin

### 3. Services

- **Request-Response Pattern**: One-shot calls for short operations requiring immediate response
- **Client-Server Model**: Client sends request to service, server processes and replies
- **Use Cases**:
  - Toggle sensor on/off
  - Request map snapshot
  - Trigger calibration
  - Get or set parameters
- **Efficiency**: Better than creating separate nodes for simple, one-time operations

### 4. Actions

- **Long-Running Tasks**: For operations requiring sustained feedback and potentially cancellation
- **Goal-Based**: Client sends goal to action server, which provides feedback during execution
- **Components**:
  - **Goal**: Destination or objective
  - **Feedback**: Progress updates (e.g., "2.1 meters remaining to destination")
  - **Result**: Final outcome of the operation
- **Cancellation**: Can be cancelled if progress stalls or timeout occurs
- **Example**: Navigation action from point A to point B with real-time feedback

## Practical Implementation: Autonomous Mobile Robot Architecture

### Input Layer (Sensors)

**Depth Camera (Intel RealSense)**
- Publishes: `camera/color/image_raw`, `camera/depth/image_raw`, `camera/depth/points`
- Connected to: Jetson Nano or similar processor
- Purpose: RGB images and 3D point cloud data

**LIDAR (RP LIDAR)**
- Publishes: `scan`, `point_cloud`
- Purpose: 360-degree environmental mapping with distance calculations
- Frequency: Typically 20 Hz

**IMU (MPU 6050 or BNO 055)**
- Publishes: `imu/data`
- Provides: Roll, pitch, yaw angles; accelerometer readings; gyroscope readings
- Connection: ESP 32 or Arduino microcontroller

**Ultrasonic Sensor (Proximity Sensor)**
- Publishes: `ultrasonic/range`
- Purpose: Short-range obstacle detection

### Processing Layer

**SLAM Toolbox (Simultaneous Localization and Mapping)**
- Subscribes to: `scan` (from LIDAR), `odom` (from motors)
- Publishes: `map`, `transform`
- Purpose: Creates environmental map and estimates robot position within it
- Requires sensor fusion for accuracy

**Extended Kalman Filter (EKF) Localization**
- Subscribes to: `imu/data`, `odom`, IMU sensor data
- Purpose: Fuses multiple sensor inputs for accurate pose estimation
- Improves robot positioning accuracy

**Navigation Stack (Nav2)**
- Subscribes to: `map` (from SLAM), `scan` (from LIDAR), `odom` (from motors)
- Publishes: `cmd_vel` (velocity commands)
- Purpose: Path planning and autonomous navigation

**Object Detection Node**
- Subscribes to: `camera/color/image_raw`, `camera/depth/points`
- Purpose: Identifies obstacles and objects using computer vision

**Safety Shield Node**
- Subscribes to: `ultrasonic/range`
- Publishes: `cmd_vel` (emergency stop commands)
- Purpose: Prevents collisions by overriding navigation commands

### Output Layer (Actuators)

**Differential Drive Motors**
- Receives: `cmd_vel` (velocity commands from navigation)
- Publishes: `odom` (encoder feedback showing distance traveled)
- Purpose: Propels robot forward/backward and rotation

## Modular System Architecture

```
Sensors (Input)
    ↓
Topic Publishing (data streams)
    ↓
Processing Nodes (SLAM, Navigation, Detection)
    ↓
Topic Subscribing (data consumption)
    ↓
Actuators (Output)
    ↓
Feedback Loop (odometry back to sensors)
```

## Essential ROS 2 Command Line Tools

### Node Management

**List Active Nodes**
```bash
ros2 node list
```
- Displays all currently running nodes
- First diagnostic step when troubleshooting robot behavior

**Get Node Information**
```bash
ros2 node info /node_name
```
- Shows node details: processor, category, publishers, subscribers
- Reveals which topics node publishes and subscribes to

### Topic Management

**List All Topics**
```bash
ros2 topic list
```
- Shows all currently published topics in the system
- Essential for understanding data flow

**Get Topic Information**
```bash
ros2 topic info /topic_name
```
- Number of publishers and subscribers
- Message type information

**Echo Topic Data**
```bash
ros2 topic echo /topic_name
```
- Displays real-time data being published on a topic
- Useful for debugging sensor outputs
- Press Ctrl+C to stop

**Check Publication Frequency**
```bash
ros2 topic hz /topic_name
```
- Measures how frequently a topic publishes
- Helps identify performance bottlenecks

**Check Bandwidth**
```bash
ros2 topic bw /topic_name
```
- Displays data transmission rate
- Useful for optimization

### Service Management

**List Available Services**
```bash
ros2 service list
```
- Shows all callable services in the system

## Writing Custom Nodes

### Basic Publisher Node (Python)

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(0.5, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello ROS 2: {self.count}'
        self.publisher_.publish(msg)
        self.count += 1
```

### Basic Subscriber Node (Python)

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String, 'chatter', self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: {msg.data}')
```

## Launch Files

**Purpose**: Simultaneously start multiple nodes and configure their parameters

**Example Structure**:
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='realsense2_camera',
            executable='realsense2_camera_node',
            name='depth_camera'
        ),
        Node(
            package='rplidar_ros',
            executable='rplidar_node',
            name='lidar'
        )
    ])
```

**Execution**:
```bash
ros2 launch my_robot robot_launch.py
```

## Sensor Integration

### Depth Camera (RealSense)
- **Installation**: `sudo apt install ros-jazzy-realsense2-camera`
- **Launch**: `ros2 launch realsense2_camera rs_launch.py`
- **Topics Published**: Raw images, depth points, camera info

### LIDAR (RP LIDAR)
- **Installation**: `sudo apt install ros-jazzy-rplidar-ros`
- **Launch**: `ros2 launch rplidar_ros rplidar_a1_launch.py`
- **Topics Published**: Scan data, point clouds

### IMU Sensor
- **Hardware**: Connected to ESP 32 or Arduino
- **Process**: Read sensor via microcontroller firmware, publish via serial bridge
- **Library**: ADAFruit Libraries for sensor-specific readings

## Visualization and Simulation Tools

### RViz 2 (Robot Visualization)
- **Purpose**: Graphical visualization of robot state, sensor data, and navigation
- **Launch**: `rviz2`
- **Features**:
  - View robot in 3D space
  - Visualize LIDAR scans
  - Display maps
  - Publish goal poses
  - Monitor real-time robot movement

### Gazebo (Physics Simulation)
- **Purpose**: Realistic physics-based robot simulation
- **Use Cases**: Test robots in custom environments before hardware deployment
- **Features**:
  - Full robot model with physics
  - Environment design
  - Sensor simulation
  - Realistic behavior testing

## Debugging Workflow

1. **Check Active Nodes**: `ros2 node list`
2. **Verify Topic Publishing**: `ros2 topic list`
3. **Inspect Topic Data**: `ros2 topic echo /topic_name`
4. **Check Node Relationships**: `ros2 node info /node_name`
5. **Monitor Publication Rate**: `ros2 topic hz /topic_name`
6. **Visualize System**: Use RViz 2 for graphical debugging

## Key Principles for Robust Robot Design

- **Modularity**: Separate concerns into individual nodes
- **Fault Tolerance**: System continues if one node fails
- **Standard Communication**: Use DDS for industry-grade reliability
- **Sensor Fusion**: Combine multiple sensors for accurate perception
- **Feedback Loops**: Use odometry and sensor data to maintain state
- **Reusable Packages**: Leverage community packages instead of reinventing components

## Real-World Applications

ROS 2 enables development of:
- Autonomous Mobile Robots (AMRs)
- Robotic Arms and Manipulators
- Delivery Robots
- Warehouse Automation
- Perception Systems
- Multi-Robot Systems

## Next Steps

- Install Ubuntu 24.04 LTS on your system
- Install ROS 2 Jazzy using provided commands
- Practice with TurtleBot simulation
- Explore SLAM and Nav2 libraries for autonomous navigation
- Study MoveIt for robotic arm manipulation
- Experiment with custom node development

### `skill.md`

# Skill Analysis (`skill.md`) — 22. Revisiting Masterclass: Introduction to ROS

- **Date:** 27 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-27`)
- **Session Type:** `Revisiting-Masterclass` (Exam-Tested (AVT Domain Revision))
- **Instructor / Host:** Amit Tiwari
- **AI Summary Coverage:** 11,926 characters

## 1. Core Topics & Concepts Covered
- Introduction to ROS 2 and Robot Operating System Framework
- Overview
- What is ROS 2?
- Why ROS 2 Over ROS 1
- Installation and Setup
- Installation Steps on Linux
- Recommended System
- Core Concepts of ROS 2
- 1. Nodes
- 2. Topics
- 3. Services
- 4. Actions
- Practical Implementation: Autonomous Mobile Robot Architecture
- Input Layer (Sensors)
- Processing Layer
- Output Layer (Actuators)

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- ROS pub/sub architecture: **ROS Master** handles registration/lookup, then **Nodes** talk peer-to-peer over **Topics** (async one-to-many) or **Services** (sync request-response `.srv`).
- Workspace structure (`src/`, `build/`, `devel/`) + `catkin_init_workspace` -> `catkin_make` -> `source devel/setup.bash`; know `package.xml` vs `CMakeLists.txt`.

## 5. Chronological Study Flow
- **Before This:** [<- 21. Program Coordinator Connect](../21_2026-11-27_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [23. Masterclass 4: Autonomous Navigation Technologies ->](../23_2026-11-28_Masterclass_Masterclass-4-Autonomous-Navigation-Technologies/links.md)


---

## Entry: `23_2026-11-28_Masterclass_Masterclass-4-Autonomous-Navigation-Technologies`

### `summary.md`

# 23. Masterclass 4: Autonomous Navigation Technologies

- **Session ID:** `177540`
- **Date & Time:** 28 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-28`)
- **Type:** Masterclass — Exam-Tested (AVT Domain)
- **Instructor / Host:** Dr. Raja Sekhar Sankuri
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://docs.google.com/forms/d/e/1FAIpQLSeCGttlJiHRFKGXJgnm-WzgBiCNc6CdD4e9U5IpuJa5ok-1bg/viewform

---

## Official LMS AI Summary

### Autonomous Navigation Technology, Localization, SLAM, and Path Planning

## Overview
This lecture covers the fundamental concepts of autonomous navigation systems for vehicles, including how autonomous vehicles understand their surroundings, estimate their position, build maps, and plan safe paths. The session explores the complete navigation stack comprising perception, localization, mapping, path planning, and control systems.

## Core Navigation Stack

The autonomous navigation system operates through five interconnected layers:

- **Perception**: Answers "What is around me?" by detecting objects, free space, and lane information using sensors like cameras, LIDARs, and radars
- **Localization and Mapping**: Answers "Where am I?" by estimating vehicle position and building environmental maps
- **Path Planning**: Answers "Where should I go?" by generating trajectories from start to destination
- **Control**: Converts planned trajectories into steering, throttle, and braking commands
- **Vehicle Actuation**: Produces physical movement and provides feedback for continuous refinement

## Autonomous Vehicle Sensor Suite

Autonomous vehicles rely on multiple complementary sensors, each serving specific functions:

- **Camera**: Provides visual details and helps identify objects, lanes, and traffic signals
- **LiDAR**: Measures distances and generates 3D point clouds for obstacle detection
- **Radar**: Detects objects and measures relative motion, effective in poor weather
- **IMU (Inertial Measurement Unit)**: Measures acceleration and angular motion
- **GNSS (Global Navigation Satellite System)**: Provides global positioning
- **Wheel Odometry**: Estimates motion from wheel rotations
- **Ultrasonic Sensors**: Enable short-range detection for nearby obstacles

Proper sensor placement is critical to avoid blind spots and ensure complete environmental coverage.

## Perception and Object Detection

Perception algorithms process raw sensor data into actionable information:

- **Semantic Segmentation**: Algorithms like DeepLab classify pixels into categories (road, vegetation, obstacles)
- **3D Object Detection**: Methods such as Point Pillars, VoxelNet, and CenterPoint identify vehicles, pedestrians, and objects in 3D space
- **Sensor Fusion**: Combines data from multiple sensors (cameras, LiDAR, radar) to create a comprehensive environmental representation
- **Bird's Eye View**: Provides a top-down perspective of the environment for better planning

## Localization

Localization continuously estimates the vehicle's position and orientation, answering "Where am I?"

**Key Localization Methods:**

- **GNSS/RTK**: Provides absolute global position but can degrade in tunnels and urban canyons
- **IMU and Odometry**: Provide high-rate data but accumulate errors over time (dead reckoning)
- **Map Matching**: Uses LiDAR or camera data to match current observations against reference maps
- **Probability-Based Fusion**: Combines multiple sensor sources while representing uncertainty

Localization is not simply reading GPS coordinates; it continuously estimates the most likely vehicle state from imperfect measurements.

## Mapping and SLAM

Mapping creates environmental representations for navigation:

**Mapping Approaches:**

- **Occupancy Grid Maps**: Divide space into cells marked as free, occupied, or unknown with associated probability
- **Point Cloud/Feature Maps**: Store 3D points and visual landmarks, using ICP or NDT for registration
- **HD Vector Maps**: Represent lane geometry, boundaries, signals, and signs for high-level route planning

**SLAM (Simultaneous Localization and Mapping)**: Builds maps while estimating vehicle position within them, solving the circular dependency where maps help estimate position and position helps place new observations.

**Visual SLAM Types**: ORB-SLAM, MONO-SLAM, Leo-SLAM

**LiDAR SLAM Types**: Multiple variants optimized for point cloud processing

Loop closure detection identifies previously visited locations and reduces accumulated drift.

## Probabilistic Localization Filters

Three primary filtering approaches estimate vehicle position:

**Kalman Filter:**
- Maintains a Gaussian probability distribution over possible vehicle states
- Uses two-stage process: prediction (motion model) and measurement update
- Assumes linear systems and Gaussian noise
- Computationally efficient with low cost

**Extended Kalman Filter (EKF):**
- Extends Kalman filtering to nonlinear systems using Jacobian linearization
- Linearizes nonlinear functions around current state estimate
- Moderate computational cost but can struggle with strong nonlinearities

**Unscented Kalman Filter (UKF):**
- Handles nonlinear transformations using sigma points instead of linearization
- More accurate for highly nonlinear systems
- Higher computational cost than EKF due to multiple sigma point calculations

**Particle Filter:**
- Represents belief using weighted samples (particles) around initial estimates
- Particles move according to motion model, then weighted by measurement likelihood
- Can represent multiple hypotheses and arbitrary belief distributions
- Highest computational cost; scales with particle count

## Path Planning

Path planning operates at two levels:

**Global Path Planning**: Finds routes across road networks from start to destination

Global Planning Algorithms:
- **Dijkstra**: Expands lowest-cost nodes first; slower on large maps
- **A***: Adds heuristic estimates to reduce exploration; efficient for most cases
- **D* Lite**: Repairs previously planned paths when maps change; efficient replanning
- **Hybrid A***: Considers vehicle kinematics (x, y, theta); better for real vehicle constraints
- **RRT (Rapidly-exploring Random Tree)**: Effective in high-dimensional spaces; slower convergence

**Local Path Planning**: Generates feasible short-term motions around immediate vicinity

Local Planning Approaches:
- **Sampling-Based Methods**: Generate candidate trajectories using Frenet or lattice planners
- **Dynamic Window Approach (DWA)**: Searches feasible velocity pairs considering vehicle dynamics
- **Potential Field Methods**: Attract vehicle toward goal while repelling from obstacles; risk of local minima
- **Model Predictive Control (MPC)**: Optimizes trajectory over finite horizon while considering vehicle dynamics and constraints

## Model Predictive Control (MPC) for Local Planning

MPC repeatedly plans over a finite future horizon in a closed-loop manner:

1. **Measure**: Current vehicle speed, steering angle, and yaw rate
2. **Predict**: Future vehicle motions using vehicle dynamics model
3. **Optimize**: Cost function minimizing steering, acceleration, and obstacle proximity
4. **Execute**: Apply only first control action, then advance horizon
5. **Repeat**: Measure new state and replan

MPC handles constraints and predicts future motions but requires accurate models and real-time computation capability.

## Obstacle Avoidance in Trajectory Generation

Obstacle avoidance integrates seamlessly into trajectory generation:

1. **Detect and Track**: Identify obstacles and track their positions
2. **Predict Motion**: Estimate short-term obstacle trajectories
3. **Build Cost Map**: Create cost map with inflated obstacles and keep-out zones
4. **Generate and Score**: Produce candidate trajectories, reject collisions, rank by safety and comfort
5. **Select and Track**: Execute best trajectory and replan each cycle

The system evaluates both current obstacle positions and predicted future motions when planning safe trajectories.

## Vehicle Control

Control translates planned trajectories into vehicle commands:

**Lateral Control (Steering):**
- **Pure Pursuit**: Steers toward a look-ahead point; corrects heading and cross-track errors
- **Stanley Controller**: Uses heading error and cross-track error
- **LQR (Linear Quadratic Regulator)**: Optimizes steering using model and constraints
- **MPC**: Jointly considers speed and steering with model constraints

**Longitudinal Control (Speed):**
- **PID Control**: Tracks desired speed
- **Feed-forward + PID**: Smoother, more comfortable control
- **MPC**: Jointly optimizes speed and steering

Control systems continuously measure actual vehicle motion and adjust commands if deviations occur from reference path or speed.

## Planning and Control Interaction

Planning and control work in continuous feedback loop:

- **Planning** determines desired trajectory (where vehicle should be over time)
- **Control** generates commands making vehicle follow trajectory
- **Measurement** captures actual vehicle motion
- **Feedback** adjusts control if deviations occur

The planned path is only useful if control systems can track it safely and accurately.

## Autonomous Navigation Loop

The complete autonomous navigation operates as continuous cycle:

1. Perceive surroundings using sensors
2. Localize position in map
3. Plan path to destination
4. Execute control commands
5. Measure actual movement
6. Return to step 1

This loop continues until destination is reached, with error correction happening at every stage.

## Applications Beyond Vehicles

Autonomous navigation technologies extend to:

- **Delivery Robots**: Navigate campuses and urban areas using onboard perception and mapping
- **Autonomous Drones**: Enable package delivery without human joystick control
- **Planetary Rovers**: Adapt techniques for Mars exploration with challenges including no GPS, unknown terrain, loose sand, rocks, and steep slopes

## Mars Rover Navigation Challenges

Autonomous rover projects face unique constraints:

- **No GNSS**: Cannot rely on Earth-based GPS; must use alternative localization
- **Unknown Terrain**: Rocks, loose sand, and steep slopes require robust algorithms
- **Communication Delays**: Earth-based operators cannot control in real-time; rovers must operate autonomously
- **Algorithm Selection**: Must validate approaches in simulation before testing on physical rover
- **Landing Site Selection**: Critical for rover safety and mission success

## Key Takeaways

- Autonomous navigation is fundamentally a closed-loop control problem requiring continuous perception, estimation, planning, and control
- Localization methods range from GPS-based to probabilistic filtering, with particle filters handling complex multi-modal distributions
- SLAM enables mapping in unknown environments by simultaneously estimating vehicle position and building maps
- Path planning operates at multiple levels: global routing and local trajectory generation with obstacle consideration
- Control systems must accurately track planned trajectories using lateral and longitudinal controllers
- MPC-based approaches effectively handle constraints and predict future motions for safe autonomous operation
- Successful autonomous navigation requires integrated coordination of perception, localization, mapping, planning, and control layers operating at different update rates

### `skill.md`

# Skill Analysis (`skill.md`) — 23. Masterclass 4: Autonomous Navigation Technologies

- **Date:** 28 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-28`)
- **Session Type:** `Masterclass` (Exam-Tested (AVT Domain))
- **Instructor / Host:** Dr. Raja Sekhar Sankuri
- **AI Summary Coverage:** 10,995 characters

## 1. Core Topics & Concepts Covered
- Autonomous Navigation Technology, Localization, SLAM, and Path Planning
- Overview
- Core Navigation Stack
- Autonomous Vehicle Sensor Suite
- Perception and Object Detection
- Localization
- Mapping and SLAM
- Probabilistic Localization Filters
- Path Planning
- Model Predictive Control (MPC) for Local Planning
- Obstacle Avoidance in Trajectory Generation
- Vehicle Control
- Planning and Control Interaction
- Autonomous Navigation Loop
- Applications Beyond Vehicles
- Mars Rover Navigation Challenges

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Path planning stack: Global Planner (A*, Dijkstra) computes full map route vs Local Planner (DWA, TEB) reacts to dynamic obstacles.
- Distinguish **2D Occupancy Grid** (0=free, 100=occupied, -1=unknown) vs **3D SLAM**, and SLAM vs Localization (AMCL).

## 4. Key Session Takeaways
- Autonomous navigation is fundamentally a closed-loop control problem requiring continuous perception, estimation, planning, and control
- Localization methods range from GPS-based to probabilistic filtering, with particle filters handling complex multi-modal distributions
- SLAM enables mapping in unknown environments by simultaneously estimating vehicle position and building maps
- Path planning operates at multiple levels: global routing and local trajectory generation with obstacle consideration
- Control systems must accurately track planned trajectories using lateral and longitudinal controllers
- MPC-based approaches effectively handle constraints and predict future motions for safe autonomous operation
- Successful autonomous navigation requires integrated coordination of perception, localization, mapping, planning, and control layers operating at different update rates

## 5. Chronological Study Flow
- **Before This:** [<- 22. Revisiting Masterclass: Introduction to ROS](../22_2026-11-27_Revisiting-Masterclass_Revisiting-Masterclass-Introduction-to-ROS/links.md)
- **After This:** [24. Academic Session 24 - Building a Complete ML Pipeline ->](../24_2026-11-29_Academic_Academic-Session-24-Building-a-Complete-ML-Pipeline/links.md)


---

## Entry: `24_2026-11-29_Academic_Academic-Session-24-Building-a-Complete-ML-Pipeline`

### `summary.md`

# 24. Academic Session 24 - Building a Complete ML Pipeline

- **Session ID:** `177543`
- **Date & Time:** 29 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-29`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1eJBKAZTFiUqyaYE8pe9RLaYxuyElmeQJ?usp=sharing
2. https://docs.google.com/forms/d/e/1FAIpQLSeCGttlJiHRFKGXJgnm-WzgBiCNc6CdD4e9U5IpuJa5ok-1bg/viewform

---

## Official LMS AI Summary

### Machine Learning Workflow and Data Preprocessing

## Overview
This lecture covers the fundamental concepts of machine learning pipelines, from problem identification through model deployment, with a focus on essential data preprocessing techniques and the scikit-learn pipeline framework.

## Problem Classification and Context

**Loan Repayment Prediction Example:**
- Real-world business problem: Banks need to predict whether loan applicants will repay or default
- Problem Type: **Binary Classification** (supervised learning)
  - Two possible outcomes: loan repaid or loan defaulted
  - Requires labeled historical data for training

## Why Data Preprocessing is Critical

**Common Data Issues:**
- Missing values in datasets
- Inconsistent data types (integers mixed with strings)
- Duplicate records and rows
- Numerical features on different scales
  - *Example:* Employee salary (20,000-100,000) vs. years of experience (0-20)
- Outliers and inconsistent formatting

**Conclusion:** Raw data cannot be directly fed to ML models; substantial preprocessing is required before training

## Machine Learning Pipeline Workflow

**Major Sequential Steps:**

1. **Data Collection**
   - SQL databases
   - APIs and websites
   - CSV/Excel files
   - IoT devices and business applications

2. **Data Understanding & Cleaning**
   - Examine column names and data types
   - Count rows and columns
   - Identify numerical vs. categorical features
   - Determine target variable for prediction
   - Check data completeness and consistency

3. **Data Preprocessing**
   - Handle missing values
   - Remove duplicates
   - Encode categorical variables
   - Rescale numerical features

4. **Model Training**
   - Select appropriate algorithms based on problem type
   - Classification models: Logistic Regression, Decision Trees, Random Forest, K-Nearest Neighbors
   - Regression models: Linear Regression
   - Train the selected model on training data

5. **Model Evaluation**
   - Calculate evaluation metrics:
     - **Classification:** Accuracy, Precision, Recall, F1 Score
     - **Regression:** MAE (Mean Absolute Error), MSE (Mean Squared Error), RMSE (Root Mean Squared Error)

6. **Making Predictions**
   - Apply trained model to new, unseen data
   - Deploy model for real-world usage

**Iterative Process:** Steps repeat continuously to improve model performance

## Handling Missing Data

**Two Primary Approaches:**

1. **Dropping Missing Values**
   - Use when missing data is minimal
   - Risk: Significant data loss if many entries are missing
   - Example: Dropping 2 rows from 5-row dataset = 40% data loss (not recommended)

2. **Imputation (Filling Missing Values)**
   - Replace missing values with statistical measures
   - Common method: **Mean imputation**
   - Code example: `df.fillna(df.mean())`
   - Verification: `df.isnull().sum()` to confirm zero missing values

## Categorical Data Encoding

**One-Hot Encoding:**
- Converts categorical variables into numerical format
- Creates binary columns for each unique category
- Process:
  - Each unique value becomes a new column
  - Value present = 1, value absent = 0
  - Example: Branch column (CAC, IT, ECE) becomes 3 binary columns

- **Implementation:** `pd.get_dummies(df, columns=['branch'], dtype=int)`

**Result:** Transforms categorical column to set of numerical columns (categorical-to-numerical conversion)

## Feature Rescaling

**Problem Addressed:** Features on different numerical scales affect model training

**Standard Scalar Solution:**
- Rescales data so mean = 0 and standard deviation = 1
- Normalizes all features to comparable magnitude

**Implementation:**
```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
rescaled_data = scaler.fit_transform(original_data)
```

**Validation:** 
- `rescaled_data.mean()` ≈ 0
- `rescaled_data.std()` ≈ 1

## Problems with Sequential Preprocessing

**Current Approach Issues:**
- Repetitive manual steps performed one at a time
- Multiple preprocessing objects must be maintained
- Same preprocessing must be reapplied to test data
- Complex workflow difficult to reproduce and scale
- Error-prone when preprocessing steps must repeat

## Scikit-Learn Pipeline Framework

**Purpose:** Combines multiple preprocessing steps and final estimator into single, reusable object

**Key Advantage:** Eliminates repetitive preprocessing and ensures consistency across training and testing data

**Pipeline Structure:**
- Input data → Imputer (fill missing values) → Scaler → Model → Output

**Implementation:**
```
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('model', LogisticRegression())
])
```

**Usage:**
```
pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

**Benefits:**
- Single function call performs all preprocessing steps automatically
- Same pipeline applies consistently to new data
- Reduces code complexity and maintenance
- Prevents data leakage between preprocessing steps

## Train-Test Split

**Purpose:** Divide data into training and testing subsets

**Implementation:**
```
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.2,
    random_state=42
)
```

**Parameters:**
- `test_size`: Percentage of data for testing (typically 0.2 = 20%)
- `random_state`: Ensures reproducible splits across runs

## Model Evaluation Metrics

**Using Predefined Functions:**
- Avoids manual confusion matrix calculations
- Simplifies metric computation

**Common Implementations:**
```
from sklearn.metrics import accuracy_score, precision_score, recall_score

accuracy = accuracy_score(y_test, y_pred)
precision = precision_score(y_test, y_pred)
recall = recall_score(y_test, y_pred)
```

**Advantages:** Leverages existing libraries rather than reinventing calculations

## Practical Application Example

**Dataset:** Student placement prediction
- **Features:** Study hours, attendance, previous marks
- **Target:** Placement status (placed/not placed)

**Workflow:**
1. Segregate features (X) and target (y)
2. Perform train-test split
3. Create and fit pipeline
4. Generate predictions
5. Calculate evaluation metrics

## Key Takeaways

- Data preprocessing is essential before model training
- Multiple preprocessing steps must follow a logical sequence
- Scikit-learn pipelines automate and standardize the entire workflow
- Predefined library functions eliminate manual computations
- Consistent preprocessing across training and testing data prevents errors
- Train-test split ensures unbiased model evaluation

### `skill.md`

# Skill Analysis (`skill.md`) — 24. Academic Session 24 - Building a Complete ML Pipeline

- **Date:** 29 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-29`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 6,747 characters

## 1. Core Topics & Concepts Covered
- Machine Learning Workflow and Data Preprocessing
- Overview
- Problem Classification and Context
- Why Data Preprocessing is Critical
- Machine Learning Pipeline Workflow
- Handling Missing Data
- Categorical Data Encoding
- Feature Rescaling
- Problems with Sequential Preprocessing
- Scikit-Learn Pipeline Framework
- Train-Test Split
- Model Evaluation Metrics
- Practical Application Example
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_177543_1eJBKAZTFiUqyaYE8pe9RLaYxuyElmeQJ.ipynb` (31 cells)
**Notebook Sections:** `ML Pipeline` · `Scikit-learn Pipeline`
**Libraries / Imports:** `from sklearn.linear_model import LogisticRegression`, `from sklearn.metrics import accuracy_score`, `from sklearn.metrics import precision_score`, `from sklearn.metrics import recall_score`, `from sklearn.model_selection import train_test_split`, `from sklearn.pipeline import Pipeline`, `from sklearn.preprocessing import StandardScaler`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# The input data can have:
# 1- missing values
# 2- different numerical scales
# 3- duplicate rows
# - inconsistent data
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- `ColumnTransformer` + `Pipeline` guarantees every fold in `cross_val_score` / `GridSearchCV` fits transformers only on that fold's training split (zero leakage!).
- Prefix estimator parameter names with step name + double underscore in GridSearchCV (e.g., `model__n_estimators`).

## 4. Key Session Takeaways
- Data preprocessing is essential before model training
- Multiple preprocessing steps must follow a logical sequence
- Scikit-learn pipelines automate and standardize the entire workflow
- Predefined library functions eliminate manual computations
- Consistent preprocessing across training and testing data prevents errors
- Train-test split ensures unbiased model evaluation

## 5. Chronological Study Flow
- **Before This:** [<- 23. Masterclass 4: Autonomous Navigation Technologies](../23_2026-11-28_Masterclass_Masterclass-4-Autonomous-Navigation-Technologies/links.md)
- **After This:** [25. Tutorial Session - 15 ->](../25_2026-12-01_Tutorial_Tutorial-Session-15/links.md)


---

## Entry: `25_2026-12-01_Tutorial_Tutorial-Session-15`

### `summary.md`

# 25. Tutorial Session - 15

- **Session ID:** `177546`
- **Date & Time:** 1 Dec 2026, 6:30 pm – 8:00 pm (`2026-12-01`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### K-Means Clustering Implementation and Visualization

## Overview
This lecture focused on practical implementation of K-means clustering on cricket player data. The session covered data preparation, determining optimal cluster numbers using the elbow method, applying K-means clustering, and advanced visualization techniques.

## Data Preparation and Preprocessing

- **Dataset**: Cricket player data containing approximately 79 rows with various player statistics
- **Data Cleaning**: Checked for null values, duplicate entries, and outliers
- **Data Type Conversion**: Converted the "highest score" column from string to integer data type (removed asterisks indicating "not out" status)
- **Standardization**: Applied StandardScaler to normalize numerical features, converting large numbers into a simplified, comparable format

## Determining Optimal Number of Clusters - Elbow Method

**Key Concept**: The elbow method helps identify the optimal number of clusters by analyzing the sum of squared deviations (inertia).

- **Process**: 
  - Tested k values ranging from 2 to 7 (determined by dataset size: 79 rows ÷ 10-11 people per group = approximately 7-8 max clusters)
  - Used K-means algorithm with varying cluster numbers
  - Plotted inertia values against k values
  - Identified the "elbow point" where the curve changes direction

- **Optimal Number**: The elbow point was identified at **k=4 clusters**, indicating four optimal groups for the cricket player data

- **Alternative Methods**: For ambiguous cases with multiple peaks, the Silhouette Score can be used as an alternative method to validate cluster numbers

## K-Means Clustering Implementation

**Parameters Used**:
- Number of clusters: 4
- Maximum iterations: 150
- Random state: 32 (ensures reproducible results)

**Process**:
- Imported KMeans from sklearn
- Trained the model on standardized data using `fit()` method
- Generated cluster labels (0, 1, 2, 3) for each player
- Added cluster IDs as a new column to the original dataframe

**Output**: Each player was assigned to one of four clusters based on their statistical properties (runs, average, strike rate, etc.)

## Data Visualization

### Basic Visualization (Matplotlib)
- Used scatter plots to visualize clusters with different colors representing different cluster IDs
- Plotted runs vs. average with cluster IDs as hue

### Advanced Visualization (Plotly)
- **Installation**: `pip install plotly`
- **Implementation**: Created interactive 3D scatter plots using `plotly.express` (imported as px)
- **3D Plot Features**:
  - X-axis: Runs
  - Y-axis: Average
  - Z-axis: Strike Rate
  - Color: Cluster ID
  - Interactive elements: Hover to view player names and statistics, rotate, zoom, and pan the visualization

**Advantages of Plotly**:
- Provides superior 3D visualization compared to Matplotlib
- Interactive features allow viewing clusters from multiple angles
- Easier to identify cluster patterns and relationships in three-dimensional space
- Hover functionality displays detailed player information
- More effective for understanding complex cluster formations

## Key Differences in Visualization Tools
- **Matplotlib**: Good for static plots, basic visualization
- **Plotly**: Advanced visualization library supporting interactive 3D plots, superior for representing complex clustering patterns from different angles

## Learning Outcomes
- Understanding how to preprocess data for clustering algorithms
- Applying the elbow method to determine optimal cluster numbers
- Implementing K-means clustering in Python using scikit-learn
- Creating both basic and advanced visualizations to interpret clustering results
- Using interactive 3D plots for better cluster interpretation

### `skill.md`

# Skill Analysis (`skill.md`) — 25. Tutorial Session - 15

- **Date:** 1 Dec 2026, 6:30 pm – 8:00 pm (`2026-12-01`)
- **Session Type:** `Tutorial` (Practice & Doubts)
- **Instructor / Host:** Divyasriroy Jalaparthi
- **AI Summary Coverage:** 3,736 characters

## 1. Core Topics & Concepts Covered
- K-Means Clustering Implementation and Visualization
- Overview
- Data Preparation and Preprocessing
- Determining Optimal Number of Clusters - Elbow Method
- K-Means Clustering Implementation
- Data Visualization
- Basic Visualization (Matplotlib)
- Advanced Visualization (Plotly)
- Key Differences in Visualization Tools
- Learning Outcomes

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Tutorial notebooks walk through real datasets (including Insurance CSV in Lecture `172293`) and clarify implementation edge cases.
- Re-run notebook steps yourself and inspect shapes/dtypes at each stage.

## 5. Chronological Study Flow
- **Before This:** [<- 24. Academic Session 24 - Building a Complete ML Pipeline](../24_2026-11-29_Academic_Academic-Session-24-Building-a-Complete-ML-Pipeline/links.md)
- **After This:** [26. Program Coordinator Connect ->](../26_2026-12-04_Connect_Program-Coordinator-Connect/links.md)


---

## Entry: `26_2026-12-04_Connect_Program-Coordinator-Connect`

### `summary.md`

# 26. Program Coordinator Connect

- **Session ID:** `177549`
- **Date & Time:** 4 Dec 2026, 6:30 pm – 7:00 pm (`2026-12-04`)
- **Type:** Connect — Policy & Updates (Non-Exam)
- **Instructor / Host:** Himanshu Sagar
- **Tags:** Live, Engagement, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.read.ai/pp

---

## Official LMS AI Summary

### Program Coordinator Connect Session - Examination and Course Updates

## Overview
This session covered important details about the upcoming online evaluation scheduled for December 20th, course structure, and support resources available to students.

## Examination Details

**Exam Timing and Window**
- Examination date: December 20th (Sunday)
- Available window: 12 p.m. to 8 p.m.
- Duration: 90 minutes
- Students can start the exam at any point within the window, but must have at least 90 minutes remaining before 8 p.m.
- Example: Starting at 7:30 p.m. would not be allowed as only 30 minutes remain

**Exam Format and Medium**
- Medium: Online examination conducted on LMS (Learning Management System)
- Syllabus: Module 1 and Module 2
- This evaluation carries 25% weightage in the overall grading
- Only one attempt allowed - no second attempt if the examination is missed
- One detailed email will be sent by tomorrow containing all specifics including question types, format, and marking details

## Proctoring and Technical Setup

**Proctoring Requirements**
- Proctoring setup will be required during the examination
- Smartphone will be used as a secondary device for proctoring purposes
- Detailed instructions on proctoring setup will be provided in the email
- A demo/mock proctoring setup will be made available to help students practice before the actual exam

**Technical Support**
- An "Evaluation Help Desk" Zoom link will remain active throughout the 12 p.m. to 8 p.m. window on December 20th
- Students can join this link if facing any technical issues during the exam
- All support resources and links will be communicated via email

## Important Student Responsibilities

**Submission Process**
- Students must review all questions before submitting
- Only click "Mark as Completed" (submit button) when absolutely finished
- Once "Mark as Completed" is clicked, a confirmation popup will appear
- After final submission, re-entry into the exam is not possible

**Technical Preparation**
- Ensure laptop is fully charged
- Have a backup device available
- Ensure strong internet connectivity
- Avoid taking the exam during the last minutes of the window
- Recommended timing: Early or mid-afternoon (1 p.m. to 6 p.m.) to allow buffer time

**In Case of Technical Interruption**
- If power failure or disconnection occurs, students can log back in and resume the exam
- The exam timer will not reset - only the interrupted time is lost
- Resume is possible only if the 12 p.m. to 8 p.m. window is still active
- If the window closes at 8 p.m., no further attempts are possible

## Course Structure and Grading

**Evaluation Timeline**
- Module 1 and 2: One evaluation (December 20th) - 25% weightage
- Module 3 and 4: Future evaluation - 25% weightage
- Module 5: Separate evaluation - 25% weightage
- Offline exam: 15% weightage
- Capstone project: 10% weightage

**Campus Immersion**
- Expected in March/April of next year
- Formal announcement and dates will be communicated 30 days in advance

## Additional Resources

**Study Materials**
- Pre-notes and cheat sheets have been made available to students
- These reference materials are provided to support exam preparation
- Based on student feedback requesting additional study resources

## Communication and Support

**Important Reminder**
- A comprehensive detailed email will be sent tomorrow containing:
  - Complete examination guidelines
  - Proctoring setup instructions
  - Question types and format
  - Marking scheme
  - All relevant links and resources

**Student Guidance**
- Students are encouraged to thoroughly read the email and click through all provided links
- Any confusion or unclear points should be clarified immediately by calling the program coordinator
- Do not remain in a state of uncertainty - seek clarification before the exam date

**Upcoming Sessions**
- Master class revisiting session by Mr. Amit Tiwari at 8 p.m. today (sharp timing required)
- Next program coordinator connect session scheduled for the following week

### `skill.md`

# Skill Analysis (`skill.md`) — 26. Program Coordinator Connect

- **Date:** 4 Dec 2026, 6:30 pm – 7:00 pm (`2026-12-04`)
- **Session Type:** `Connect` (Policy & Updates (Non-Exam))
- **Instructor / Host:** Himanshu Sagar
- **AI Summary Coverage:** 4,040 characters

## 1. Core Topics & Concepts Covered
- Program Coordinator Connect Session - Examination and Course Updates
- Overview
- Examination Details
- Proctoring and Technical Setup
- Important Student Responsibilities
- Course Structure and Grading
- Additional Resources
- Communication and Support

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Program Coordinator Connect covers batch schedules, exam rules, Construct Day workshops, and progression criteria (non-exam policy guidance).

## 5. Chronological Study Flow
- **Before This:** [<- 25. Tutorial Session - 15](../25_2026-12-01_Tutorial_Tutorial-Session-15/links.md)
- **After This:** [27. Revisiting Masterclass: Autonomous Navigation Technologies ->](../27_2026-12-04_Revisiting-Masterclass_Revisiting-Masterclass-Autonomous-Navigation-Technologi/links.md)


---

## Entry: `27_2026-12-04_Revisiting-Masterclass_Revisiting-Masterclass-Autonomous-Navigation-Technologi`

### `summary.md`

# 27. Revisiting Masterclass: Autonomous Navigation Technologies

- **Session ID:** `179374`
- **Date & Time:** 4 Dec 2026, 8:00 pm – 10:00 pm (`2026-12-04`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.atsnrobotics.com/autonomy-lab

---

## Official LMS AI Summary

### Overview of Autonomous Vehicle Navigation and Control Systems

This lecture covered the foundational concepts of autonomous vehicle navigation, combining perception, localization, mapping, planning, and control systems to enable autonomous movement from point A to point B.

## Navigation Stack: From Sensors to Steering

The navigation process involves four main layers that work in sequence:

- **Localization Layer** (10-200 Hz): Consumes odometry, IMU data, GNSS signals, and LIDAR scans to produce pose, velocity, and covariance measurements
- **Perception/Mapping Layer** (10-30 Hz): Processes point clouds, images, and pose data to generate cost maps and track dynamic obstacles
- **Global Planning Layer** (Up to 1 Hz): Uses predefined static maps to generate reference paths from current position to goal, optimizing for distance, time, or energy
- **Local Planning Layer** (10-20 Hz): Makes real-time decisions using live cost maps and dynamic obstacle predictions to avoid collisions
- **Control Layer** (50-100 Hz): Translates planned trajectories into actual wheel acceleration, steering commands, and velocity adjustments

Each layer builds trust on the previous one, so errors propagate downstream through the system.

## Coordinate Frames and Transform Pipeline

Understanding spatial relationships requires transforming sensor data between multiple coordinate frames:

- **Map Frame**: Global reference of the environment with absolute coordinates
- **Base Link (Car Center)**: The reference point from which all robot measurements are calculated
- **Sensor Frames**: Individual coordinate systems for each sensor (LIDAR, camera, IMU)

Transformation is necessary because sensors are mounted at different locations relative to the car's center. For example, if a LIDAR mounted 1 meter ahead of the car's center detects an obstacle 4 meters away, the actual distance from the car's center is 5 meters. The URDF (Unified Robot Description Format) file defines the robot's physical structure and sensor positions, enabling proper coordinate frame transformations through ROS's TF (Transform Frame) system.

## Odometry and Drift Problems

Odometry estimates vehicle movement through wheel encoders and motion sensors:

- **Wheel Encoders**: Measure wheel rotations, converted to distance traveled using wheel radius and circumference
- **IMU (Inertial Measurement Unit)**: Provides pitch, roll, and yaw rotation data
- **Motion Estimation**: Combining these measurements estimates how far the vehicle has moved

**Critical Challenge - Odometry Drift**: 
- Wheel slipping on slippery surfaces causes false movement readings
- Small heading errors accumulate rapidly (1 degree error = 1.7 meters drift over 100 meters)
- Worn tires and sensor biases compound errors
- These errors "pile up" and cannot be corrected retroactively without additional sensor fusion

## Map Types for Autonomous Navigation

**Occupancy Grid Map**:
- 2D grid-based representation dividing space into cells
- Each cell marked as occupied, free, or unknown (50/50 probability)
- Confidence increases with repeated observations
- Best for 2D LIDAR and obstacle avoidance in indoor environments
- Grows with area and resolution

**Point Cloud Map**:
- 3D representation created by 3D LIDAR systems
- Dense point clusters represent buildings or obstacles
- Sparse point lines represent walls
- Upright point clusters represent people
- Can be remapped when environmental conditions change (seasons, weather)
- Best for comprehensive 3D environment mapping

**HD (High-Definition) Map**:
- Topological and rule-based map incorporating lane markings, traffic signs, speed limits
- Includes crosswalks, lane edges, traffic light positions
- Understands driving rules and constraints
- Created through surveys and satellite imagery (similar to Google Maps)
- Provides context beyond physical obstacles

## Probabilistic Localization and Sensor Fusion

Localization uses a predict-observe-correct cycle rather than claiming absolute position knowledge:

- **Prediction Phase**: Estimate new position based on motion model and previous state
- **Observation Phase**: Compare sensor readings against known map features
- **Correction Phase**: Update belief by blending multiple sensor inputs

**Kalman Filter Approach**: When multiple sensors provide conflicting information (wheels say 15 meters moved, GPS says 16 meters), the filter blends these inputs based on sensor reliability to produce optimal estimate (15.5 meters).

**Extended Kalman Filter (EKF)**: Handles curved paths by "zooming in" on curve sections until they appear linear, then estimating locally

**Unscented Kalman Filter (UKF)**: Sends "scout" particles ahead to predict outcomes on sharp curves; better for high-curvature paths

**Particle Filter**: Maintains crowd of position guesses that multiply when matching sensor observations and die off when inconsistent with measurements

## SLAM (Simultaneous Localization and Mapping)

SLAM combines localization with map building in real-time:

- Detects and remembers landmarks during exploration
- Closes loops by recognizing previously visited areas
- Corrects accumulated drift when loop closure occurs
- Different implementations: EKF-SLAM (classical), Particle SLAM, Graph SLAM (Cartographer, LeGO-LOAM, ORB-SLAM3)

## Route Planning Methods

**Global Planning Algorithms** (optimizing for shortest distance):

- **Dijkstra**: Explores all directions without heuristics; guaranteed shortest path but computationally expensive
- **A* (A-Star)**: Uses heuristic (straight-line distance to goal) to focus search; faster than Dijkstra while maintaining optimality
- **Hybrid A***: Combines A* heuristics with vehicle kinematic constraints
- **RRT (Rapidly Exploring Random Tree)**: Probabilistically builds tree of random branches; useful for complex environments

Global planners publish less frequently (1 Hz) because they work with static maps and don't need to remember dynamic obstacles.

## Model Predictive Control (MPC)

Control translates planned paths into actual vehicle motion:

- **Planning Phase**: Determines what path to follow from A to B
- **Control Phase**: Decides how fast to move and when to steer to stay on that path

**MPC Process**:
1. Look ahead a fixed distance and predict next actions
2. Evaluate trajectory against constraints (speed limits, lane boundaries, obstacle distances)
3. Apply best action and repeat
4. Correct continuously if drifting from planned path

Different control methods serve different purposes:
- **Pure Pursuit**: Steer toward a point ahead on the path
- **Stanley Method**: Correct both heading error and lateral offset from centerline
- **PID (Proportional-Integral-Derivative)**: React to gap between desired and actual position, adjusting proportionally to change rate

## Pedestrian-Aware Planning and Contingency Handling

Autonomous systems must predict multiple possible futures:

- **Multiple Future Prediction**: A pedestrian at a zebra crossing might walk straight or cross; vehicle must prepare for both scenarios
- **Contingency Planning**: Even if a ball can be easily avoided, predict that a child might run to retrieve it; therefore slow down preemptively
- **Uncertainty Management**: Lower visibility (fog) requires slower speeds and larger safety margins; higher visibility allows faster decision-making

## Comparison: Tesla vs. Waymo Approaches

**Waymo (LIDAR-based)**:
- Uses 3D LIDAR for 360-degree perception
- Requires less training data and GPU compute
- Easier design complexity with established algorithms
- Higher sensor cost due to expensive LIDAR systems

**Tesla (Camera-only)**:
- Four cameras (front, sides, back) provide redundant vision
- Mimics human perception more closely
- Requires massive training data and powerful GPU processing
- More complex machine learning but lower sensor cost
- Uses Vision-Language-Action models with large language models

## Key Challenges in Indian Roads

Autonomous navigation in India requires sophisticated uncertainty handling due to:

- Unpredictable driving behaviors
- Mixed vehicle types and non-standard road usage
- Inadequate road infrastructure
- Requires more advanced algorithms than developed nations with standardized driving patterns

## Practical Workshop Activities

The Autonomy Lab simulations provide hands-on learning:

- **Frame Detective**: Visualize coordinate frame transformations between map view (top-down) and car view (forward-looking perspective)
- **Drift Walker**: Simulate odometry drift by driving a 1-meter or 8-meter square; adjust wheel slip, wheel radius error, gyro bias, and sensor noise to observe cumulative drift effects

Understanding how errors compound helps designers implement robust sensor fusion and localization systems.

### `skill.md`

# Skill Analysis (`skill.md`) — 27. Revisiting Masterclass: Autonomous Navigation Technologies

- **Date:** 4 Dec 2026, 8:00 pm – 10:00 pm (`2026-12-04`)
- **Session Type:** `Revisiting-Masterclass` (Exam-Tested (AVT Domain Revision))
- **Instructor / Host:** Amit Tiwari
- **AI Summary Coverage:** 8,806 characters

## 1. Core Topics & Concepts Covered
- Overview of Autonomous Vehicle Navigation and Control Systems
- Navigation Stack: From Sensors to Steering
- Coordinate Frames and Transform Pipeline
- Odometry and Drift Problems
- Map Types for Autonomous Navigation
- Probabilistic Localization and Sensor Fusion
- SLAM (Simultaneous Localization and Mapping)
- Route Planning Methods
- Model Predictive Control (MPC)
- Pedestrian-Aware Planning and Contingency Handling
- Comparison: Tesla vs. Waymo Approaches
- Key Challenges in Indian Roads
- Practical Workshop Activities

## 2. Session Artifacts & Format
- No Colab notebook downloaded for this session; focus on conceptual/domain takeaways in [summary.md](./summary.md).

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Path planning stack: Global Planner (A*, Dijkstra) computes full map route vs Local Planner (DWA, TEB) reacts to dynamic obstacles.
- Distinguish **2D Occupancy Grid** (0=free, 100=occupied, -1=unknown) vs **3D SLAM**, and SLAM vs Localization (AMCL).

## 5. Chronological Study Flow
- **Before This:** [<- 26. Program Coordinator Connect](../26_2026-12-04_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [28. Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice ->](../28_2026-12-05_Academic_Academic-Session-25-Module-Wrap-up-Hands-On-Predictive/links.md)


---

## Entry: `28_2026-12-05_Academic_Academic-Session-25-Module-Wrap-up-Hands-On-Predictive`

### `summary.md`

# 28. Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice

- **Session ID:** `177544`
- **Date & Time:** 5 Dec 2026, 2:00 pm – 4:00 pm (`2026-12-05`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1guDzaJEz638rW9UDbXwSyyTJmUrU7B3k?usp=sharing

---

## Official LMS AI Summary

### ### Introduction to Predictive Modeling with Python

This lecture provides a comprehensive overview of building predictive models using pandas and scikit-learn libraries, with a detailed walkthrough of the entire machine learning pipeline for classification problems.

---

## Module 1 and 2 Examination Details

- **Date**: December 20th (Sunday)
- **Time Window**: 12:00 PM to 8:00 PM
- **Duration**: 90 minutes per candidate
- **Latest Start Time**: 6:30 PM (to ensure full 90-minute duration before portal closes at 8:00 PM)
- **Weightage**: 25% of overall grade
- **Platform**: LMS (Learning Management System)
- **Attempts**: Only one attempt allowed

### Proctoring Setup Requirements
- Requires both laptop/desktop and smartphone as secondary device
- Video, audio, and screen sharing permissions must be enabled
- Proctoring setup video and guidelines provided via email links
- Mock evaluation available for practice before actual exam

### Question Format and Marking
- Multiple question types included (specific formats in email)
- **No negative marking**
- Specific marks per question (details in format document)
- Exam is proctored; handwritten notes allowed if visible on smartphone camera
- On-screen calculator permitted
- No external resources (Google, ChatGPT, or similar tools) allowed

### Support and Important Information
- Help desk support via Zoom: 11:45 AM to 8:00 PM
- Syllabus and lecture links provided in email
- Plagiarism policy strictly enforced
- Technical issues: Contact POC on help desk or instructor via phone (number in email)
- Contact hours: 1:00 PM to 7:00 PM, Monday to Saturday

---

## Predictive Modeling Fundamentals

### What is a Predictive Model?

A predictive model is a program that:
- Learns patterns from historical/training data
- Uses these patterns to make predictions on unknown/new data
- Applies learned relationships to forecast future outcomes

**Example**: Using student data (attendance, marks, internship status) to predict job placement outcomes

---

## Machine Learning Pipeline Overview

The complete ML pipeline consists of the following stages:

1. **Problem Definition**: Understand the business problem and define clear objectives
2. **Data Collection**: Gather relevant data related to the problem
3. **Data Exploration**: Analyze data structure, distributions, and relationships
4. **Data Cleaning & Preprocessing**: Handle missing values, outliers, and format data for analysis
5. **Data Splitting**: Divide data into training (80%) and testing (20%) sets
6. **Model Training**: Select appropriate algorithm and train on training data
7. **Predictions**: Generate predictions on test data
8. **Model Evaluation**: Assess model performance using appropriate metrics
9. **Improvement & Monitoring**: Refine model and deploy to production

---

## Classification vs. Regression

| Aspect | Classification | Regression |
|--------|-----------------|-----------|
| **Output Type** | Categorical/Class labels | Continuous numerical values |
| **Examples** | Spam/Not spam, Pass/Fail, Yes/No, Disease/No disease | House price, Salary, Temperature, Stock price |
| **Use Case** | Predicting discrete categories | Predicting quantities |

---

## Essential Libraries for Predictive Modeling

```python
import pandas as pd          # Data manipulation and analysis
import numpy as np           # Numerical computing
import matplotlib.pyplot as plt  # Data visualization
import seaborn as sns        # Statistical visualization
```

---

## Hands-On Implementation: Student Placement Prediction

### Dataset Overview

Sample dataset with 30 rows and 5 columns:
- **Features**: Study_hours, Attendance, Previous_marks, Internship
- **Target**: Placed (1 = Yes, 0 = No)

### Initial Data Analysis

**Key exploration steps:**

- `df.head()` and `df.tail()` - View first and last rows
- `df.shape` - Confirm dimensions (30 rows, 5 columns)
- `df.info()` - Check data types and missing values (all columns have 30 non-null integer values)
- `df.describe()` - Generate statistical summary (count, mean, std, min, 25%, 50%, 75%, max)

**Key Finding**: No missing data present; all columns contain 30 valid entries

### Data Visualization

**Count Plot for Target Variable:**
```python
import seaborn as sns
sns.countplot(data=df, x='placed')
```
- Shows distribution: 14 students not placed, 16 students placed
- Validates balanced dataset suitable for training

---

## Feature and Target Separation

### Approach 1 (Not Recommended)
```python
X = df[['study_hours', 'attendance', 'previous_marks', 'internship']]
y = df['placed']
```
*Issue*: Manual column listing is error-prone with large datasets

### Approach 2 (Recommended)
```python
X = df.drop('placed', axis=1)  # axis=1 drops column (not row)
y = df['placed']
```
*Benefit*: Automatically selects all features except target

---

## Train-Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.2,          # 20% for testing, 80% for training
    random_state=42,        # Ensures reproducible results
    stratify=y              # Maintains class proportion in both sets
)
```

**Stratify Parameter**: Ensures train/test sets maintain the same class distribution as original data, critical for imbalanced datasets

**Expected Shapes**:
- `X_train`: (24, 4) - 24 samples, 4 features (80% of 30)
- `X_test`: (6, 4) - 6 samples, 4 features (20% of 30)

---

## Algorithm Selection Guide

| Algorithm | Type | Use Case |
|-----------|------|----------|
| Linear Regression | Regression | Predict continuous values |
| Logistic Regression | Classification | Binary/multi-class classification |
| Decision Trees | Both | Classification and regression |
| Random Forest | Both | Ensemble-based classification/regression |
| K-Nearest Neighbors (KNN) | Both | Supervised learning for both tasks |
| Support Vector Machine (SVM) | Both | Classification and regression |

**For this task**: Logistic Regression selected (binary classification problem)

---

## Model Training

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
model.fit(X_train, y_train)
```

### What Happens During Training

1. Model receives training data (X_train, y_train)
2. Learns relationship between input features and output class
3. Calculates model parameters to distinguish between classes
4. Generates equation/decision boundary for predictions

### Model Parameters

```python
model.coef_      # Coefficients for each feature
model.intercept_ # Intercept value
```
These parameters form the mathematical equation used for predictions

---

## Making Predictions

### Class Predictions
```python
y_pred = model.predict(X_test)
# Output: Array of predicted classes (0 or 1)
# Example: [0, 0, 0, 1, 0, 0]
```

### Probability Predictions
```python
probabilities = model.predict_proba(X_test)
# Output: 2D array with probability for each class
# Column 0: Probability of not placed (class 0)
# Column 1: Probability of placed (class 1)
```

**Key Insight**: Logistic Regression ultimately predicts probabilities; the class with higher probability becomes the final prediction

### Extracting Placement Probabilities
```python
placement_prob = model.predict_proba(X_test)[:, 1]
# Extracts probability of placement (class 1) for all samples
```

---

## Model Evaluation

### Comparison of Predictions vs Actual Values

```python
results = pd.DataFrame({
    'actual': y_test,
    'predicted': y_pred
})
results['correct'] = results['actual'] == results['predicted']
```

### Accuracy Score

```python
from sklearn.metrics import accuracy_score

accuracy = accuracy_score(y_test, y_pred)
# Example output: 0.83 (83% accuracy)
```

**Interpretation**: Model correctly predicted placement status for 83% of test samples (5 out of 6 correct predictions)

### Additional Evaluation Metrics

- **Precision Score**: Proportion of positive predictions that were correct
- **Recall Score**: Proportion of actual positives correctly identified
- **Additional metrics**: Import from `sklearn.metrics` as needed

---

## Key Takeaways

- **Pipeline is universal**: These steps apply to virtually all machine learning problems in various forms
- **Practice is essential**: Implementation practice is more valuable than theory alone
- **Parameter understanding**: Understanding what each parameter (coefficients, intercept, probabilities) represents is crucial
- **Stratification matters**: Use stratified split for balanced class distribution in train-test sets
- **Evaluation is critical**: Always evaluate model performance using appropriate metrics before deployment

### `skill.md`

# Skill Analysis (`skill.md`) — 28. Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice

- **Date:** 5 Dec 2026, 2:00 pm – 4:00 pm (`2026-12-05`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 8,692 characters

## 1. Core Topics & Concepts Covered
- ### Introduction to Predictive Modeling with Python
- Module 1 and 2 Examination Details
- Proctoring Setup Requirements
- Question Format and Marking
- Support and Important Information
- Predictive Modeling Fundamentals
- What is a Predictive Model?
- Machine Learning Pipeline Overview
- Classification vs. Regression
- Essential Libraries for Predictive Modeling
- Hands-On Implementation: Student Placement Prediction
- Dataset Overview
- Initial Data Analysis
- Data Visualization
- Feature and Target Separation
- Approach 1 (Not Recommended)

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_177544_1guDzaJEz638rW9UDbXwSyyTJmUrU7B3k.ipynb` (36 cells)
**Notebook Sections:** `Predictive Model`
**Libraries / Imports:** `from sklearn.linear_model import LogisticRegression`, `from sklearn.metrics import accuracy_score`, `from sklearn.model_selection import train_test_split`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`, `import seaborn as sns`

**Sample Code Block from Class Notebook:**
```python
#ML Pipeline
# 1. Problem definition
# 2. Collect the data
# 3. Cleaning and Pre-processing
# 4. Split the data --> train & test data
# 5. Model training
# 6. Make predictions
# 7. Evaluate the model
# 8. Deployment and Monitoring
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- End-to-end modeling checklist: inspect target & leakage -> split train/test -> build ColumnTransformer preprocessing -> baseline model -> CV compare -> tune -> evaluate on untouched test set.
- Verify problem type (Regression vs Classification) before picking `R^2`/`RMSE` vs `F1`/`ROC-AUC`.

## 4. Key Session Takeaways
- **Pipeline is universal**: These steps apply to virtually all machine learning problems in various forms
- **Practice is essential**: Implementation practice is more valuable than theory alone
- **Parameter understanding**: Understanding what each parameter (coefficients, intercept, probabilities) represents is crucial
- **Stratification matters**: Use stratified split for balanced class distribution in train-test sets
- **Evaluation is critical**: Always evaluate model performance using appropriate metrics before deployment

## 5. Chronological Study Flow
- **Before This:** [<- 27. Revisiting Masterclass: Autonomous Navigation Technologies](../27_2026-12-04_Revisiting-Masterclass_Revisiting-Masterclass-Autonomous-Navigation-Technologi/links.md)
- **After This:** _End of Module 2_
