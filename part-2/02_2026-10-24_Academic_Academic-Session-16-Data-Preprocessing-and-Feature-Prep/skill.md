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
