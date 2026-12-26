# 04. Tutorial Session

- **Session ID:** `172293`
- **Date & Time:** 27 Oct 2026, 6:30 pm – 8:00 pm (`2026-10-27`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://drive.google.com/file/d/1PT7pBNrvohI_UAPZqQlY3zzPzBs9OYz0/view?usp=sharing
2. https://colab.research.google.com/drive/1lcbd0GRsokhVZWCfTszdzfaMM0jQsGE6?usp=sharing

---

## Official LMS AI Summary

### Overview of Machine Learning Fundamentals and Data Preprocessing

This tutorial session provided a comprehensive introduction to machine learning concepts, data preprocessing techniques, and practical hands-on experience with exploratory data analysis (EDA).

## Key Topics Covered

### Understanding Machine Learning

- **Definition**: Machine learning is a subset of artificial intelligence where machines are trained on past data to identify patterns and relationships, enabling them to make predictions or classifications on new data
- **Core Process**: Data → Model Training → Pattern Recognition → Prediction/Classification

### Types of Machine Learning

**Supervised Learning**
- Uses labeled data with clear input features and target output
- Two main categories:
  - **Regression**: Predicting continuous numerical values (e.g., house prices, insurance charges, temperature)
  - **Classification**: Predicting discrete classes or categories (e.g., spam/ham emails, disease presence/absence, rain/no rain)

**Unsupervised Learning**
- Works with unlabeled data without a specific target output
- Focuses on grouping or clustering data based on patterns and features (e.g., movie categorization, cricket player roles)

### ML Model Development Workflow

The standard process for developing any machine learning model follows these steps:

1. **Problem Statement Understanding**: Identify whether the problem is supervised or unsupervised
2. **Data Classification**: Determine if it's a regression or classification problem
3. **Exploratory Data Analysis (EDA)**: Analyze the dataset using pandas commands
4. **Data Cleaning**: Handle null values and duplicate values
5. **Data Preprocessing**: Prepare data for modeling
6. **Model Development**: Build and train the machine learning model

### Exploratory Data Analysis (EDA) Techniques

Essential pandas commands for analyzing data:

- `df.head()` / `df.tail()`: View first or last rows of the dataset
- `df.shape`: Check dimensions (rows and columns)
- `df.info()`: Get data types and non-null counts
- `df.describe()`: Generate statistical summary (mean, median, standard deviation, percentiles)

### Handling Missing Values

- **Identification**: Use `df.isnull().sum()` to count null values per column
- **Decision Making**: Calculate percentage of missing data to determine whether to remove or replace
- **Removal**: Use `df.dropna(inplace=True)` for columns with low null percentages
- **Example**: If null values represent less than 5% of data, they can typically be removed

### Removing Duplicate Records

- Use `df.duplicated()` to identify duplicate rows
- Remove duplicates with `df.drop_duplicates()` command
- Duplicates should be removed to ensure data quality

### Understanding Outliers

**Definition**: Outliers are extreme data points that deviate significantly from the normal range of values

**Identification Methods**:
- **Box Plot Visualization**: Visual representation showing data distribution and identifying extreme points
- Only applicable to numerical columns (not categorical/object data types)

**Outlier Detection Formula**:
- **Lower Boundary**: Q1 - (1.5 × IQR)
- **Upper Boundary**: Q3 + (1.5 × IQR)
- **IQR (Interquartile Range)**: Q3 - Q1

**Box Plot Components**:
- Q1 (25th percentile)
- Q2 (50th percentile/Median)
- Q3 (75th percentile)
- Data points outside these boundaries are considered outliers

**Outlier Removal**:
- Remove data points that fall below the lower boundary or above the upper boundary
- Only select data points that satisfy both conditions: (data ≥ lower bound) AND (data ≤ upper bound)
- Apply to feature columns only, not target columns

### Practical Application Example

Dataset analyzed: Insurance charges prediction
- **Problem Type**: Supervised Regression
- **Target Variable**: Medical charges (continuous numerical value)
- **Features**: Age, gender, BMI, number of children, smoker status, past consultations, hospital expenditure, annual salary, region
- **Data Shape After Cleaning**: Reduced from 1,338 to 1,287 rows after null removal; further reduced after outlier removal

## Key Takeaways

- Strong data quality is fundamental to model performance
- EDA and data preprocessing are critical steps that cannot be skipped
- Understanding data distribution through visualizations helps identify anomalies
- Systematic approach to handling missing values and outliers improves model accuracy
- Different problems require different treatment strategies—context matters when deciding whether to remove or retain outliers
