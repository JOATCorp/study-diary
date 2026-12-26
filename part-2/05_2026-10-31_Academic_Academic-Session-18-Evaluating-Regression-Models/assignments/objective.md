# Evaluating Regression Models - Objective

- **Assignment ID:** `85685`
- **Lecture:** Academic Session 18 - Evaluating Regression Models
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager is sorting a backlog of machine learning ideas. Only the ideas that are regression problems go to the regression team. Regression is supervised learning, where every row has a target, and that target is a continuous number.

Which idea should go to the regression team?
Deciding if a loan is approved from credit score data
Estimating a student's marks from attendance and study hours
Flagging each incoming email as spam or not spam
Grouping past orders from rows that carry no target label

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst at a food delivery company is checking a model that predicts delivery time in minutes. For one order, the actual delivery time was 30 minutes and the model predicted 34 minutes. Error is computed as actual minus predicted.

What is the error for this order, and how is the case named?
Error of 4, an under-prediction
Error of 4, an over-prediction
Error of -4, an over-prediction
Error of -4, an under-prediction

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior ML engineer has two Python lists, actual = [12, 18, 25] and predicted = [10, 20, 21]. The engineer wants a one-line list comprehension that returns the absolute errors [2, 2, 4].

Which line produces [2, 2, 4]?
[abs(a - p) for a, p in zip(actual, predicted)]
[abs(a - p) for a, p in (actual, predicted)]
[abs(actual - predicted) for a, p in zip(actual, predicted)]
[abs(a) - abs(p) for a, p in zip(actual, predicted)]

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data scientist runs this NumPy snippet while evaluating a small pricing model.

import numpy as np

actual = [20, 30, 40, 50]
predicted = [22, 27, 40, 55]
absolute_errors = np.abs(np.array(actual) - np.array(predicted))
print(np.mean(absolute_errors))

What does the snippet print?
10.0
-1.0
9.5
2.5

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer receives actual and predicted values as two plain Python lists. The engineer writes actual - predicted to get the errors before computing MAE. Python stops with an unsupported operand type error.

Which fix makes the subtraction work as a vectorised operation?
Wrap the subtraction in abs() so the sign is dropped first
Convert both lists to NumPy arrays with np.array() first
Typecast both inputs with list() before subtracting them
Pass both lists to zip() and subtract the two zip objects

---

## Question 6 (`MCQ`)

A retail analyst is testing a model that forecasts daily units sold. Over four days the results are:

Day	Actual units	Predicted units
1	10	12
2	20	17
3	30	30
4	40	44

Rounded to 2 decimal places, what is the MSE (mean squared error) of this model?
Section 01 - Evaluating Regression Models - Objective
1
2
3
4
5
6
7
8
9
10
Skipped Question
Attempted Question
Help
PreviousSkipSubmit

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
An ML engineer is reviewing a teammate's notes on mean absolute error (MAE) before a model review. The notes contain four statements.

Which two statements about MAE are correct?
MAE is one value for the whole dataset, so it is not stored as a DataFrame column
A higher MAE signals a better model, because it explains more variation in the target
mean_absolute_error from sklearn.metrics returns the same MAE and is the preferred option
MAE averages the signed errors, so over- and under-predictions cancel each other out

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst evaluates two models on the same target with r2_score. Model 1 scores an R² of 0.9. Model 2 scores an R² of -0.3. R² is computed as 1 - (SS_res / SS_total).

Which statements about these two R² results hold true?
An R² of -0.3 is impossible, so the second evaluation must contain a coding bug
An R² of 0.9 means the first model explains 90% of the variation in the target
A lower R² is better, so the second model should be chosen over the first one
A negative R² means SS_res is larger than SS_total for the second model

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A pricing team compares two regression models on four products. All other conditions are equal.

Product	Actual	Model 1	Model 2
P1	100	104	90
P2	120	118	130
P3	140	141	150
P4	160	155	150

Which conclusions follow from these predictions?
Model 1 has an MAE of 3.0, while model 2 has an MAE of 10.0
The absolute difference between the two models' MAE values is 7.0
Model 1 has the higher R², so it explains more of the target's variation
Model 2's MSE equals 10.0, the same as its MAE, since every error is 10

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A backend engineer adds an evaluation step to a service and runs this code.

actual = [15, 25, 35]
predicted = [18, 22, 35]
pairs = zip(actual, predicted)
print(pairs)
signed = [a - p for a, p in zip(actual, predicted)]
squared = [(a - p) ** 2 for a, p in zip(actual, predicted)]
print(signed, sum(squared) / len(squared))

Which statements about this code and its output are correct?
print(pairs) shows the list of pairs [(15, 18), (25, 22), (35, 35)]
The first row is an under-prediction, since its signed error is -3
The second print shows an MSE of 6.0, the mean of squared errors 9, 9, 0
The second row's error of 3 is an under-prediction, as it predicted below actual

---
