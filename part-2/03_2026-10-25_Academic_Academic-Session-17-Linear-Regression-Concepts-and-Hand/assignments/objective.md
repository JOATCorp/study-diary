# Linear Regression - Concepts and Hands-On - Objective

- **Assignment ID:** `85380`
- **Lecture:** Academic Session 17 - Linear Regression - Concepts and Hands-On
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data scientist writes the straight line equation y = mx + c on a whiteboard while explaining linear regression concepts to a product manager. The product manager points at the c term and asks what it is called.

Which description of c should the data scientist give?
The slope, also called the coefficient of the input
The dependent variable whose value is being predicted
The bias, also called the intercept of the line
The independent variable that acts as the input feature

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An analytics lead at a food delivery company is sorting four proposed machine learning projects. Each one uses labeled data. The lead wants to start with a problem that is regression rather than classification.

Which project is a regression problem?
Deciding whether an incoming email is spam or not spam
Assigning each support ticket to one of four categories
Predicting the delivery time in minutes for a food order
Labelling a product review as positive, neutral or negative

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A tutoring startup's data analyst has already found the relationship y = 15x + 10, where x is study hours and y is exam marks. A parent asks what score to expect for a student who studies for 3 hours.

What marks does the equation predict for 3 study hours?
55 marks
45 marks
75 marks
165 marks

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning intern loads a house dataset into a pandas DataFrame df and runs this code before training a model:

X = df[["sqft_area"]]
y = df["price"]

print(type(X))
print(type(y))

What types do the two print statements report?
X is a Series and y is a Series
X is a DataFrame and y is a DataFrame
X is a Series and y is a DataFrame
X is a DataFrame and y is a Series

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer at a property portal wants to predict house price from square-foot area with scikit-learn. The training code below runs into problems at the fit step.

X = df["sqft_area"]
y = df["price"]

model = LinearRegression()
model.fit(X, y)

Which change should the engineer make?
Change y to df[["price"]] so both inputs are 2D
Change X to df[["sqft_area"]] so it is a 2D DataFrame
Call model.predict(X, y) instead of model.fit(X, y)
Pass only X to fit, since the target is learned later

---

## Question 6 (`MCQ`)

A data scientist at an exam-prep company is checking how well one candidate line fits four students. The actual marks and the line's predicted marks are:

Student	Actual marks	Predicted marks
1	70	66
2	55	58
3	82	80
4	64	69

As a whole number, what is the sum of squared errors (SSE) for this line?
Section 01 - Linear Regression - Concepts and Hands-On - Objective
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
A business analyst runs df.describe() on a study-hours and marks DataFrame. The analyst then writes four notes about what the output rows mean. A senior data analyst reviews the notes before they go into a team wiki.

Which of these notes are correct?
count reports the number of non-missing values per column
std reports the gap between the max and min of each column
The 50% row holds the median, with half of the data below it
A 97 percentile means 97% of candidates scored above you

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
An energy analytics engineer plans to predict a household's electricity consumption. The inputs are temperature, square-unit area, the number of lights and the number of fans. The engineer will train a scikit-learn LinearRegression model on labeled history.

Which statements about this setup hold true?
Temperature is the target and electricity use is a feature
The equation needs one variable, with its own coefficient, per feature
Skip the scatter plot, since a linear model suits any data
After training, model.coef_ holds four values, one per feature

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data scientist at an edtech firm compares two candidate lines on three students. Study hours are x and marks are y.

Study hours (x)	Actual marks (y)
1	40
2	52
3	61

Line P: y = 10x + 30

Line Q: y = 12x + 27

The best fit line is judged by the sum of squared errors (SSE), where each residual is actual minus predicted.

Which conclusions does the arithmetic support?
Line P's sum of squared errors across the three students is 5
Line P is the better fit line because its SSE is the lower one
Line Q is the better fit line because its residuals add up to 0
Line Q's residual of −2 at x = 3 adds the same 4 to SSE as +2 would

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An ML engineer at a coaching institute trains a model with model.fit(X, y), where X holds one feature, study hours, and y holds marks. The engineer then prints the learned values:

model.coef_      -> [6.4]
model.intercept_ -> 21.2

Which statements about this trained model are correct?
It predicts 53.2 marks for a new student who studied 5 hours
It predicts 32.0 for 5 hours, since predict uses only the slope
coef_ is an array with one value per feature, so coef_[0] is m
Calling fit with X alone would have learned this same line

---
