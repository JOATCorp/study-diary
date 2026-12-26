# Building a Complete ML Pipeline - Subjective

- **Assignment ID:** `87012`
- **Lecture:** Academic Session 24 - Building a Complete ML Pipeline
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write one Python script that preprocesses a student placement dataset and trains a scikit-learn Pipeline to predict placement.

You are a junior ML engineer at a training institute. The placement team now runs each preprocessing step in a separate notebook cell. They want one complete, repeatable script that also reports how well the model predicts placement.

2. Approach:

Fill the missing values in StudyHours, Attendance and PreviousMarks with each column's mean.

One-hot encode the Branch column with get_dummies(), using dtype=int so the new columns hold 1 and 0.

Separate the features X (every column except Placed) from the target y (Placed).

Split the data with train_test_split, using test_size=0.25 and random_state=42.

Build a Pipeline with a StandardScaler step and then a LogisticRegression step. Fit it on the training set and predict on the test set.

Print the six lines shown below, with each metric rounded to 2 decimal places. Use pandas and scikit-learn only.

3. Expected Output:

Sample input (12 rows). Schema: StudyHours (float), Attendance (float), PreviousMarks (float), Branch (text: CSE, IT or ECE), Placed (int: 1 = placed, 0 = not placed). NaN marks a missing value.

StudyHours,Attendance,PreviousMarks,Branch,Placed
2,60,55,IT,0
8,92,85,CSE,1
3,NaN,58,ECE,0
7,88,80,IT,1
NaN,70,62,CSE,0
9,95,90,ECE,1
1,55,50,CSE,0
6,85,NaN,IT,1
4,68,60,ECE,0
8,90,88,CSE,1
2,62,52,IT,0
7,86,82,ECE,1

Expected output for that input:

Missing values after filling: 0
Feature columns: ['StudyHours', 'Attendance', 'PreviousMarks', 'Branch_CSE', 'Branch_ECE', 'Branch_IT']
Train rows: 9 | Test rows: 3
Accuracy: 1.00
Precision: 1.00
Recall: 1.00

4. Starter Code:

import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, precision_score, recall_score

# The sample input is already filled in for you.
df = pd.DataFrame({
    'StudyHours': [2, 8, 3, 7, np.nan, 9, 1, 6, 4, 8, 2, 7],
    'Attendance': [60, 92, np.nan, 88, 70, 95, 55, 85, 68, 90, 62, 86],
    'PreviousMarks': [55, 85, 58, 80, 62, 90, 50, np.nan, 60, 88, 52, 82],
    'Branch': ['IT', 'CSE', 'ECE', 'IT', 'CSE', 'ECE', 'CSE', 'IT', 'ECE', 'CSE', 'IT', 'ECE'],
    'Placed': [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1],
})

# TODO 1: fill the gaps in StudyHours, Attendance and PreviousMarks with each column's mean
# TODO 2: one-hot encode Branch with get_dummies (dtype=int)
# TODO 3: separate the features X from the target y (Placed)
# TODO 4: split with test_size=0.25 and random_state=42
# TODO 5: build the Pipeline (scaler, then model), fit it and predict on X_test
# TODO 6: print the six lines shown in Expected Output

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
