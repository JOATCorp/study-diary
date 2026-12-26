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
