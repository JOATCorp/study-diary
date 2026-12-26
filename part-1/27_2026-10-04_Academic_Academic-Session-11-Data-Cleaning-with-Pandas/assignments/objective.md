# Data Cleaning with Pandas - Objective

- **Assignment ID:** `84435`
- **Lecture:** Academic Session 11 - Data Cleaning with Pandas
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst keeps mixing up students.loc[...] and students.iloc[...] while pulling rows from a students DataFrame. A senior data analyst offers a memory trick based on the extra "i" in iloc.

What does the extra "i" in iloc tell the analyst about how it selects data?
It selects rows by their index labels and includes the end label
It selects by integer position and has nothing to do with labels
It selects by label and then resets the index to start again at 0
It selects columns only, while loc is kept for selecting rows

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer finds that 30 lakh customer records contain gaps where customers skipped form fields. A junior colleague proposes deleting every row that has even one missing value. A senior data engineer calls this the "ostrich mentality".

What problem with this plan is the senior engineer pointing at?
Dropping is risky because it fills each gap with an incorrect zero value
Dropping replaces each gap with the column mean before removing the row
Dropping hides the gaps without treating them and loses valid data too
Dropping can only run when every column in the table holds numbers

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product analyst at an ed-tech company has a students DataFrame with a Branch column. The head of admissions wants the number of students in each branch, with the most common branch listed first.

Which single call gives the analyst this result?
students['Branch'].value_counts()
students['Branch'].count()
students['Branch'].nunique()
students['Branch'].unique()

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is checking a report built from this students DataFrame, which has the default index on the left:










































Student_ID	Branch	Marks
0	S101	CSE	72
1	S102	ECE	64
2	S103	ME	81
3	S104	CSE	90
4	S105	ECE	55

The report runs students.iloc[1:3].

Which Student_ID values appear in the output?
S102, S103 and S104
S101, S102 and S103
S103 and S104 only
S102 and S103 only

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst works with a students DataFrame that has the default index 0 to 9 and the columns Student_ID, Name, Branch and Marks. The analyst needs only the rows labelled 2, 3 and 4, and only the Name and Marks columns.

Which line should the analyst write?
students.iloc[2:4, ['Name', 'Marks']]
students.loc[2:5, ['Name', 'Marks']]
students.loc[2:4, ['Name', 'Marks']]
students[['Name', 'Marks']].iloc[2:4]

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer is cleaning a students DataFrame whose columns are Student_ID, Branch, Marks and Attendance. Pandas is already imported as pd. The engineer runs this line to fill the missing marks:

students['Marks'] = students['marks'].fillna(50)

The line stops with a KeyError.

What is the cause of the error?
fillna() accepts only the column mean, never a fixed number like 50
The column is named Marks, so the lookup of marks raises the error
fillna() must run on the whole DataFrame, never on a single column
isnull() has to run first, or fillna() cannot locate the gaps

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst is reviewing selection code written by a new team member. The code works on a students DataFrame with the default index and the columns Name, Branch and Marks, and on an employees DataFrame with the columns Employee_ID, Department and Salary.

Which statements about these selections are correct?
students.loc[1:3] returns the rows labelled 1, 2 and 3
students.iloc[1:3] returns the rows at positions 1, 2 and 3
employees[['Employee_ID', 'Salary']] returns a two-column DataFrame
students.loc[:, 1:3] picks the second and third columns by position

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer receives a students DataFrame where some fields were never collected. Pandas shows the gaps as NaN:









































Student_ID	Marks	Attendance	Study_Hours
0	S1	72	NaN	3
1	S2	NaN	80	NaN
2	S3	65	90	4
3	S4	NaN	85	2

Which readings of the missing-value checks on this table are accurate?
students.isnull().sum() returns one total of 4 for the whole table
students.isnull().sum().sum() returns 4 for the whole table
students[students.isnull().any(axis=1)] keeps only 2 rows
students.isnull().sum(axis=1) gives 2 for the row labelled 1

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
An operations analyst at a training institute must compute the class average attendance. Two students have no attendance recorded:






























Student_ID	Attendance
S1	70
S2	NaN
S3	90
S4	80
S5	NaN

The analyst plans to run:

average_attendance = students['Attendance'].mean()
students['Attendance'] = students['Attendance'].fillna(average_attendance)

Which conclusions about this column and these choices hold?
The mean of the three recorded values is 80, so both gaps become 80
Filling both gaps with 100 instead would leave the class average at 80
Dropping the rows that have gaps keeps 4 of the 5 students in the table
Filling both gaps with 60 instead would pull the class average down to 72

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer is preparing a branch report from this students DataFrame:














































Student_ID	Branch	Marks
S1	CSE	70
S2	ECE	82
S3	NaN	64
S4	CSE	91
S5	ME	58
S6	CSE	77
S7	NaN	85

The engineer then fills the gaps with a new category:

students['Branch'] = students['Branch'].fillna('Unknown')

Which of these results would the engineer actually see?
Before the fill, students['Branch'].count() returns 7, one per row
After the fill, value_counts() on Branch lists CSE first with a count of 3
After the fill, nunique() on Branch returns 4, since Unknown is now a value
sort_values('Branch') reorders the Branch column but leaves Marks in place

---
