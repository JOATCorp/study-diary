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
