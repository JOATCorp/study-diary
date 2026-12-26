# Unsupervised Learning - Clustering and Dimensionality Reduction - Objective

- **Assignment ID:** `86591`
- **Lecture:** Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst at a retail company receives a customer table with three columns: age, monthly_income and city_tier. No column marks any customer as premium, budget or high spending. The analyst wants a model to find groups of similar customers in this table.

Which type of machine learning problem is this?
Supervised learning, because the table is structured tabular data
Unsupervised learning, because the table has features but no target
Supervised learning, because every row describes a real, known customer
Unsupervised learning, because all the columns hold numeric values only

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer at an e-commerce company lists three upcoming tasks on unlabeled data:

Group shoppers who show similar buying behavior.

Discover which products are connected to which other products.

Cut a 60-feature table down to fewer features with little loss of information.

Which mapping of tasks to unsupervised problem types is correct?
1 Clustering, 2 Dimensionality reduction, 3 Association
1 Association, 2 Clustering, 3 Dimensionality reduction
1 Dimensionality reduction, 2 Association, 3 Clustering
1 Clustering, 2 Association, 3 Dimensionality reduction

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data scientist is tracing one round of K-means by hand. After the assignment step, one cluster holds three customers:

Customer	Income	Spending score
P1	30	20
P2	40	40
P3	50	60

Where does K-means place the updated centroid of this cluster?
At (40, 40), the mean of the points in the cluster
At (30, 20), the first point assigned to the cluster
At (50, 60), the point farthest from the other points
At (40, 60), the middle income with the top spending

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data scientist runs this code on X, which holds 200 rows of unlabeled customer features:

from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=4, random_state=42, n_init=10)
kmeans.fit(X)
print(sorted(set(kmeans.labels_)))

What does the last line print?
[1, 2, 3, 4], one label per cluster counted from one
[0, 1, 2], since labels stop one short of the cluster count
[0, 1, 2, 3], one label per cluster counted from zero
[0, 1, ..., 9], one label per initialization tried

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An ML engineer at a fintech company clusters transactions with KMeans. A fixed random_state already makes every run give the same result. The engineer now worries that a single random set of starting centroids could lead to a poor clustering.

Which change should the engineer make?
Raise n_clusters so more centroids cover the data
Change random_state to a single different seed
Drop random_state so every run starts differently
Set n_init=10 so ten starting sets are tried

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer writes these steps for a K-means walkthrough:

Fix K, the number of clusters.

Start with one random centroid per cluster.

Assign each point to its nearest centroid by distance.

Recalculate each centroid as the average of its points.

Repeat steps 1 to 4, choosing a new K in each round, until the clusters stabilize.

Which correction makes this walkthrough match the K-means algorithm?
Step 3 should assign each point to its farthest centroid
Step 5 should repeat only steps 3 and 4, keeping K fixed
Step 4 should keep every centroid where it first started
Step 2 should place all centroids at one shared point

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A data analyst at an education company prepares a student dataset with 120 columns. The columns include student_id, admission_number, date_of_birth and age, along with many activity metrics.

Which two statements correctly describe problems this high-dimensional data creates?
Keeping both age and date_of_birth adds redundant information
Adding more columns makes the data denser, so points sit closer
student_id adds nothing to the analysis, so it is irrelevant
More features lower computation, since each column holds less

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A product manager is reviewing four proposals from the analytics team and wants to check how each one uses the terms supervised and unsupervised.

Which statements are correct?
A sales table with no target column is supervised because it is tabular
A house table with a price column is labeled data used for prediction
Unsupervised learning applies when every row's output is already known
Grouping students with similar behavior, with no labels, is unsupervised

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data scientist runs PCA on a dataset with five features and gets five principal components:

Principal component	Fraction of variance
PC1	0.55
PC2	0.30
PC3	0.10
PC4	0.03
PC5	0.02

Which statements about choosing PCA components from this table are correct?
Keeping PC1 and PC2 retains 85% of the variance in the data
Keeping PC1 and PC2 loses 15% of variance and cuts dimensions by 40%
Keeping PC1, PC2 and PC3 retains 95% of the variance, losing 5%
Keeping PC1 to PC3 cuts the dimensions from five to three, a 40% drop

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A marketing analyst runs K-means with K = 4 on customer income and spending score. Higher values mean higher income or higher spending. The analyst lists the centroid of each cluster:

Cluster	Centroid income	Centroid spending score
0	85	20
1	25	80
2	30	25
3	80	85

Which conclusions can the analyst correctly draw?
Cluster 0 is the risky group, since its spending is high for its income
Cluster 1 is the least healthy group: high spending on a low income
Each centroid value is the mean of the points assigned to that cluster
The labels 0 to 3 give the business a ready strategy for every group

---
