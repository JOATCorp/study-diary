# Data Preprocessing and Feature Preparation - Subjective

- **Assignment ID:** `85347`
- **Lecture:** Academic Session 16 - Data Preprocessing and Feature Preparation
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function clean_students(raw) that returns a cleaned copy of a raw student DataFrame.

You are an ML engineer building a model that predicts whether a student passes an exam. The raw table needs data preprocessing and feature preparation: it has missing values and a duplicate row. The original DataFrame must stay unchanged as a backup.

2. Approach:

Make an independent copy of raw with .copy(), so the original is never changed.

Print the percentage of missing values in each column, rounded to 2 decimal places.

Remove duplicate rows from the copy and keep the result.

Create a SimpleImputer with the mean strategy for the three numeric columns.

Fill the numeric columns with the imputer and return the cleaned copy.

Use only pandas, NumPy and scikit-learn's SimpleImputer.

3. Expected Output:

Sample input (the raw DataFrame):

  student  attendance  study_hours  prev_marks result
0       A        85.0          4.0        72.0   Pass
1       B        60.0          NaN        55.0   Fail
2       C         NaN          6.0        80.0   Pass
3       D        92.0          5.0         NaN   Pass
4       B        60.0          NaN        55.0   Fail
5       E        70.0          2.0        48.0   Fail

Expected output for that input:

student         0.00
attendance     16.67
study_hours    33.33
prev_marks     16.67
result          0.00
dtype: float64
  student  attendance  study_hours  prev_marks result
0       A       85.00         4.00       72.00   Pass
1       B       60.00         4.25       55.00   Fail
2       C       76.75         6.00       80.00   Pass
3       D       92.00         5.00       63.75   Pass
5       E       70.00         2.00       48.00   Fail
(6, 5) (5, 5)

The last line shows that raw still has 6 rows while the cleaned copy has 5.

4. Starter Code:

import pandas as pd
import numpy as np
from sklearn.impute import SimpleImputer

raw = pd.DataFrame({
    "student": ["A", "B", "C", "D", "B", "E"],
    "attendance": [85, 60, np.nan, 92, 60, 70],
    "study_hours": [4, np.nan, 6, 5, np.nan, 2],
    "prev_marks": [72, 55, 80, np.nan, 55, 48],
    "result": ["Pass", "Fail", "Pass", "Pass", "Fail", "Fail"],
})

NUM_COLS = ["attendance", "study_hours", "prev_marks"]

def clean_students(raw):
    # TODO: make an independent copy of raw
    # TODO: print the missing-value percentage per column
    # TODO: drop duplicate rows from the copy
    # TODO: fill NUM_COLS with a mean SimpleImputer
    return raw.copy()  # TODO: return your cleaned copy instead

if __name__ == "__main__":
    result = clean_students(raw)
    print(result)
    print(raw.shape, result.shape)

Bonus (Optional):

Reuse the fitted imputer on a second batch of two new students with one missing attendance value. Use imputer.transform(...) so the gap is filled with the mean learned from the first table.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
