# NumPy for Data Manipulation - Subjective

- **Assignment ID:** `84101`
- **Lecture:** Academic Session 9 - NumPy for Data Manipulation
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function using NumPy that prints a sales summary for one product column of a monthly sales array.

You are a data analyst at a retail chain doing daily data manipulation on sales figures. Each row of the array is a month and each column is a product. The report must keep working as new months are added, so it cannot depend on the array's current length.

2. Approach:


Extract the chosen product's column for all months in one step, with no loop.

Take the three most recent months from that column so the code works for any number of months.

Compute the total, average, lowest and highest value of the column with NumPy aggregation functions.

Print the five lines exactly as shown in the Expected Output.

Use NumPy only. Do not use loops.


3. Expected Output:

Sample input (6 months, columns are Product A, Product B, Product C):

sales = np.array([
    [210, 150, 320],
    [190, 165, 300],
    [230, 170, 310],
    [205, 180, 335],
    [240, 175, 345],
    [220, 180, 330],
])
product_summary(sales, 1)

Expected output for that input:

Product B last 3 months: [180 175 180]
Total: 1020
Average: 170.0
Lowest: 150
Highest: 180

4. Starter Code:

import numpy as np

# Sample input - already filled in for you.
sales = np.array([
    [210, 150, 320],
    [190, 165, 300],
    [230, 170, 310],
    [205, 180, 335],
    [240, 175, 345],
    [220, 180, 330],
])
PRODUCT_NAMES = ["Product A", "Product B", "Product C"]


def product_summary(sales, col):
    # TODO: extract the column for product `col` (all months)
    # TODO: take the three most recent months from that column
    # TODO: print the five summary lines using NumPy aggregation functions
    pass


if __name__ == "__main__":
    product_summary(sales, 1)

Bonus (Optional):

Extend the function so it also prints Products B and C side by side for the last three months, using one expression that combines negative slicing on rows and columns. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
