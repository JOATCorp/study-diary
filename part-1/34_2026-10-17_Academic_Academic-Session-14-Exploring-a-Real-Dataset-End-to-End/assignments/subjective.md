# Exploring a Real Dataset End-to-End - Subjective

- **Assignment ID:** `85127`
- **Lecture:** Academic Session 14 - Exploring a Real Dataset End-to-End
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function clean_students(df) that returns a fully cleaned copy of a messy student DataFrame.

You are a data analyst at a college. The academic office exports student records every week. The export has repeated rows, empty cells, mixed-case branch codes and impossible values. Your function must fix all of these without changing the original DataFrame.

2. Approach:


Remove duplicate rows and work on a copy, so the original df is never changed.

Fill missing Age, Marks and Attendance values with the median of that same column.

Fill the missing Student value with "Unknown".

Convert every Branch code to upper case, because each code is an acronym.

Keep only rows where Age is 16 to 100, and Marks and Attendance are each 0 to 100.

Use Pandas methods only and assign every change back so it sticks.


3. Expected Output:

Sample input (7 rows; columns Student text, Branch text, Age number, Marks number, Attendance number):

index,Student,Branch,Age,Marks,Attendance
0,S11,cse,20,81,92
1,S12,ECE,NaN,67,85
2,S13,me,23,NaN,78
3,S11,cse,20,81,92
4,NaN,Cse,19,74,NaN
5,S15,ece,210,59,88
6,S16,ME,22,112,90

Expected output for that input:

   Student Branch   Age  Marks  Attendance
0      S11    CSE  20.0   81.0        92.0
1      S12    ECE  22.0   67.0        85.0
2      S13     ME  23.0   74.0        78.0
4  Unknown    CSE  19.0   74.0        88.0
Original rows: 7

4. Starter Code:

import numpy as np
import pandas as pd

data = {
    "Student": ["S11", "S12", "S13", "S11", np.nan, "S15", "S16"],
    "Branch": ["cse", "ECE", "me", "cse", "Cse", "ece", "ME"],
    "Age": [20, np.nan, 23, 20, 19, 210, 22],
    "Marks": [81, 67, np.nan, 81, 74, 59, 112],
    "Attendance": [92, 85, 78, 92, np.nan, 88, 90],
}
df = pd.DataFrame(data)


def clean_students(df):
    # TODO: remove duplicates and work on a copy
    # TODO: fill Age, Marks and Attendance with each column's own median
    # TODO: fill the missing Student value with "Unknown"
    # TODO: convert Branch to upper case
    # TODO: build a criteria mask and return only the valid rows
    pass


cleaned_df = clean_students(df)
print(cleaned_df)
print("Original rows:", len(df))

Bonus (Optional):

Also print the percentage of missing cells in the original df, rounded to 2 decimal places, using the boolean mean trick. For the sample input it should be 11.43. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
