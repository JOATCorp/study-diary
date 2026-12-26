# Data Exploration with Pandas - Objective

- **Assignment ID:** `84744`
- **Lecture:** Academic Session 12 - Data Exploration with Pandas
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data analyst has just loaded a students DataFrame in pandas. Before filtering any rows, the analyst wants to confirm how many rows and how many columns the data has, in a single (rows, columns) pair.

Which check should the analyst run?
students.head(), which shows the first five rows
students.shape, which returns a (rows, columns) pair
students.columns, which lists every column name
students["Marks"] > 80, which returns a Boolean mask per row

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A reporting engineer writes students["Marks"] > 80 on its own line, before passing it into students[...]. A teammate asks what that comparison actually produces.

What does the comparison students["Marks"] > 80 produce?
A new DataFrame holding only rows with Marks above 80
A single True or False value for the entire Marks column
A list of the column names whose values exceed 80
One True or False value per row, which acts as a mask

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A placement coordinator needs every student who scored more than 70 marks and also has attendance above 90. The DataFrame is called students and has Marks and Attendance columns.

Which expression returns exactly those students?
students[(students["Marks"] > 70) & (students["Attendance"] > 90)]
students[(students["Marks"] > 70) and (students["Attendance"] > 90)]
students[(students["Marks"] > 70) | (students["Attendance"] > 90)]
students[students["Marks"] > 70 & students["Attendance"] > 90]

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A teaching assistant has a scores DataFrame with these rows:






























ID	Marks
S1	74
S2	75
S3	82
S4	90
S5	91

The assistant runs scores[scores["Marks"].between(75, 90)].

Which rows does this filter return?
1 row: only Marks of 82
2 rows: Marks 82 and 90
3 rows: Marks 75, 82 and 90
4 rows: Marks 75, 82, 90, 91

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A warehouse analyst has an orders DataFrame with a Quantity column. The analyst must keep only the orders whose quantity is exactly 2, 3 or 6. Orders with quantity 4 or 5 must not appear. The analyst wants to avoid writing a long chain of repeated OR conditions.

Which expression should the analyst use?
orders[orders["Quantity"].between(2, 6)]
orders[orders["Quantity"].isin([2, 3, 6])]
orders[orders["Quantity"] == [2, 3, 6]]
orders[orders["Quantity"].between(2, 3)]

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A frontend engineer is building a live search box over a products DataFrame. The Product column holds names such as "Wireless Mouse", "Wireless Keyboard" and "Laptop Stand". The engineer runs products[products["Product"].str.contains("wireless")] and gets an empty result.

Which change makes the search return the wireless products?
Switch to products["Product"] == "wireless" for a name match
Drop str and call .contains("wireless") on the column itself
Add na=False so that missing product names get skipped
Add case=False, since str.contains() is case sensitive

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer works with a students DataFrame whose Branch column contains only three values: CSE, IT and ECE. The task is to list every student except those from ECE.

Which two expressions return exactly the non-ECE students?
students[students["Branch"] != "ECE"]
students[students["Branch"] == "ECE"]
students[students["Branch"].isin(["CSE", "IT"])]
students[students["Branch"].isin(["CSE", "ECE"])]

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst is writing a code-review checklist for teammates who filter pandas DataFrames with several conditions before selecting columns.

Which statements belong on the checklist as correct rules?
Python's and keyword can join two conditions in the brackets if each one is in parentheses.
Each individual condition must be wrapped in its own parentheses when joined by & or |.
The | symbol keeps a row only when both of the joined conditions are True for it.
loc takes a row filter first and a column list second, with a comma in between.

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
An HR analyst has a staff DataFrame with these rows:
















































ID	Dept	Score	Hours
E1	Sales	68	6
E2	Ops	72	3
E3	Sales	85	8
E4	Tech	90	5
E5	Ops	59	7
E6	Tech	77	2

The analyst writes four predictions about what different filters return.

Which predictions are correct for this table?
staff[staff["Score"].between(72, 85)] returns 3 rows: E2, E3 and E6
staff[(staff["Dept"] == "Ops") & (staff["Hours"] > 5)] returns E2 and E5
staff[staff["Hours"].isin([2, 5, 8])] returns 3 rows: E3, E4 and E6
staff.loc[staff["Score"] > 80, ["ID", "Dept"]] returns 2 rows and 2 columns

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An e-commerce product manager reviews search logic on this products DataFrame:






























Product	Price
Desk Lamp	1200
LED Lamp Pro	2500
lamp shade	800
Floor Lamp	3100
Table Fan	1800

Which two claims about these filters hold?
products[products["Product"].str.contains("Lamp")] returns 4 rows, lamp shade included
products[products["Product"].str.contains("lamp", case=False)] returns 4 rows
products.loc[products["Price"].between(1200, 2500), ["Product"]] returns 3 rows
products[products["Product"] == "Lamp"] returns the 3 rows that contain Lamp

---
