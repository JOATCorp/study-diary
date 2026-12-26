# 27. Academic Session 11 - Data Cleaning with Pandas

- **Session ID:** `170447`
- **Date & Time:** 4 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-04`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1ymSQN7xs_vqa24yawEe-iaDrg4NVc4Ko?usp=sharing

---

## Official LMS AI Summary

### Overview of Pandas Data Manipulation and Missing Data Handling

This lecture covered fundamental concepts in data manipulation using Pandas, including indexing techniques (`loc` and `iloc`), data aggregation, sorting, and strategies for handling missing values in datasets.

## Key Topics Covered

### 1. **Data Extraction and Column Selection**
- **Multi-indexing concept**: Extract multiple columns simultaneously by passing a list of column names
  - Example: `df[['employee_id', 'salary']]` extracts specific columns into a new dataframe
- **Single vs. Multiple column extraction**: Different approaches for accessing one column versus multiple columns

### 2. **Loc and Iloc Indexing Methods**

#### **Loc (Label-based indexing)**
- Works with **labels** or **column names**
- **End index is inclusive** (special case in Pandas)
- Example: `students.loc[1:3]` includes both rows 1 and 3
- Syntax: `df.loc[row_labels, column_labels]`
- Can combine slicing with multi-indexing: `students.loc[:, ['name', 'branch']]`

#### **Iloc (Integer Location-based indexing)**
- Works with **numerical positions/indices** (0-based indexing)
- **End index is exclusive** (follows standard Python slicing convention)
- Example: `students.iloc[0:2]` includes only rows 0 and 1
- Memory aid: "I" in `iloc` stands for **indexing**
- Syntax: `df.iloc[row_positions, column_positions]`

#### **Key Differences**
| Feature | loc | iloc |
|---------|-----|------|
| Based on | Labels/Names | Numerical Position |
| End Index | Inclusive | Exclusive |
| Use case | When you know column names | When you know row/column positions |

### 3. **Data Aggregation Functions**
- **`value_counts()`**: Count occurrences of each unique value in a column
  - Returns unique values sorted alphabetically with their counts
  - Example: `students['branch'].value_counts()`
- **`unique()`**: Get all unique values as a list
  - Example: `students['branch'].unique()`
- **`nunique()`**: Get count of unique values
  - Example: `students['branch'].nunique()`
- **Aggregation operations**: `mean()`, `max()`, `min()`, `sum()`

### 4. **Counting with Python Dictionary (Alternative Approach)**
- Manual counting using dictionaries when Pandas functions aren't available
- Demonstrates importance of data structure selection
- Dictionary is optimal for counting occurrences: `{element: count}`
- Logic: Check if key exists, increment count; if not, create new key-value pair

### 5. **Sorting Data**
- **`sort_values()`**: Sort dataframe by column values
  - Example: `students.sort_values(by='branch')`
  - Default order: **ascending**
  - Parameter: `ascending=False` reverses sort order to descending
  - Entire rows shift during sort, not just individual columns

### 6. **Missing Data (NaN/Null) Detection and Handling**

#### **What are Missing Values?**
- Represented as `NaN` (Not a Number), `None`, or `null` in Pandas
- All three terms represent the same concept

#### **Common Sources of Missing Data**
- Incomplete form submissions or data entry
- Data collection gaps or equipment malfunctions
- Schema changes when combining old and new databases
- Absent or unrecorded information

#### **Detecting Missing Values**
- **`isnull()`** or **`isna()`**: Returns True/False for each element
  - Example: `students.isnull()` shows True where values are missing
- **`sum()`**: Count total missing values per column
  - Example: `students.isnull().sum()` returns count of NaN values
- **`sum(axis=1)`**: Count missing values row-wise
- **`any()`**: Check if any missing value exists in row/column
- **Masking with boolean indexing**: Filter rows with missing values using `students[students.isnull().any(axis=1)]`

#### **Approaches to Handle Missing Data**

**1. Dropping Missing Values (Ostrich Mentality)**
- Remove rows/columns containing missing values
- Drawback: Significant data loss and loss of related information
- Use only when missing values are insignificant (varies by project/company standards)

**2. Filling Missing Values (Imputation)**
- Replace NaN with relevant data using **`fillna()`** method
- Strategies include:
  - **Constant value**: `students['marks'].fillna(50)`
  - **Mean/Average**: `students['marks'].fillna(students['marks'].mean())`
  - **Median**: Use median for skewed distributions
  - **Categorical replacement**: Use "unknown" for categorical missing data
- Statistical approach: Average is often the best guess when data context is unclear

#### **Best Practices**
- When missing data is significant, prefer imputation over deletion
- Statistical measures (mean, median) are safer than arbitrary values
- Context and domain knowledge should guide imputation strategy
