# Introduction to Pandas - Data Frames and Series - Objective

- **Assignment ID:** `84112`
- **Lecture:** Academic Session 10 - Introduction to Pandas - Data Frames and Series
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`Multi-Select`)

Multi Select: Select all correct options
A training coordinator stores six trainees in a DataFrame named trainees. There are no missing values.
















































name	age	score	attendance
Trainee A	22	74	91
Trainee B	25	81	85
Trainee C	23	66	78
Trainee D	24	90	95
Trainee E	26	58	70
Trainee F	22	87	88

The coordinator runs trainees.describe().

Which statements about the output are correct?
The count row shows 6 for each of age, score and attendance
The std row shows the gap between each column's min and max
The 50% row shows the average value of each numeric column
The name column is left out, as mean suits only numeric data

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst at an ed-tech company has a table of student records. Each row holds an integer roll number, a text name, a text branch and a decimal attendance figure. The analyst wants one Python structure that keeps every column in its own data type.

Which structure fits this table, and why?
A NumPy array, because it stores rows and columns of mixed types natively
A DataFrame, because a NumPy array forces every element into one data type
A Series, because it holds several columns of different types side by side
A plain Python list of lists, because Pandas tables cannot hold text columns

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A customer-success analyst loads a file into a DataFrame named users and runs users.info(). Part of the output reads:

RangeIndex: 12 entries, 0 to 11
Data columns (total 4 columns):
 #   Column    Non-Null Count  Dtype
---  ------    --------------  -----
 0   user_id   12 non-null     int64
 1   email     9 non-null      object
 2   plan      12 non-null     object
 3   spend     12 non-null     float64

Which two statements are correct for this DataFrame?
`users.shape()` called with brackets returns `(12, 4)`
The email column is missing 3 of its 12 values
`users.head()` with no argument shows the first five rows
`users.tail()` with no argument shows the last ten rows

---

## Question 4 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer writes a small CSV file from Python and loads it back.

import pandas as pd

data = """order_id,city,amount,is_paid
501,Pune,1200.5,True
502,Delhi,860.0,False
503,Goa,450.25,True
504,Agra,999.0,True
"""

with open("orders.csv", "w") as file:
    file.write(data)

orders = pd.read_csv("orders.csv")

Which statements about this code and the orders DataFrame are true?
`orders.shape` returns `(5, 4)`, since the header line counts as a row
`file.close()` must follow the with block, or the file stays open
`orders.dtypes` lists city as object and is_paid as bool
`orders.columns.tolist()` gives the four column names as a Python list

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A marketing data analyst has a DataFrame named leads with 8 rows and the default row labels 0 to 7. To see the two most recent leads, the analyst writes leads.loc[-2:], just as with NumPy negative indexing.

What outcome should the analyst expect?
The last two rows, because loc accepts negative positions exactly like NumPy
Not the last two rows, because loc reads -2 as a label and no row has it
An error, because loc accepts only single labels and never slices of labels
The last two columns, because a slice inside loc always targets columns

---

## Question 6 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst at a coaching institute builds a DataFrame named scores with a text column candidate and a numeric column score. The five scores are 61, 72, 80, 93 and 99, with no missing values. The analyst compares single-column aggregations with the output of scores.describe().

Which statements hold for this data?
`scores["score"].mean()` returns 81.0, since 405 / 5 = 81.0
`scores["score"].median()` returns 80.0, matching the 50% row
The 25% row gives the value above which 25% of the scores lie
The count row of `scores.describe()` shows 5 for score

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer builds a DataFrame from a dictionary to test a report.

import pandas as pd

data = {
    "ticket_id": [1, 2, 3, 4, 5, 6],
    "team": ["Ops", "Dev", "Ops", "QA", "Dev", "QA"],
    "priority": ["High", "Low", "Low", "High", "Low", "High"],
    "hours": [4.5, 2.0, 1.5, 6.0, 3.0, 2.5]
}

tickets = pd.DataFrame(data)
print(tickets.shape)

What does the last line print?
`(4, 6)`
`(7, 4)`
`(6, 5)`
`(6, 4)`

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A pricing analyst has a DataFrame named sales with default row labels and the columns product, region, price and units. The analyst wants every row, but only the product and price columns, using label-based selection.

Which expression should the analyst choose?
`sales.loc[["product", "price"]]`
`sales[:, ["product", "price"]]`
`sales.loc[:, ["product", "price"]]`
`sales.loc[1:, ["product", "price"]]`

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product analyst has a DataFrame named orders with the columns order_id, city and amount. The analyst runs orders["amount"] to look at just the amounts.

What kind of object does this single-column selection return?
A DataFrame with one column, since every selection keeps two dimensions
A NumPy array, since Pandas converts a column into one data type
A Series, the one-dimensional structure that DataFrames are built from
A Python list of the values, like the result of calling tolist() on it

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An HR data analyst has a DataFrame named students with the columns name, age, marks and attendance. The analyst needs one DataFrame that shows only name and attendance, in that order.

Which expression should the analyst write?
`students[["name", "attendance"]]`
`students["name", "attendance"]`
`students[:, ["name", "attendance"]]`
`students.loc["name", "attendance"]`

---
