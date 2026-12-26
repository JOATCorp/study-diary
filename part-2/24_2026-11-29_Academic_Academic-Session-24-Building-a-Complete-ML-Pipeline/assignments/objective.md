# Building a Complete ML Pipeline - Objective

- **Assignment ID:** `87011`
- **Lecture:** Academic Session 24 - Building a Complete ML Pipeline
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A bank has lent money to many customers, and defaults are common. A data scientist receives a labelled dataset of past customers, where each row records whether that customer repaid or did not repay. The bank wants a system that predicts this outcome for a new applicant.

Which problem type should the data scientist frame this as?
Unsupervised learning, because the model must discover repayment groups
Supervised binary classification, because labels have two outcomes
Supervised regression, because the model outputs a repayment amount
Multi-class classification, because many customers have defaulted

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst one-hot encodes a Branch column with pd.get_dummies(df, columns=['Branch'], dtype=int). The column holds five rows:

Row	Branch
0	ECE
1	IT
2	IT
3	CSE
4	ECE

Which values, from row 0 to row 4, appear in the new Branch_IT column?
1, 0, 0, 0, 1
0, 0, 0, 1, 0
0, 1, 1, 0, 1
0, 1, 1, 0, 0

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst runs df.isnull().sum() on a six-row dataset. The data has no outliers, and the three gaps sit in three different rows:

Row	Age	StudyHours	Score
0	21	4	68
1	NaN	6	74
2	23	5	71
3	22	NaN	65
4	24	7	NaN
5	20	3	60

Which way of handling the missing values should the analyst choose?
Fill each gap with its column mean using fillna(), keeping all six rows
Drop every row with a gap using dropna(), since three rows remain clean
Fill each gap with 0 using fillna(), since zero means the value is absent
Drop the three columns that contain gaps, since rows must stay complete

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An HR data analyst has experience (years) and salary (rupees) on very different scales. The analyst runs:

from sklearn.preprocessing import StandardScaler

data = [[2, 300000], [5, 650000], [9, 1200000], [14, 1800000]]
scaler = StandardScaler()
new_values = scaler.fit_transform(data)

Which description of new_values is correct?
A DataFrame of shape (4, 2) whose column means are about 0
A NumPy array of shape (2, 4) whose column means are about 0
A NumPy array of shape (4, 2) whose column means are about 0
A NumPy array of shape (4, 2) whose column means are about 1

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer is building one complete, reusable object that scales the features and then trains a logistic regression model. Pipeline, StandardScaler and LogisticRegression are already imported from the right modules.

Which line builds the pipeline correctly?
Pipeline([('scaler', StandardScaler), ('model', LogisticRegression)])
Pipeline([('scaler', StandardScaler()), ('model', LogisticRegression())])
Pipeline([(StandardScaler(), 'scaler'), (LogisticRegression(), 'model')])
Pipeline({'scaler': StandardScaler(), 'model': LogisticRegression()})

---

## Question 6 (`MCQ`)

A credit-risk analyst tests a loan-default model and gets these confusion-matrix counts on the test set:

Count	Value
True positives (TP)	42
True negatives (TN)	38
False positives (FP)	14
False negatives (FN)	6

Rounded to 2 decimal places, what is the model's precision?
Section 01 - Building a Complete ML Pipeline - Objective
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
An ML engineer keeps a notebook where missing values are filled with fillna(), Branch is encoded with get_dummies() and the features are rescaled with StandardScaler, each in its own cell. Every week a fresh batch of applicant data arrives and needs the same treatment before the model can score it.

Which statements describe genuine problems with this setup?
Each step stores its own result, so many preprocessing objects must be managed
Running steps separately stops one-hot encoding from working on text columns
The same preprocessing must be run again on the test data and on new data
Running steps separately makes StandardScaler change the shape of its output

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A backend engineer copies this script into a service, and it fails before training starts:

from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import LogisticRegression

pipeline = Pipeline([
    ('scaler', StandardScaler),
    ('model', LogisticRegression())
])

Which changes would fix the errors in this script?
Rename the step 'model' to 'estimator', the name Pipeline requires
Import LogisticRegression from sklearn.linear_model instead
Replace the pipeline with separate fit_transform() calls per step
Pass StandardScaler() with parentheses so the step holds an object

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data scientist at a telecom company has 400 customer records and a pipeline that scales the features and then fits a logistic regression model. The script is:

from sklearn.model_selection import train_test_split
from sklearn.metrics import precision_score

X = df[['Tenure', 'MonthlySpend', 'SupportCalls']]
y = df['Churned']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=7
)

pipeline.fit(X_train, y_train)
y_pred = pipeline.predict(X_test)
precision = precision_score(y_test, y_pred)

Which conclusions about this script are correct?
X_test holds 120 rows and X_train holds 280 rows of the 400 records
Keeping random_state=7 fixed makes the split repeat exactly on every rerun
Reporting recall instead requires computing TP and FN by hand from y_pred
precision_score receives the true labels first, then the predicted labels

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An analytics lead at a retail chain plans two models and writes down their targets:

Task	What the model predicts	Example target values
Task 1	Next month's revenue per store	412500, 389000, 455750
Task 2	Whether a customer will churn	Yes, No

The lead also plans on building a complete scikit-learn pipeline that wraps preprocessing and training for each task.

Which statements should the lead accept as correct?
Task 1 predicts a number, so MAE, MSE and RMSE are suitable metrics for it
Data collection for both tasks should run as the first step inside Pipeline
Task 2 has two outcomes, so precision, recall and F1 score can evaluate it
Logistic regression suits Task 1 because its target is a numeric rupee value

---
