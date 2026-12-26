# Linear Regression - Concepts and Hands-On - Subjective

- **Assignment ID:** `85381`
- **Lecture:** Academic Session 17 - Linear Regression - Concepts and Hands-On
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python program that finds which candidate line has the lowest sum of squared errors (SSE) on delivery data.

You are a data analyst at a food delivery company doing hands-on work on delivery time prediction. A teammate proposed three straight lines of the form y = mx + c. Here x is distance in km and y is delivery time in minutes. Your program must score each line and pick the best fit line.

2. Approach:

Store distance and delivery time as NumPy arrays, using the sample input below.

Write a function that computes the predicted values m * x + c for one candidate line.

Subtract predicted from actual, square each error, and add the squares to get SSE.

Compute SSE for every candidate and keep the line with the lowest SSE as the best fit.

Use the best line's m and c to predict the delivery time for a 6 km order.

Use only NumPy and plain Python. Do not use scikit-learn for this task.

3. Expected Output:

Sample input (distance in km and actual delivery time in minutes for six orders):

distance_km	delivery_min
2	18
4	27
5	30
7	39
8	44
10	52

Candidate lines as (m, c) pairs:

(4.0, 10.0)
(5.0, 3.0)
(3.5, 16.0)

Expected output for that input:

Line y = 4.0x + 10.0 -> SSE = 10.0
Line y = 5.0x + 3.0 -> SSE = 48.0
Line y = 3.5x + 16.0 -> SSE = 49.5
Best fit line: y = 4.0x + 10.0 (SSE = 10.0)
Predicted delivery time for 6 km: 34.0 minutes

4. Starter Code:

import numpy as np

# Sample input, already filled in for you.
distance_km = np.array([2, 4, 5, 7, 8, 10])
delivery_min = np.array([18, 27, 30, 39, 44, 52])
candidates = [(4.0, 10.0), (5.0, 3.0), (3.5, 16.0)]

def compute_sse(x, y, m, c):
    # TODO: predict with m * x + c, find the errors, square them, and return their sum as a float.
    return 0.0

def best_line(x, y, lines):
    # TODO: return (m, c, sse) for the line with the lowest SSE.
    return lines[0][0], lines[0][1], 0.0

if __name__ == "__main__":
    for m, c in candidates:
        print(f"Line y = {m}x + {c} -> SSE = {compute_sse(distance_km, delivery_min, m, c)}")
    m, c, sse = best_line(distance_km, delivery_min, candidates)
    print(f"Best fit line: y = {m}x + {c} (SSE = {sse})")
    print(f"Predicted delivery time for 6 km: {m * 6 + c} minutes")

Bonus (Optional):

Train a scikit-learn LinearRegression model on the same six orders, with X as a two-dimensional DataFrame. Print coef_[0] and intercept_, compute that line's SSE with your function, and compare it with the best candidate. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
