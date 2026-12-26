# Exploring a Real Dataset End-to-End - Objective

- **Assignment ID:** `85126`
- **Lecture:** Academic Session 14 - Exploring a Real Dataset End-to-End
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst ran df.sample(3) on a student DataFrame and shared the result with higher management. When the analyst reran the same notebook the next day, a different set of three rows came back, so the result could not be regenerated.

Which change makes the random pick repeatable on every rerun?
Sort the sampled rows with a sort call before showing the result
Pass a fixed number to the random_state parameter of df.sample()
Store the df.sample(3) result in a variable and reuse that variable
Call df.info() before sampling so that the row order stays fixed

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A QA engineer is checking a small DataFrame of student records before cleaning it:




































index	Student	Marks
0	S21	70
1	S22	64
2	S23	81
3	S21	70
4	S24	64

Which boolean Series does df.duplicated() return for these five rows?
True, False, False, True, False
False, False, False, True, True
True, False, False, False, False
False, False, False, True, False

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer has already imputed every numeric column of df with its median. One cell in the text column Student is still empty, and the fix must be permanent.

Which line correctly fills the missing student name?
df["Student"] = df["Student"].fillna("Unknown")
df["Student"] == df["Student"].fillna("Unknown")
df["Student"] = df["Student"].fillna(df["Student"].median())
df["Student"] = df["Student"].fillany("Unknown")

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A business analyst is testing an age filter on a small Series before applying it to the full DataFrame:

ages = pd.Series([16, 25, 100, 101, 15])
ages.between(16, 100)

What boolean values does this code return, in order?
False, True, False, False, False
True, True, False, False, False
True, True, True, False, False
True, True, True, True, False

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer runs df.drop_duplicates() in a notebook. The output shows no repeated rows, yet checking df afterwards still shows the duplicate row. The engineer needs to keep the de-duplicated data and leave the original df unchanged.

Which approach should the engineer choose?
Rerun it as df.drop_duplicates(inplace=False) so the change is saved
Store the result with df1 = df.drop_duplicates() and use df1 from then on
Write df2 = df, then call df2.drop_duplicates(inplace=True) on it
Wrap it as print(df.drop_duplicates()) so the de-duplicated rows show

---

## Question 6 (`MCQ`)

A data quality analyst loads a DataFrame df with 6 rows and 4 columns. Running df.isnull().sum() prints:

Student       1
Age           2
Marks         1
Attendance    1
dtype: int64

The analyst then runs df.isnull().values.mean() * 100 to report what share of the complete dataset is missing.

Rounded to 2 decimal places, what value does this expression return?
Section 01 - Exploring a Real Dataset End-to-End - Objective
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
A data analyst is writing a short checklist for a new teammate on how to detect missing values before any cleaning starts.

Which two statements belong in the checklist?
df.isnull() returns a DataFrame of booleans in which True marks a missing value
df.isnull().sum() returns one total count of missing values for the whole DataFrame
df.isnull().values.any() returns True if at least one value is missing anywhere
df.info() lists the number of missing values in each column under a null count

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A product analyst is standardizing a text-heavy student DataFrame. The Course column has values like "  data science  " with extra spaces, and the Branch column has codes like "cse" and "Ece", where every letter of a branch code has a meaning.

Which statements about this cleanup are correct?
.str.title() also removes the leading and trailing spaces around each value
.str.strip().str.title() turns "  data science  " into "Data Science"
Branch codes such as "cse" should be converted with .str.title() like names
A value stored with a stray trailing space can fail an exact-match search

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst receives this messy DataFrame df:























































index	Student	Age	Marks	Attendance
0	S01	19	72	88
1	S02	22	NaN	91
2	S03	150	64	79
3	S01	19	72	88
4	NaN	21	105	95
5	S05	NaN	58	120

The analyst cleans it in this order:


Remove duplicates with drop_duplicates().

Fill each missing numeric value with the median of its own column.

Fill the missing Student value with "Unknown".

Keep only rows where Age is between 16 and 100, and Marks and Attendance are each between 0 and 100, using a criteria mask to build cleaned_df.


Which of these outcomes are correct?
df.duplicated().sum() on the original DataFrame returns 1
The missing Age in row 5 is filled with 21.5 after de-duplication
The missing Marks in row 1 is filled with 72 after de-duplication
cleaned_df keeps exactly 2 rows once the criteria mask is applied

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A lead data engineer is reviewing a teammate's cleaning script and writes four review comments about how Pandas behaves.

Which review comments are accurate?
After df3 = df2.copy(), filling df3's columns leaves df2 exactly as it was
df3 = df2.dropna(inplace=True) stores the row-dropped DataFrame in df3
For a boolean Series [True, False, True, True], .mean() returns 0.75
Joining two .between() masks with the keyword and is the right way to combine them

---
