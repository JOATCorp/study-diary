# 02. Academic Session 16 - Data Preprocessing and Feature Preparation

- **Session ID:** `172291`
- **Date & Time:** 24 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-24`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1Hwz5s_FBTTL2lXPfARHo6EtWxSCIwvoK?usp=sharing

---

## Official LMS AI Summary

### Data Pre-processing: Converting Raw Data into Suitable Format for Machine Learning

## Overview
Data pre-processing is the foundational step in machine learning that converts raw, noisy data into a clean, consistent format suitable for training machine learning models. It addresses issues like missing values, inconsistent data types, duplicate records, and different numerical ranges that can negatively impact model accuracy and predictions.

## Key Concept: "Garbage In, Garbage Out"
The quality of input data directly determines the quality of output predictions. If improper or inconsistent data is provided to a model, accurate predictions cannot be expected. This principle emphasizes why data pre-processing is critical before model training.

## Main Problems in Raw Data

**Missing Values**
- Some algorithms cannot function with incomplete data; they require all values to be present
- Missing data must be identified and handled appropriately

**Inconsistent Data Types**
- Machine learning models require numerical format data
- Text or categorical data (like "pass" and "fail") needs to be converted to numerical representation
- Non-numerical formats prevent proper model training

**Different Numerical Ranges**
- Different columns may have vastly different scales (e.g., attendance 0-100, study hours 0-24)
- Models inherently assign higher importance to larger numerical values
- This creates unintended bias where higher-valued columns receive disproportionate weight regardless of actual importance
- Example: A model may prioritize attendance (range 0-100) over study hours (range 0-24) simply because attendance values are numerically larger

**Duplicate Records**
- Duplicate rows distort data distribution and model training
- Must be identified and removed

## Exploring Data with Pandas

**Basic Commands**
- `df.head(n)`: View first n rows
- `df.shape`: Returns tuple of (rows, columns)
- `df.dtypes`: Check data type of each column
- `df.info()`: Get comprehensive overview including non-null counts and data types
- `df.isnull().sum()`: Count null values per column

**Finding Missing Data Percentage**
```python
(df.isnull().sum() / len(df)) * 100
```
This calculation reveals what percentage of data is missing in each column.

**Identifying Duplicates**
- `df.duplicated().sum()`: Count total duplicate rows
- `df.drop_duplicates(inplace=True)`: Remove duplicate rows permanently

**Value Counts Analysis**
- `df.column_name.value_counts()`: Shows frequency of each unique value
- `df.column_name.value_counts(normalize=True)`: Returns proportions instead of counts
- Results are sorted by frequency (highest values appear first)

## Handling Missing Values

**Method 1: Dropping Missing Data**
- `df.dropna()`: Remove rows with any missing values
- `df.dropna(inplace=True)`: Make the change permanent
- Use `.copy()` function when creating a backup to avoid shallow copy issues: `df2 = df.copy()`

**Method 2: Filling Missing Values with Mean**
- `df.fillna(df.mean())`: Replace missing values with column averages
- Only missing values are affected; other data remains unchanged
- `df.fillna(df.mean(), inplace=True)`: Make changes permanent

**Method 3: Filling Missing Values with Median**
- Without using `inplace=True`: `df = df.fillna(df.median())`
- Assigns the result back to the variable to make changes permanent

## Simple Imputer: Industry-Standard Approach

Simple Imputer is a sophisticated sklearn tool for handling missing values that separates professional code from basic implementations.

**Advantages**
- Compute imputation strategy once, reuse it multiple times
- Can be applied to new datasets without recalculation
- Demonstrates industry-level coding knowledge

**Implementation Steps**
```python
from sklearn.impute import SimpleImputer

imputer = SimpleImputer(strategy='mean')
filled_array = imputer.fit_transform(df)
df_filled = pd.DataFrame(filled_array, columns=df.columns)
```

**Key Features**
- `fit_transform()`: Learns the imputation strategy and applies it simultaneously
- `transform()`: Applies previously learned strategy to new data
- Strategy options include 'mean', 'median', 'most_frequent', etc.
- Applied to all columns at once, making it efficient for datasets with multiple missing values

## Important Pandas Concepts

**Copying DataFrames**
- `df.copy()`: Creates a true copy (deep copy) of the dataframe
- Without `.copy()`: Assignment creates a reference, changes affect both variables
- Use `.copy()` to preserve original data when experimenting

**Building Code Step-by-Step**
- Write complex operations incrementally rather than all at once
- Makes code more readable and easier to debug
- Example: First write `value_counts()`, then add `normalize=True`, then multiply by 100, then add `round(2)`

## Data Pre-processing Workflow

1. **Identify Issues**: Check missing values, data types, duplicates, and numerical ranges
2. **Handle Missing Data**: Use appropriate imputation strategy
3. **Remove Duplicates**: Eliminate duplicate rows
4. **Fix Data Types**: Convert text to numerical format where needed
5. **Scale/Normalize Data**: Adjust numerical ranges to prevent bias
6. **Verify Quality**: Confirm data is clean and consistent
7. **Input to Model**: Provide cleaned dataset to machine learning algorithm

The complete data pre-processing pipeline ensures that machine learning models receive high-quality, consistent input data, leading to more accurate predictions and better model performance.
