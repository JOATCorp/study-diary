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
