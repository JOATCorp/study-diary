# Logistic Regression for Classification - Objective

- **Assignment ID:** `85663`
- **Lecture:** Academic Session 19 - Logistic Regression for Classification
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst is comparing two regression models that predict delivery cost. Model X reports an MAE of 3.2 and an R² of 0.71. Model Y reports an MAE of 4.1 and an R² of 0.64. Before picking a winner, the analyst needs to be sure which direction counts as "better" for each metric.

Which reading of the two metrics is correct?
Both MAE and R² are error metrics, so a lower value is better for each
MAE is an error where lower is better, and R² is a score where higher is better
MAE is a score where higher is better, and R² is an error where lower is better
Both MAE and R² are score metrics, so a higher value is better for each one

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager at a payments company is reviewing four modelling ideas from the analytics team. The manager wants to fund only the idea that is a classification problem, because the team has just set up a classification toolkit.

Which idea is a classification problem?
Predicting tomorrow's temperature for a delivery city
Predicting a customer's monthly spend in rupees next month
Predicting an employee's salary from years of experience
Predicting whether a card transaction is fraudulent or not

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An ML engineer at an agritech startup is building a model that looks at a photo's extracted features and predicts the fruit. The possible outcomes are banana, strawberry, orange and mango, and no other restriction is given.

What kind of problem is the engineer solving?
Multi-class classification, because there are four outcome classes
Binary classification, since each fruit is either present or absent
Regression, because each fruit can be encoded as a number from 0 to 3
One-class classification, as every row describes only a single fruit

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data scientist writes the sigmoid function in NumPy and tests it on a single value before using it on arrays.

import numpy as np

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

print(sigmoid(0))

What does this code print, and why?
It prints 0.0, because e raised to the power 0 is zero
It prints 1.0, as the sigmoid output peaks at exactly x = 0
It prints 0.5, because 1 divided by (1 + 1) gives one half
It prints 2.718, as e raised to the power 0 is Euler's number

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is preparing a pandas DataFrame df with two columns, study hours and result, for a scikit-learn LogisticRegression model. The engineer needs the feature matrix X in the form scikit-learn expects.

Which line should the engineer write for X?
X = df["study hours"], because single brackets return a DataFrame
X = df[["study hours"]], because double brackets return a DataFrame
X = df[["study hours"]], because double brackets return a Series
X = df["study hours"], because scikit-learn expects a Series for X

---

## Question 6 (`MCQ`)

A data analyst is checking a regression model before moving the team to classification work. The model made four predictions:

Row	Actual	Predicted
1	6	5
2	8	11
3	4	4
4	10	7

Error is actual minus predicted, and mean squared error (MSE) is the mean of the squared errors.

Rounded to 2 decimal places, what is the MSE of these predictions?
Section 01 - Logistic Regression for Classification - Objective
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
A data scientist plots the sigmoid function, σ(x) = 1 / (1 + e^(−x)), over inputs from −10 to 10 and presents the curve to a product team that will use its outputs as probabilities.

Which statements about the sigmoid function are correct?
Its output is always greater than 0 and less than 1, for any input x
A negative input such as x = −4 returns a negative output value
The curve is symmetric about x = 0, where the output equals 0.5
A very large positive input can push the output above 1, e.g. 1.05

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
An ML engineer has a DataFrame whose df.shape is (40, 2). After separating X and y, the engineer runs:

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=7
)

Which statements correctly describe this split?
The training set holds 8 rows and the test set holds 32 rows
The test set holds 8 rows and the training set holds 32 rows
Each rerun of the script yields a different random split of rows
Fixing random_state lets the same split be regenerated every run

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A lead data scientist at a lending company lists four modelling tasks with the values each target can take:

Task	Target values
Churn	stays, leaves
Ticket priority	low, medium, high
Delivery time (minutes)	12.5, 30.0, 47.25, …
Loan status	approved, rejected

Which conclusions about these tasks are correct?
Churn is binary classification, since its target has two classes
Loan status is binary classification, with two possible outcomes
Ticket priority becomes binary once it is encoded as 0, 1 and 2
Delivery time is regression, since its target is a continuous value

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A fraud analytics manager compares two models on the same three transactions. One is linear regression and one is logistic regression, and both were trained on a target encoded as fraud = 1 and not fraud = 0.

Transaction	Linear regression output	Logistic regression output
T1	−0.4	0.12
T2	0.62	0.62
T3	1.35	0.91

Which statements does this comparison support?
The linear outputs −0.4 and 1.35 are valid probabilities of fraud
The logistic output 0.91 for T3 means a 9% probability of fraud
The linear outputs −0.4 and 1.35 show why it is unfit for this task
The logistic output 0.62 for T2 means a 62% probability of fraud

---
