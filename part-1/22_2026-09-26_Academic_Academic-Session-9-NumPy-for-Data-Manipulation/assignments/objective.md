# NumPy for Data Manipulation - Objective

- **Assignment ID:** `84100`
- **Lecture:** Academic Session 9 - NumPy for Data Manipulation
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A retail analyst is manipulating a sales array of shape (6, 3). Each row is a month and the columns are Product A, Product B and Product C, in that order. The analyst wants Product C sales for every month and writes sales[2], but gets March's figures for all three products instead.

Which expression fixes the bug?
`sales[2, :]`
`sales[:, 2]`
`sales[2][:]`
`sales[:2, 2]`

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An operations analyst manipulates weekly scores for three teams stored in a 2D NumPy array. Each row is a team and each column is a week.

m = np.array([
    [54, 67, 71],
    [49, 83, 58],
    [62, 77, 45],
])

Which expression returns the value 83?
`m[1, 1]`
`m[2, 2]`
`m[1, 2]`
`m[-1, 1]`

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A QA engineer records readings from 6 machines over 4 days. Each machine's readings form one inner list, so the Python list of lists has 6 inner lists of 4 values each. The engineer passes this list of lists to np.array and prints the result's shape.

Which shape tuple is printed?
`(4, 6)`
`(24,)`
`(6, 4)`
`(1, 24)`

---

## Question 4 (`Multi-Select`)

Multi Select: Select all correct options
A backend engineer holds five exam marks in a 1D array and stores its length in n.

marks = np.array([67, 74, 91, 58, 88])
n = len(marks)   # 5

The engineer needs the last element, 88.

Which two expressions return 88?
`marks[-1]`
`marks[n]`
`marks[4]`
`marks[-n]`

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A facilities engineer logs six daily temperature readings and prints a slice of them.

temps = np.array([21, 24, 19, 30, 27, 25])
print(temps[1:4])

What does the print statement output?
`[21 24 19]`
`[24 19 30 27]`
`[19 30 27]`
`[24 19 30]`

---

## Question 6 (`Multi-Select`)

Multi Select: Select all correct options
A learning-platform data scientist manipulates results for six students. The columns are student ID, Maths, Python and SQL, in that order.

marks = np.array([
    [101, 78, 84, 66],
    [102, 91, 70, 88],
    [103, 64, 95, 72],
    [104, 85, 77, 90],
    [105, 70, 88, 81],
    [106, 82, 78, 69],
])

Which two statements hold for this array?
`np.mean(marks[:, 2])` gives 82.0, the average Python mark.
`marks[:, [1, 3]]` gives the Maths and Python marks of every student.
`np.min(marks[:, 1])` gives 64, the lowest Maths mark of the six students.
`marks[-1, -1]` gives 106, the ID of the last student in the array.

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A supply-chain analyst manipulates five months of sales stored in a NumPy array. Each row is a month (January to May) and the columns are Product A, Product B and Product C.

sales = np.array([
    [120, 340, 210],   # Jan
    [150, 310, 260],   # Feb
    [135, 355, 240],   # Mar
    [160, 330, 275],   # Apr
    [145, 360, 290],   # May
])

Which statements about this array are correct?
`sales[:, 0]` gives `[120 150 135 160 145]`, Product A for every month.
`sales[-2:, -2:]` gives Products B and C for April and May only.
`sales[:3]` gives the first three products' figures for all five months.
`np.median(sales[:, 2])` gives 260, the middle Product C figure.

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst starts a report on four exam scores and runs this code:

import numpy as np
scores = np.array([70, 85, 91, 66])
print(type(scores))
print(scores.ndim)
print(scores.shape)

Which set of three printed results will the analyst see, in order?
`<class 'list'>`, then `1`, then `(4,)`
`<class 'numpy.ndarray'>`, then `1`, then `(4,)`
`<class 'numpy.ndarray'>`, then `4`, then `(1, 4)`
`<class 'numpy.ndarray'>`, then `2`, then `(1, 4)`

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer keeps a 1D array named daily that holds 5 order counts today. A new value is appended every day, so the array keeps growing. A dashboard must always show the three most recent values, whatever the array's length.

Which expression should the engineer use?
`daily[2:]`
`daily[-3]`
`daily[-3:]`
`daily[:3]`

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An HR analytics engineer is manipulating a students array with 5 rows, one per student, where the first student is at index 0. The columns are student ID, Python mark and SQL mark. The engineer needs the full rows of the second and fourth students only.

Which expressions return exactly those two rows?
`students[1:4]`
`students[1:4:2]`
`students[2:5:2]`
`students[[1, 3]]`

---
