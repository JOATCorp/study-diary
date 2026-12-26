# 25. Tutorial Session - 15

- **Session ID:** `177546`
- **Date & Time:** 1 Dec 2026, 6:30 pm – 8:00 pm (`2026-12-01`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### K-Means Clustering Implementation and Visualization

## Overview
This lecture focused on practical implementation of K-means clustering on cricket player data. The session covered data preparation, determining optimal cluster numbers using the elbow method, applying K-means clustering, and advanced visualization techniques.

## Data Preparation and Preprocessing

- **Dataset**: Cricket player data containing approximately 79 rows with various player statistics
- **Data Cleaning**: Checked for null values, duplicate entries, and outliers
- **Data Type Conversion**: Converted the "highest score" column from string to integer data type (removed asterisks indicating "not out" status)
- **Standardization**: Applied StandardScaler to normalize numerical features, converting large numbers into a simplified, comparable format

## Determining Optimal Number of Clusters - Elbow Method

**Key Concept**: The elbow method helps identify the optimal number of clusters by analyzing the sum of squared deviations (inertia).

- **Process**: 
  - Tested k values ranging from 2 to 7 (determined by dataset size: 79 rows ÷ 10-11 people per group = approximately 7-8 max clusters)
  - Used K-means algorithm with varying cluster numbers
  - Plotted inertia values against k values
  - Identified the "elbow point" where the curve changes direction

- **Optimal Number**: The elbow point was identified at **k=4 clusters**, indicating four optimal groups for the cricket player data

- **Alternative Methods**: For ambiguous cases with multiple peaks, the Silhouette Score can be used as an alternative method to validate cluster numbers

## K-Means Clustering Implementation

**Parameters Used**:
- Number of clusters: 4
- Maximum iterations: 150
- Random state: 32 (ensures reproducible results)

**Process**:
- Imported KMeans from sklearn
- Trained the model on standardized data using `fit()` method
- Generated cluster labels (0, 1, 2, 3) for each player
- Added cluster IDs as a new column to the original dataframe

**Output**: Each player was assigned to one of four clusters based on their statistical properties (runs, average, strike rate, etc.)

## Data Visualization

### Basic Visualization (Matplotlib)
- Used scatter plots to visualize clusters with different colors representing different cluster IDs
- Plotted runs vs. average with cluster IDs as hue

### Advanced Visualization (Plotly)
- **Installation**: `pip install plotly`
- **Implementation**: Created interactive 3D scatter plots using `plotly.express` (imported as px)
- **3D Plot Features**:
  - X-axis: Runs
  - Y-axis: Average
  - Z-axis: Strike Rate
  - Color: Cluster ID
  - Interactive elements: Hover to view player names and statistics, rotate, zoom, and pan the visualization

**Advantages of Plotly**:
- Provides superior 3D visualization compared to Matplotlib
- Interactive features allow viewing clusters from multiple angles
- Easier to identify cluster patterns and relationships in three-dimensional space
- Hover functionality displays detailed player information
- More effective for understanding complex cluster formations

## Key Differences in Visualization Tools
- **Matplotlib**: Good for static plots, basic visualization
- **Plotly**: Advanced visualization library supporting interactive 3D plots, superior for representing complex clustering patterns from different angles

## Learning Outcomes
- Understanding how to preprocess data for clustering algorithms
- Applying the elbow method to determine optimal cluster numbers
- Implementing K-means clustering in Python using scikit-learn
- Creating both basic and advanced visualizations to interpret clustering results
- Using interactive 3D plots for better cluster interpretation
