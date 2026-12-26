# Unsupervised Learning - Clustering and Dimensionality Reduction - Subjective

- **Assignment ID:** `86592`
- **Lecture:** Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that uses K-means to split customers into groups and returns the customer IDs in each group.

You are a data analyst at a retail chain. The company holds income and spending scores for its customers but no segment labels. The marketing team wants the groups so it can plan a different strategy for each one.

2. Approach:

Use KMeans from sklearn.cluster and plain Python for everything else.

Build the feature list from the income and spending columns only, leaving out the customer ID.

Create the model with n_clusters=k, random_state=42 and n_init=10, then train it with fit.

Read the cluster of each customer from the labels_ attribute.

Collect the customer IDs that share a label into one group.

Sort the IDs inside each group, then sort the groups, and return them as a list of lists.

3. Expected Output:

Sample input (customer ID, monthly income, spending score):

C01, 20, 80
C02, 92, 88
C03, 23, 14
C04, 24, 85
C05, 96, 91
C06, 21, 12
C07, 26, 78
C08, 98, 84
C09, 25, 18

Expected output for that input with k = 3:

['C01', 'C04', 'C07']
['C02', 'C05', 'C08']
['C03', 'C06', 'C09']

4. Starter Code:

from sklearn.cluster import KMeans

# Reference data - already filled in for you.
CUSTOMERS = [
    ("C01", 20, 80),
    ("C02", 92, 88),
    ("C03", 23, 14),
    ("C04", 24, 85),
    ("C05", 96, 91),
    ("C06", 21, 12),
    ("C07", 26, 78),
    ("C08", 98, 84),
    ("C09", 25, 18),
]

def segment_customers(rows, k):
    # TODO: build the features, fit KMeans, group the IDs by label
    # and return the sorted groups.
    groups = []
    return groups

if __name__ == "__main__":
    for group in segment_customers(CUSTOMERS, 3):
        print(group)

Bonus (Optional):

For each group, compute the average income and average spending score by hand. Then name the group by its position, such as "low income, high spending", and flag which group is the risky one.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
