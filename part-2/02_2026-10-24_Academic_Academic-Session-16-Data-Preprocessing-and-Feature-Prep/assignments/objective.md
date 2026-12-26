# Academic Session 16 - Data Preprocessing and Feature Preparation - Objective

- **Assignment ID:** `85346`
- **Lecture:** Academic Session 16 - Data Preprocessing and Feature Preparation
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst trains a model on a raw table full of empty cells and inconsistent formats. The predictions come out poor. During feature preparation, a senior analyst explains why data preprocessing comes first: the model can only be as good as the data it was given.

Which principle is the senior analyst describing?
Rescaling rule: larger values always carry more weight
Garbage in, garbage out: input quality decides output quality
Imputation rule: every row with a missing value must be dropped first
Tuple rule: the shape must be unpacked before any training

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An ML engineer is preparing features to predict whether a student passes an exam. The first two rows look like this:

student	attendance	study_hours	result
P	94	3	Pass
Q	88	2	Fail

The engineer notices that the model will unknowingly treat attendance as more important than study hours, even though nobody intended that.

Which data preprocessing problem, found during feature preparation, causes this behaviour?
Missing values in the attendance and study hours columns
Text categories in the result column that the model cannot read
Numerical columns that sit on very different ranges of values
Duplicate student records that repeat the same attendance value

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product analyst has a DataFrame df of subscribers with a plan column holding values such as Basic, Pro and Premium. The analyst wants the number of subscribers in every plan in one call, instead of writing a separate count for each plan.

Which line should the analyst use?
df['plan'].value_counts()
(df['plan'] == 'Basic').sum()
df['plan'].isnull().sum()
df['plan'].duplicated().sum()

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer loads a DataFrame df that has 9 rows and 5 columns, then runs:

rows, cols = df.shape
print(cols)

What does this code print?
9, the row count in rows
(9, 5), the full tuple from shape
45, the total number of cells
5, the column count in cols

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer has an orders DataFrame with some missing values. The engineer wants a backup version with the incomplete rows deleted, while orders itself must keep every row untouched.

Which code achieves this?
orders_bak = orders then orders_bak.dropna(inplace=True)
orders_bak = orders.copy() then orders_bak.dropna(inplace=True)
orders.dropna(inplace=True) then orders_bak = orders
orders_bak = orders.dropna() then orders.dropna(inplace=True)

---

## Question 6 (`MCQ`)

An HR analyst inspects an employees DataFrame with 8 rows. The bonus column has 3 missing values, and the analyst measures missing data with:

(df.isnull().sum() / len(df) * 100).round(2)

Rounded to 2 decimal places, what percentage of the bonus column is missing?
Section 01 - Data Preprocessing and Feature Preparation - Objective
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
A backend engineer finds repeated rows in a DataFrame df and wants the duplicates removed so that df itself no longer contains them.

Which lines make the change permanent on df?
df.drop_duplicates(inplace=True)
df.drop_duplicates() on its own
df = df.drop_duplicates()
print(df.duplicated().sum())

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A machine learning lead is reviewing a raw dataset with a junior team as part of data preprocessing and feature preparation. The team must agree on why each data problem needs fixing.

Which two statements about raw-data problems are correct?
Text labels like "Pass" and "Fail" must always be deleted before training
Some algorithms cannot work with missing data, so gaps must be handled
A model learns from column names that attendance matters more than hours
A numeric column storing the text "missing" has an incorrect data type

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst has a DataFrame df with one score column and 5 rows:

row	score
0	72
1	NaN
2	58
3	84
4	NaN

As a data preprocessing step, the analyst plans to replace the two missing scores with the column mean.

Which statements about this mean imputation are correct?
df['score'].mean() gives about 71.33, the value used for both gaps
The mean divides 214 by the 3 present values, not by all 5 rows
df.fillna(df.mean()) with no inplace permanently updates df
After filling, the column may show long decimals such as 71.333333

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A data scientist is doing feature preparation on a customer table, the last data preprocessing step before training. The tier column holds 8 values: Gold appears 5 times and Silver 3 times. The numeric columns are filled with a mean imputer:

imputer = SimpleImputer(strategy='mean')
filled_array = imputer.fit_transform(train_df)

The scientist also runs (df['tier'].value_counts(normalize=True) * 100).round(2).

Which of these claims hold for this workflow?
fit_transform returns a DataFrame that keeps the original column names
value_counts lists the Gold and Silver categories in a random order
The share line shows Gold at 62.5 on top, with Silver at 37.5 below
The fitted imputer can later fill new data with imputer.transform(...)

---
