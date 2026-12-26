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
