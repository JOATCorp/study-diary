# 28. Tutorial Session

- **Session ID:** `171849`
- **Date & Time:** 6 Oct 2026, 7:00 pm – 8:00 pm (`2026-10-06`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-1 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### ### Introduction to Pandas and Data Cleaning in Python

This tutorial session focused on foundational concepts in Pandas library for data manipulation, with emphasis on understanding the distinction between exploratory data analysis (EDA) and data preprocessing.

## Overview of Pandas

Pandas is a Python library primarily used for **data manipulation and handling structured data**. It provides essential tools for loading, cleaning, and analyzing datasets efficiently before applying machine learning models.

## Key Differences: EDA vs. Preprocessing

The lecture clarified a common misconception about data handling:

- **Exploratory Data Analysis (EDA)**: The first step where you analyze and understand your data without making changes. This involves examining data structure, patterns, data types, null values, and duplicates to understand the current state of your dataset.

- **Preprocessing**: The second step where you take action based on findings from EDA. This includes cleaning data by handling null values, removing duplicates, and addressing outliers.

**Analogy**: Just as you check a room's condition before cleaning it, you should analyze data before cleaning it.

## Loading Data into Pandas

```python
import pandas as pd
df = pd.read_csv('file_path')
```

Loading data is the first step to begin any data analysis task.

## Essential Data Exploration Commands

| Command | Purpose |
|---------|---------|
| `df.shape` | Returns dimensions (rows, columns) as a tuple |
| `df.head(n)` | Displays first n rows (default: 5) |
| `df.tail(n)` | Displays last n rows (default: 5) |
| `df.columns` | Lists all column names |
| `df.info()` | Provides data types and non-null value counts |
| `df.describe()` | Shows statistical summary of numerical columns |

**Note**: `shape` is an attribute (no parentheses), while `head()` and `tail()` are functions (require parentheses).

## Handling Null Values

**Identifying Null Values**:
- `df.isnull().sum()` - Shows null count per column
- `df.isnull().sum().sum()` - Shows total null values in dataset

**Handling Strategy Based on Null Value Percentage**:

- **Low percentage of null values (< 5%)**: Use `df.dropna(inplace=True)` to remove rows with null values
- **High percentage of null values**: Replace with appropriate values based on data type:
  - **Numerical data**: Replace with mean or median of the column
  - **Categorical data**: Replace with mode (most frequent value) of the column

**Example**:
```python
df.dropna(inplace=True)  # Permanently remove rows with null values
```

## Handling Duplicate Values

**Identifying Duplicates**:
- `df.duplicated().sum()` - Returns count of duplicate rows

**Removing Duplicates**:
```python
df.drop_duplicates(inplace=True)  # Permanently remove duplicate rows
```

## Understanding Axis Parameter

When working with rows and columns:

- **axis=0** (or default): Refers to rows (vertical direction)
- **axis=1**: Refers to columns (horizontal direction)

**Example**:
```python
df.drop('column_name', axis=1)  # Remove a column
df.dropna(axis=0)  # Remove rows with null values
```

While specifying the axis is not always mandatory, it is considered good practice for code clarity.

## Data Types in Pandas

Pandas recognizes two main data type categories:

- **Numerical data**: Integer or Float values (mathematical operations applicable)
- **Categorical/Object data**: String or categorical values (non-numerical)

Understanding data types is crucial for selecting appropriate handling methods for null values.

## Preserving Original Data

**Important Practice**: Always save original data separately before making modifications:

```python
df_original = df  # Keep original
df_cleaned = df.drop_duplicates()  # Work with modified version
```

This allows retrieval of original data if needed.

## Introduction to Advanced Concepts

The lecture briefly introduced upcoming topics:

- **Deep Learning**: A fascinating field that uses neural networks with weighted features, similar to how the human brain processes information
- **Group By**: Used to group data by specific columns for aggregation and analysis
- **Indexing with iloc and loc**: Tools for retrieving specific rows and columns (to be covered with Group By topic)

## Class Structure and Feedback

The instructor emphasized that:

- Masterclass issues are being escalated with faculty changes and management intervention
- Tutorials encourage hands-on practice alongside instruction
- Feedback is continuously collected to improve course delivery
- Students should not hesitate to ask questions and share difficulties
