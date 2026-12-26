# What is Data Science? Structured Data and Descriptive Statistics - Subjective

- **Assignment ID:** `83436`
- **Lecture:** Academic Session 6 - What is Data Science? Structured Data and Descriptive Statistics
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that uses NumPy to compute the mean and median of a list of numbers and flags a likely outlier.

You are a senior data analyst at an HR analytics firm. Your team reviews reported salaries and wants a quick check for outliers before trusting the average. A large gap between the mean and the median usually signals an outlier, since the mean is far more sensitive to extreme values than the median.

2. Approach:


Convert the input list of numbers into a NumPy array using np.array().

Use np.mean() and np.median() to compute the mean and the median of the array.

Compute the absolute difference between the mean and the median.

If that difference is greater than 20% of the mean, treat the dataset as likely containing an outlier.

Return a dictionary with the mean, the median, and a boolean flag likely_outlier.

Print the returned dictionary for the sample input below.


3. Expected Output:

Sample input:

salaries = [42000, 45000, 41000, 47000, 39000, 250000]

Expected output for that input:

{'mean': 77333.33, 'median': 43500.0, 'likely_outlier': True}

4. Starter Code:

import numpy as np

SAMPLE_SALARIES = [42000, 45000, 41000, 47000, 39000, 250000]

def check_outlier(numbers):
    arr = np.array(numbers)
    mean_val = np.mean(arr)
    median_val = np.median(arr)
    # TODO: compute the absolute difference between mean_val and median_val,
    # compare it to 20% of mean_val, and build the result dictionary described
    # in the Approach above.
    pass

if __name__ == "__main__":
    print(check_outlier(SAMPLE_SALARIES))

Bonus (Optional):

Extend check_outlier to also return the flagged outlier's value (the maximum value in the array) as "outlier_value", but only when likely_outlier is True.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
