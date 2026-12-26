# 23. Academic Session 10 - Introduction to Pandas - Data Frames and Series

- **Session ID:** `169662`
- **Date & Time:** 27 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-27`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1aCI4HJpo_L17sOA9RsDgiqay8SJgYi8n?usp=sharing

---

## Official LMS AI Summary

### Introduction to Pandas and Working with Tabular Data

## Overview
This lecture introduces Pandas, a Python-based library designed specifically for working with structured or tabular data. The session covers the fundamental concepts of data frames, various data exploration functions, and techniques for accessing and manipulating data in Pandas.

## What is Structured Data?

- **Definition**: Structured data is information organized in rows and columns, also referred to as tabular data
- **Examples**: Student records, employee databases, sales data stored in tables
- **Storage formats**: CSV files, Excel files, and SQL databases are common storage methods for structured data
- **Importance**: Structured data requires specialized tools for efficient querying, analysis, and manipulation

## Introduction to Pandas

### What is Pandas?
- A Python-based library specifically designed to work with structured or tabular data
- Built to handle multiple data types within a single dataset (unlike NumPy arrays)
- Primary use cases include:
  - Data analysis and exploration
  - Data cleaning (crucial before analysis)
  - Exploratory Data Analysis (EDA)
  - Data manipulation and transformation

### Key Difference from NumPy
- **NumPy arrays**: Require all elements to be of the same data type
- **Pandas data frames**: Allow mixed data types (integers, strings, floats) in the same dataset, making them more suitable for real-world data

## Creating and Loading Data Frames

### Creating a Data Frame from a Dictionary
- Use a Python dictionary where column names are keys and column values are lists
- Syntax: `pd.DataFrame(dictionary_name)`
- Dictionary structure: `{'column_name': [values], 'column_name': [values]}`

### Loading from a CSV File
- Use the `pd.read_csv()` function to load CSV files
- Syntax: `df = pd.read_csv('filename.csv')`
- CSV format: Comma-separated values representing tabular data

### Creating a CSV File Programmatically
- Use Python's file handling with `with open()` statement
- Write data in comma-separated format
- File mode 'w' for writing; files are automatically closed when using the `with` statement

## Understanding Data Frame Components

- **Rows**: Called records; each row represents a single observation or entry
- **Columns**: Represent different attributes or variables
- **Row indices**: Automatically generated starting from 0 by default; can be customized
- **Data frame shape**: Expressed as (rows, columns); accessible via `df.shape`

## Basic Data Exploration Functions

### head() and tail()
- `df.head()`: Displays the first 5 rows by default; customizable with `df.head(n)`
- `df.tail()`: Displays the last 5 rows by default; customizable with `df.tail(n)`
- Useful for quick data preview without loading entire dataset

### shape
- `df.shape`: Returns tuple with number of rows and columns
- Accessible as attributes without parentheses
- Components: `df.shape[0]` for rows, `df.shape[1]` for columns

### columns
- `df.columns`: Displays all column names
- Returns an Index object (not a regular Python list)
- Convert to list using `df.columns.tolist()` for standard list operations

### dtypes
- `df.dtypes`: Shows data type of each column
- Common data types:
  - `int64`: Integer values
  - `float64`: Decimal/floating-point values
  - `object`: Text/string values
  - `bool`: Boolean (True/False) values

### info()
- Comprehensive data frame overview providing:
  - Number of rows and columns
  - Column names and their data types
  - Count of non-null (non-missing) values per column
  - Memory usage information
- One of the most useful functions for initial data exploration

## Statistical Summary Functions

### describe()
- Provides statistical summary of numerical columns only
- Returns statistics including:
  - **count**: Number of non-null values
  - **mean**: Average value
  - **std**: Standard deviation (measure of spread from mean)
  - **min**: Minimum value
  - **25%, 50%, 75%**: Percentiles (quartiles)
  - **max**: Maximum value

### Understanding Percentiles
- **Percentile definition**: Indicates what percentage of data falls below a particular value
- **25th percentile**: 25% of data is below this value
- **50th percentile**: Also known as the median; represents the middle value in sorted data
- **75th percentile**: 75% of data is below this value
- Useful for understanding data distribution and outliers

## Accessing Data: Aggregation Functions

### Single Column Access
- Access entire column: `df['column_name']`
- Apply aggregation functions on columns:
  - `df['column_name'].mean()`: Calculate average
  - `df['column_name'].median()`: Find median value
  - `df['column_name'].min()`: Find minimum
  - `df['column_name'].max()`: Find maximum

## Advanced Data Selection: loc and iloc

### loc (Label-based Indexing)
- Uses labels (row indices and column names) to access data
- Syntax: `df.loc[row_label, column_label]`
- Supports:
  - Single row: `df.loc[0]` - access entire row at index 0
  - Row ranges: `df.loc[1:3]` - access rows 1, 2, and 3
  - Specific columns: `df.loc[:, ['column1', 'column2']]` - all rows, specific columns
  - Multiple columns: `df.loc[row_label, ['col1', 'col2']]`
- **Important**: Cannot use negative indexing (like -1, -2) with loc as they are not labels

### Selecting Multiple Columns
- Provide list of column names: `df[['column1', 'column2']]`
- Column order can be specified as needed
- Returns a new data frame with selected columns

## Key Learning Points

- **Colon notation**: `:` represents "all" (all rows or all columns)
- **List syntax**: Square brackets `[]` for multiple column selection
- **Label vs. position**: loc uses labels (row indices, column names); negative indexing not supported with loc
- **Flexible ordering**: Columns can be selected in any order
- **Practice importance**: Mastering these concepts requires consistent practice and application

## Recommendations for Continued Learning

- Review and practice all demonstrated functions and techniques
- Access the provided notebook link for additional reference materials
- Practice data frame operations regularly to build proficiency
- Experiment with different data sets to solidify understanding
- Remember that memorization is less important than understanding fundamental concepts through practice
