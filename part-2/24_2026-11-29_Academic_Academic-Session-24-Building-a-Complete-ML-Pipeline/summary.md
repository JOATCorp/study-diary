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
