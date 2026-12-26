# Introduction to Pandas - Data Frames and Series (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Introduction to Pandas - DataFrames and Series



What You'll Learn

In this pre-read, you'll discover:


What a Pandas DataFrame actually is, and how it differs from the plain NumPy arrays you've been using

What a Series is, and how it relates to a single column of a DataFrame

How to load a real CSV file straight into a DataFrame with one line of code

The four quick checks — shape, columns, data types, and a preview of the first rows — that tell you whether a dataset is trustworthy before you do anything else with it



Detailed Explanation

What Pandas Is — DataFrames as Labeled Tables

Every array you've built so far has been a grid of numbers with no names attached — you had to remember that "row 0" meant Aisha. A Pandas DataFrame is a two-dimensional, labeled table where every column has a name and every row has an index, which is exactly how a spreadsheet or a database table organizes data.

NumPy array:                  Pandas DataFrame:

[[8200, 7600, 9100],          index   name    mon   tue   wed
 [5400, 6100, 5900]]          0       Aisha   8200  7600  9100
                               1       Ben     5400  6100  5900

"row 0, column 1" = 7600      df.loc[0, "tue"] = 7600

A useful analogy: a NumPy array is like a grid of seats with no labels — you find a seat by counting rows and columns. A DataFrame is the same grid, but every row and column now has a name printed on it, so you can find "Aisha's Tuesday reading" by name instead of by counting.


Key mental model: Under the hood, a DataFrame's numeric data is still stored in NumPy arrays — Pandas adds labels, mixed data types across columns, and a large library of convenience functions on top of what you already know.



Series — A Single Labeled Column

Once you understand a DataFrame as a table, the natural next question is: what is one column of it, on its own? A Series is a single labeled, one-dimensional column of data — pulling one column out of a DataFrame always returns a Series, not a plain list or array.

df["mon"]   ->  a Series:

0     8200
1     5400
2    11200
3     4200
Name: mon, dtype: int64


Forward connection: A DataFrame is really just several Series lined up side by side, sharing the same row index — that relationship is why so many Series operations (like .mean() or .sum()) also work directly on a whole DataFrame.



Loading Data — From CSV to DataFrame

Real data almost never starts as Python code — it starts as a file. pd.read_csv() reads a CSV file directly into a DataFrame, automatically detecting column names from the file's header row. This single function call is how nearly every Pandas analysis begins.

name,mon,tue,wed,thu,fri
Aisha,8200,7600,9100,6400,10200
Ben,5400,6100,5900,7200,6300
     |
     v   pd.read_csv(...)
     |
DataFrame with columns: name, mon, tue, wed, thu, fri


Watch out: pd.read_csv() guesses each column's data type from its contents — a column of numbers stored as text (like "8,200" with a comma) can silently load as text instead of a number, which is exactly the kind of thing the next check catches.



Inspecting a DataFrame — Shape, Columns, Dtypes, and Head

Loading a file is only step one — before trusting a dataset, you inspect it. .shape reports (rows, columns) as a tuple, .columns lists every column name, .dtypes reports each column's data type, and .head() previews the first few rows — together, these four checks are the standard first move on any new DataFrame.

df.shape     -> (4, 6)                          how big is this?
df.columns   -> ['name','mon','tue','wed',...]  what's actually in it?
df.dtypes    -> name: object/str, mon: int64...  is each column the right type?
df.head(2)   -> first 2 rows                     does it look like I expect?


Common misconception: "The file loaded without an error" does not mean the data is correct — a file can load successfully while still having the wrong number of columns, a numeric column stored as text, or rows that shifted out of alignment. The four checks above are what actually confirm the data is usable.



Bringing It Together — From Raw CSV to a Trustworthy First Look

Every idea in this session connects at exactly this point: you load a raw CSV with pd.read_csv(), pull the whole thing in as a DataFrame, and immediately run the four inspection checks before doing anything else with it. If .shape shows the wrong row count, or .dtypes shows a numeric column stored as text, you catch the problem in the first thirty seconds instead of discovering it three analysis steps later when a calculation quietly produces nonsense.

Raw CSV file
     |
     v  pd.read_csv()
DataFrame
     |
     v  .shape / .columns / .dtypes / .head()
Confirmed: this dataset is what I think it is
     |
     v  (next session)
Clean it, then analyse it


Habit worth building: Make .shape, .columns, .dtypes, and .head() the first four lines you run on any DataFrame you didn't build yourself — before a single filter, sum, or chart.



Practice Exercises

1. Pattern Recognition — DataFrame, Series, or Neither?

For each, name whether the result is a DataFrame, a Series, or a plain Python value:

A. df["mon"]
B. df[["mon", "tue"]] (two column names in a list)
C. df.shape
D. pd.read_csv("data.csv")


2. Spot The Error — The Dtype That Wasn't a Number

A student loads a CSV where the revenue column contains values like "1,200" and "3,400" (with commas). After loading, df["revenue"].mean() raises an error instead of returning a number.

Explain what .dtypes would show for that column, why the comma causes this, and what should happen to the column before averaging it.


3. Real-Life Application — First Look at an Unfamiliar Dataset

A colleague emails you a CSV of "last quarter's sales" you've never seen before. Write, in order, the exact sequence of Pandas checks you'd run in your first thirty seconds with this file, and state what a "red flag" result would look like for each one.


4. Concept Detective — Why a Single Column Isn't Just a List

df["mon"] returns a Series, not a plain Python list, even though both can hold the same numbers. Explain one concrete thing a Series can do (related to its index or its dtype) that a plain Python list cannot.


5. Planning Ahead — A Data-Trust Checklist

Build a short checklist (4-5 questions) you'd run through before trusting any newly-loaded DataFrame enough to start analysing it — covering row/column counts, data types, and what a quick preview should confirm.
