# Module Wrap-up: Hands-On Predictive Modelling Practice - Objective

- **Assignment ID:** `87611`
- **Lecture:** Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
X = df.drop("placed", axis=1)

What does axis=1 tell drop to do in this line?
Remove the first row of the data frame
Keep only the placed column in the result
Remove the placed column, not a row
Remove every row with a missing value

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager at an online store lists four prediction tasks for the data team. The team wants to start with the task whose output is a definite category.

Which task is a classification problem?
Predict whether an email is spam
Predict the selling price of a house
Predict next month's sales in rupees
Predict tomorrow's temperature in a city

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst loads a dataset into df with shape (50, 6). One of the six columns is the target placed, and the analyst builds X by dropping it. The split then uses test_size=0.2.

What does X_test.shape show after the split?
(40, 5)
(10, 6)
(40, 6)
(10, 5)

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
model.predict_proba(X_test) returns these rows:

[[0.30 0.70]
 [0.85 0.15]
 [0.45 0.55]]

Which list does model.predict(X_test) return for these rows?
[0, 1, 0]
[1, 0, 1]
[1, 1, 0]
[0, 0, 1]

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst at a coaching institute has a data frame df with 18 feature columns and one target column, placed. The analyst wants X to hold every column except the target. Typing all 18 feature names would be slow and could cause spelling mistakes.

Which line builds the feature set X the right way?
X = df.drop("placed", axis=0)
X = df.drop("study_hours", axis=1)
X = df.drop("placed", axis=1)
y = df.drop("placed", axis=1)

---

## Question 6 (`MCQ`)

A machine learning engineer at a college tests a placement model on 8 students. The list y_test holds the actual results. The list y_pred holds the model's predictions, where 1 means placed and 0 means not placed.

Student	Actual (y_test)	Predicted (y_pred)
1	1	1
2	0	0
3	1	0
4	1	1
5	0	0
6	1	1
7	0	1
8	0	0

Rounded to 2 decimal places, what value does accuracy_score(y_test, y_pred) return?
Section 01 - Module Wrap-up: Hands-On Predictive Modelling Practice - Objective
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
A data analyst at a college receives a new placement data frame df with 200 rows. Before any modelling, the analyst runs a few basic checks to find missing values and column types.

Select all that apply: which statements about these exploration calls are true?
df.isnull().sum() returns the number of missing values in each column
df.describe() reports a count for each column that includes null values
df.shape returns the first five rows together with the column count
df.info() lists each column's non-null count and its data type

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A data scientist at a training institute has 40 student rows, with 24 placed (class 1) and 16 not placed (class 0). The data scientist splits the data with this call:

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=7, stratify=y
)

Select all that apply: which statements about this split are true?
The training set gets 25% of the rows, which is 10 rows
Running it again with random_state=7 gives the same split
The test set keeps the 60:40 class ratio of the full data
The value 7 must be changed to 42, the required seed value

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A data scientist at an online learning platform builds a predictive model of whether a learner completes a course. The data frame df has 60 rows and 6 columns: 5 features plus the target completed, where 1 means completed and 0 means not. A count plot of completed shows 27 zeros and 33 ones. The split uses test_size=0.25 and stratify=y.

Select all that apply: which statements are correct for this project?
X_train.shape is (45, 5) after dropping the target and splitting
Linear regression fits best here, since the target column holds numbers
The bars of 27 and 33 add up to 60 rows, which validates the count plot
A logistic regression model's coef_ would hold 5 values, one per feature

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An analytics lead at a telecom company reviews a churn model, where 1 means the customer left and 0 means they stayed. For 5 test customers, predict_proba(X_test) and y_test give these values:

Row	Class 0 probability	Class 1 probability	Actual (y_test)
1	0.62	0.38	0
2	0.20	0.80	1
3	0.55	0.45	1
4	0.10	0.90	1
5	0.70	0.30	0

Select all that apply: which statements about this model's output are true?
predict_proba(X_test)[:, 1] gives 0.62, 0.80, 0.55, 0.90 and 0.70
accuracy_score(y_test, y_pred) returns 0.8 for these 5 rows
Precision and recall are learned parameters, stored next to coef_
Row 3 is predicted as class 0, even though its actual value is 1

---
