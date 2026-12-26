# 20. Tutorial Session - 14

- **Session ID:** `177048`
- **Date & Time:** 24 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-24`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1E4Fb6a2W7vByiObiDbYehFE0Qb1nzaf1?usp=sharing

---

## Official LMS AI Summary

### ### Introduction to Unsupervised Machine Learning and K-Means Clustering

This lecture provides an overview of unsupervised machine learning, clustering concepts, and the K-means algorithm, along with a practical hands-on implementation using a cricket player dataset.

## Unsupervised Machine Learning Overview

- **Definition**: Unsupervised machine learning involves working with unlabeled data to discover patterns and group similar data together based on their characteristics and behavior.
- **Key Concept**: Unlike supervised learning, there are no predefined labels; instead, the algorithm identifies inherent structures within the data.

## Clustering Fundamentals

- **Clustering Definition**: The process of grouping similar data points together based on their patterns and behaviors.
- **Purpose**: Each data point is evaluated to determine which group or cluster it belongs to based on similarity metrics.
- **Application Example**: The session uses a cricket dataset to group players based on their batting records and performance metrics.

## K-Means Algorithm: Step-by-Step Process

The K-means clustering algorithm follows a systematic five-step approach:

1. **Choose the Number of Clusters (K)**: Decide how many groups you want to partition the data into (e.g., 2, 3, or 4 clusters).

2. **Initialize Random Centroids**: Randomly select K initial centroids that serve as the center points for each cluster.

3. **Calculate Distance**: Compute the distance between each data point and every centroid to determine proximity. This helps identify which cluster each point is nearest to.

4. **Assign Data Points to Clusters**: Based on the calculated distances, assign each data point to its nearest cluster (the one with the minimum distance).

5. **Update Centroids**: Calculate the mean of all data points within each cluster and update the centroid positions accordingly.

- **Iterative Process**: Steps 3-5 are repeated until centroids stabilize and no significant changes occur between iterations.

## Data Preparation and Cleaning

Before applying K-means clustering, the following data quality checks were performed:

- **Null Values Check**: Verified that the dataset contained no missing values using `df.is_null().sum()`.
- **Duplicate Records Check**: Confirmed no duplicate rows existed using `df.duplicated().sum()`.
- **Data Type Inspection**: Used `df.info()` to examine data types and identify inconsistencies.

### Data Type Issue Resolution

- **Problem Identified**: The "Highest Score" (HS) column was stored as an object data type despite containing numerical values, due to asterisk symbols (*) indicating "not out" batsmen.
- **Solution**: Removed the asterisk symbols using string replacement and converted the column to integer format using `df['HS'].str.replace('*', '').astype(int)`.

## Feature Scaling (Standard Scaler)

**Importance**: Feature scaling is essential in clustering algorithms because different columns may have vastly different ranges of values, which can mislead the model.

**Problem Example**: 
- Runs scored: Range in thousands (e.g., 10,000-18,000)
- Experience: Range in single digits (e.g., 1-30 years)
- Duck-outs: Often single or double digits

**Solution - Standard Scaler**:
- Transforms all features to have a mean of 0 and standard deviation of 1.
- **Formula**: (X - μ) / σ, where:
  - X = individual data point
  - μ = mean of the column
  - σ = standard deviation of the column

**Implementation**:
```
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
df_scaled = sc.fit_transform(df.copy())
df_scaled = pd.DataFrame(df_scaled, columns=df.columns)
```

**Result**: After scaling, all values are normalized to a similar range, preventing larger-ranged columns from dominating the distance calculations.

**Why Scaling Matters for K-Means**: K-means uses Euclidean distance to measure proximity between points and centroids. This distance metric is sensitive to feature ranges; therefore, scaling ensures equal contribution from all features.

## Dataset Preparation Steps

1. **Load Data**: Import the cricket player dataset using `pd.read_csv()`.
2. **Create Working Copy**: Create a copy of the original dataframe to preserve the original data.
3. **Remove Non-Numeric Columns**: Drop the "Player Name" column as it doesn't contribute to clustering decisions.
4. **Apply Feature Scaling**: Use StandardScaler to normalize all numerical features.
5. **Verify Readiness**: Ensure all data is numerical and in the same range before model application.

## Important Considerations

- **Elbow Method**: While not covered in this session due to incomplete theoretical coverage, the elbow method is used to determine the optimal number of clusters (K) by plotting inertia against different K values.
- **Euclidean Distance**: The fundamental distance metric used in K-means to calculate proximity between data points and centroids (covered in upcoming theory classes).

## Practical Application

The hands-on session demonstrated how to prepare a real-world cricket dataset for K-means clustering by:
- Cleaning data and handling inconsistencies
- Converting all features to numerical format
- Applying standard scaling to normalize feature ranges
- Creating a dataset ready for clustering algorithm implementation

The complete K-means implementation, including determining the optimal number of clusters and visualizing results, would continue in the next session once the remaining theoretical concepts are covered.
