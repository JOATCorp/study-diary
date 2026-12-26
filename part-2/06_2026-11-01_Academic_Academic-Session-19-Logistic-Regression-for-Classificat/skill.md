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
