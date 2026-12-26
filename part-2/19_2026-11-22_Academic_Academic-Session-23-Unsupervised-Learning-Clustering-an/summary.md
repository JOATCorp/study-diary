# 19. Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction

- **Session ID:** `177049`
- **Date & Time:** 22 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-22`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1xM7p2va197BWGUrAgA69716Vvm1jq0nJ?usp=sharing

---

## Official LMS AI Summary

### ### Overview of Unsupervised Learning

This lecture provides an introduction to unsupervised learning, contrasting it with supervised learning, and explores two major techniques: K-means clustering and Principal Component Analysis (PCA).

---

## Supervised vs. Unsupervised Learning

**Supervised Learning:**
- Works with **labeled data** (features + target variable)
- Used for **classification** and **regression** problems
- Output/target is known in advance
- Primary goal: **prediction**

**Unsupervised Learning:**
- Works with **unlabeled data** (features only, no target)
- Output/target is unknown
- Primary goal: **pattern recognition**
- Types of problems: clustering, association, and dimensionality reduction

---

## Understanding Unsupervised Learning

Unsupervised learning is a machine learning problem where you work with unlabeled data and must discover patterns, similarities, and relationships without predefined labels. The algorithm identifies similarity and organizes observations into different groups based on inherent patterns in the data.

**Example:** Given customer data with monthly income and spending patterns (without labels indicating "high earner" or "low earner"), the algorithm can automatically identify and group customers with similar characteristics.

---

## Types of Unsupervised Learning Problems

**1. Clustering**
- Groups similar items or observations together
- Major use case: Customer segmentation
- Enables businesses to apply different strategies to different customer groups to attract customers and reduce churn

**2. Association**
- Discovers relationships and connections between different items
- Identifies patterns in how items relate to one another

**3. Dimensionality Reduction**
- Reduces the number of features in a dataset
- Removes redundant and irrelevant features
- In machine learning context, dimensions refer to the number of features

---

## K-Means Clustering

**Definition:** An unsupervised learning algorithm that divides data points into K clusters, where K is the number of clusters specified by the user.

**Key Concept - Centroid:** The center point of a cluster, typically calculated as the mean of all data points in that cluster.

### K-Means Algorithm Steps:

1. **Fix K:** Decide the number of clusters you want (e.g., K=3 means three clusters)

2. **Initialize Centroids:** Start with random centroid positions (one centroid per cluster)

3. **Assign Points to Nearest Centroid:** 
   - Calculate the distance of each data point from every centroid
   - Assign each point to its closest centroid
   - This is the most critical step in the algorithm

4. **Recalculate Centroids:** 
   - Compute the new mean of all data points assigned to each cluster
   - Centroids may move to new positions based on newly added points

5. **Repeat:** 
   - Continue steps 3 and 4 until centroids stabilize (no significant changes)
   - Algorithm converges when cluster assignments stop changing

### Implementation in Python:

```python
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)
kmeans.fit(X)
labels = kmeans.labels_
```

**Parameters:**
- `n_clusters`: Number of clusters (the value of K)
- `random_state`: Ensures reproducibility of results
- `n_init`: Number of different initial centroid initializations to try (default: 10); the algorithm tests multiple random initializations and selects the best result

**Output:** Labels indicating which cluster (0, 1, 2, etc.) each data point belongs to

---

## Real-World Application: Customer Segmentation

Using the clustering example with income and spending data:
- **Red Cluster:** High income, high spending (premium customers)
- **Green Cluster:** Mid income, mid spending (regular customers)
- **Yellow Cluster:** Low income, high spending (at-risk customers)
- **Blue Cluster:** Low income, low spending (budget customers)

This segmentation allows businesses to develop targeted marketing strategies and customer retention approaches for each group.

---

## Dimensionality Reduction and PCA

**Problems with High-Dimensional Data:**
- **Difficult to visualize:** Humans can effectively understand up to 3 dimensions; beyond that, visualization becomes challenging
- **High computational complexity:** More features require significantly more computational resources
- **Redundant information:** Multiple features may represent the same information (e.g., age and date of birth)
- **Irrelevant features:** Some features contribute nothing to the analysis (e.g., student ID number)
- **Curse of Dimensionality:** As dimensions increase, data becomes increasingly sparse, making patterns harder to identify

**Principal Component Analysis (PCA):** A dimensionality reduction technique that transforms the original features into a new set of features called principal components.

### PCA Concept:

PCA selects principal components that capture the highest variance in the data. The goal is to retain maximum information while reducing the number of features.

**Example:**
- Original data: 5 principal components
  - PCA1: captures 70% variance
  - PCA2: captures 25% variance
  - PCA3: captures 3% variance
  - PCA4: captures 2% variance

- **Dimensionality reduction to 2 features:**
  - Select PCA1 and PCA2
  - Total variance captured: 95%
  - Dimensionality reduction: 50% (from 4 to 2 features)
  - Information loss: Only 5%

**Result:** By reducing dimensions by half, only 5% of information is lost—a worthwhile trade-off in many applications.

---

## Key Takeaways

- Unsupervised learning discovers patterns in unlabeled data without predefined outcomes
- K-means clustering automatically groups similar data points into K clusters through iterative centroid calculation and point assignment
- Principal Component Analysis reduces data complexity while retaining maximum variance, enabling better visualization and reduced computational requirements
- Both techniques are valuable for exploratory data analysis and feature engineering in machine learning projects
