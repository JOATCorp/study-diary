# Introduction to NumPy - Arrays and Operations - Subjective

- **Assignment ID:** `83724`
- **Lecture:** Academic Session 8 - Introduction to NumPy - Arrays and Operations
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a NumPy program that adds 18% GST to every price in a product price list.

You are a backend engineer building a billing feature for an online store. Prices are currently stored as a plain Python list. The finance team wants a fast way to compute GST-inclusive prices for every product at once, without writing a loop.

2. Approach:


Convert the given Python list of prices into a NumPy array.

Compute each GST-inclusive price in a single element-wise expression that adds 18% of each price to itself.

Store the result in a new array so the original price list stays unchanged.

Print the resulting array of GST-inclusive prices.


3. Expected Output:

Sample input:

prices = [200, 450, 1000, 75, 320]

Expected output for that input:

[236.  531. 1180.   88.5 377.6]

4. Starter Code:

import numpy as np

prices = [200, 450, 1000, 75, 320]

# TODO: convert prices into a NumPy array
price_arr = ...

# TODO: compute GST-inclusive prices in a single element-wise expression (18% GST)
gst_prices = ...

print(gst_prices)

Bonus (Optional):

Also compute and print, as a separate array, just the GST amount added to each price (18% of each price, without adding it back to the original). Not graded.

Submission Format:

Paste your complete answer (including code) into the text box on the platform, following the structure shown in the Starter Code above.
