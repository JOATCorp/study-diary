# Data Cleaning with Pandas - Subjective

- **Assignment ID:** `84436`
- **Lecture:** Academic Session 11 - Data Cleaning with Pandas
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Pandas script that fills every missing value in a students table and prints the branch counts.

You are a data analyst at a coaching institute. The weekly progress report breaks whenever marks, attendance or branch are missing. Missing values in Pandas show up as NaN (Not a Number) or None, and both mean the same thing.

2. Approach:


Count the total missing values in the whole table and print that number.

Fill the missing Marks with the mean of the marks that are present.

Fill the missing Attendance with the mean of the attendance values that are present.

Fill the missing Branch values with a new category called "Unknown".

Print the total missing count again to confirm it is now 0.

Print the number of students in each branch, from most frequent to least frequent.


3. Expected Output:

Sample input (the students table, with missing cells shown as None):

Student_ID  Branch  Marks  Attendance
S01         CSE     78     90
S02         ECE     None   85
S03         None    64     70
S04         CSE     88     None
S05         ME      59     75
S06         CSE     None   95
S07         ECE     71     80
S08         None    90     65
S09         CSE     82     85
S10         ECE     68     75

Expected output for that input:

Missing before: 5
Marks filled with: 75.0
Attendance filled with: 80.0
Missing after: 0
Branch
CSE        4
ECE        3
Unknown    2
ME         1
Name: count, dtype: int64

4. Starter Code:

import pandas as pd

# The sample table is already filled in for you.
students = pd.DataFrame({
    'Student_ID': ['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09', 'S10'],
    'Branch': ['CSE', 'ECE', None, 'CSE', 'ME', 'CSE', 'ECE', None, 'CSE', 'ECE'],
    'Marks': [78, None, 64, 88, 59, None, 71, 90, 82, 68],
    'Attendance': [90, 85, 70, None, 75, 95, 80, 65, 85, 75],
})

# TODO: count all missing values in the table
missing_before = None
print("Missing before:", missing_before)

# TODO: compute the mean marks and fill the missing Marks
average_marks = None

# TODO: compute the mean attendance and fill the missing Attendance
average_attendance = None

# TODO: fill the missing Branch values with 'Unknown'

print("Marks filled with:", average_marks)
print("Attendance filled with:", average_attendance)

# TODO: count all missing values again
missing_after = None
print("Missing after:", missing_after)

# TODO: print the number of students in each branch

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
