# Introduction to NumPy - Arrays and Operations (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Introduction to NumPy - Arrays and Operations



What You'll Learn

In this pre-read, you'll discover:


Why data scientists reach for NumPy instead of plain Python lists the moment numbers are involved

How to build both 1D and 2D NumPy arrays in Google Colab — and why 2D arrays are secretly rows and columns in disguise

How to do math on an entire array in one line, instead of writing a loop that visits every value one at a time

How to ask an array a yes/no question — like "which readings are above 50?" — and get exactly the matching values back

Why this exact filtering pattern is the same one Pandas uses, so today's work quietly prepares you for next week's tool



Detailed Explanation

Why NumPy? From Plain Lists to Number-Crunching Arrays

Every list you've built so far in this course has been a general-purpose Python list — flexible, but not built specifically for numeric work. The moment you want to do math across many numbers at once, plain lists start to show their limits: [1, 2, 3] + [4, 5, 6] doesn't add the numbers together, it just glues the two lists end to end into [1, 2, 3, 4, 5, 6].

NumPy is a Python library built specifically for fast, whole-array numeric computation, using its own specialized array type (called an ndarray) instead of Python's general-purpose list. A useful analogy: doing math with a plain list is like paying a stack of bills one at a time by hand; NumPy is like running the entire stack through one processing machine that handles them all simultaneously.

Plain Python list           NumPy array
------------------          ------------------
[1, 2, 3] + [4, 5, 6]        [1, 2, 3] + [4, 5, 6]
→ [1, 2, 3, 4, 5, 6]         → [5, 7, 9]
  (glued together)             (added element by element)


Key mental model: NumPy doesn't just store numbers differently from a list — it computes on all of them simultaneously. That's both faster on large data and lets you write one line of math instead of a loop.



Creating Arrays — 1D and 2D NumPy Arrays in Colab

A NumPy array is built from a Python list (or a list of lists) using np.array(...). A single flat list becomes a 1D array — one row of values. A list of lists becomes a 2D array — rows and columns, just like a small spreadsheet.

import numpy as np

scores = np.array([85, 92, 78, 90])          # 1D array
print(scores.shape)                          # (4,)

gradebook = np.array([[85, 92], [78, 90]])   # 2D array: 2 rows, 2 columns
print(gradebook.shape)                       # (2, 2)

The .shape of an array tells you exactly how it's organized — a single number for a 1D array's length, or a (rows, columns) pair for a 2D array.


Forward connection: A 2D array's "rows and columns" shape is exactly what a Pandas DataFrame looks like, and exactly what a database table looks like too — you're quietly learning that shape today, ahead of both.



Vectorized Operations — Doing Math on a Whole Array at Once

Once your numbers live in a NumPy array, ordinary arithmetic operators (+, -, *, /) apply to every element at once — this is called a vectorized operation, and it replaces a loop you would otherwise have to write by hand.

prices = np.array([100, 250, 400])
discounted = prices * 0.9     # 10% off, applied to all three at once

print(discounted)

[ 90. 225. 360.]

Without NumPy, getting this same result over a plain list would require writing a for loop that visits each price individually and multiplies it — one line of NumPy code replaces several lines of manual looping, and runs faster because NumPy does the repetition internally, in optimized code, rather than in the slower Python loop layer.


Habit worth building: Any time you catch yourself about to write a loop that does the same simple math to every item in a numeric list, pause and ask whether a NumPy array could do it in one line instead.



Boolean Indexing — Asking an Array a Yes/No Question

Beyond arithmetic, NumPy lets you filter an array using a condition directly inside the square brackets — this is called boolean indexing. Writing array > 50 doesn't error or return one value; it returns a same-sized array of True/False values, one per element, which you can then use to pull out only the matching originals.

sensor_readings = np.array([42, 61, 38, 75, 50, 88])

above_50 = sensor_readings[sensor_readings > 50]
print(above_50)

[61 75 88]

Read sensor_readings > 50 on its own first — it produces [False True False True False True] — and then sensor_readings[...] uses that True/False pattern to keep only the positions marked True.


Forward connection: This exact pattern — a condition written directly inside brackets — is literally how Pandas filters rows of a dataset. If boolean indexing feels natural here, filtering rows in Pandas next week will feel like nothing new, just applied to a table instead of a single array.



Bringing It Together — Whole-Array Thinking as the Foundation of Everything Ahead

Every idea in this session — skipping plain lists for numeric work, building 1D and 2D arrays, doing arithmetic across a whole array at once, and filtering with a condition in brackets — is really one underlying shift: moving from "process one value at a time" to "operate on the entire collection at once."

Plain list, one value at a time   →   NumPy array, whole collection at once
------------------------------       --------------------------------------
for loop to add to each item          array + number (vectorized)
for loop to check each item           array[array > threshold] (boolean indexing)
one row of values                     1D or 2D shape, ready for tables

This mental shift doesn't stop today — the very next session takes these same arrays further into reshaping and aggregating data, and everything from Pandas to the machine learning models later in this program is built on exactly this "operate on the whole collection" habit of mind.


Watch out: It's tempting to keep reaching for a familiar for loop out of habit even after learning NumPy — but a loop over a NumPy array throws away the speed and one-line clarity that's the entire point of using NumPy in the first place.



Practice Exercises

1. Pattern Recognition — List, Array, or Neither?

For each scenario below, say whether it's a natural fit for a NumPy array operation, and why:

A. Adding 5 bonus points to every score in a class of 30 students
B. Storing one student's name, age, and city together
C. Doubling the price of every item in a 1,000-item shopping cart
D. Storing a single true/false flag for whether a form was submitted


2. Spot The Error — The "+" That Didn't Add

A student writes list1 + list2 expecting the two lists' numbers to be added together element by element, but instead gets one long list with all the original numbers glued together.

Explain what actually happened, and rewrite the code using NumPy so the numbers are genuinely added together.


3. Real-Life Application — Filtering Real Sensor Data

You have ten temperature readings from a sensor: [18, 22, 35, 41, 19, 28, 44, 30, 25, 38]. Write the NumPy boolean indexing expression that returns only the readings above 30, and state what the result would be.


4. Concept Detective — Why Mismatched Array Sizes Break, Instead of Just Working Oddly

Adding a 3-element NumPy array to a 5-element NumPy array raises an error, rather than silently producing some combined result the way list1 + list2 silently concatenates two lists of any size. Explain why NumPy enforces this, and why that's actually a safety feature rather than an inconvenience.


5. Planning Ahead — When To Reach for NumPy Instead of a Plain List

Build a short checklist (4–5 questions) you'd ask yourself to decide whether a given data task should use a NumPy array instead of a plain Python list — consider whether the data is numeric, whether you need to do math across many values at once, whether performance on large data matters, and whether you'll need to filter by a condition.
