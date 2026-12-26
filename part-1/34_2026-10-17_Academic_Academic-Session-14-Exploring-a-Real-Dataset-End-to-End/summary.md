# 34. Academic Session 14 - Exploring a Real Dataset End-to-End

- **Session ID:** `171854`
- **Date & Time:** 17 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-17`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1pxy_uwZWBJBHs1hRvo7f3iJ01aiKW-YQ?usp=sharing

---

## Official LMS AI Summary

### Data Cleaning and Handling Missing Data in Pandas

## Overview

This lecture covers essential data cleaning techniques in pandas, including handling missing values, removing duplicates, managing inconsistent data, and filtering unrealistic values. These are fundamental skills for real-world data analysis work.

## Key Topics

### 1. **Random Sampling and Reproducibility**

- **Random Sampling**: Use `df.sample(n)` to randomly select rows from a dataframe
- **Problem with Random Sampling**: Each execution produces different random rows, making results non-reproducible
- **Solution - Random State Parameter**: Add `random_state` parameter to ensure reproducibility
  - Example: `df.sample(3, random_state=42)`
  - The same random state value will always generate the same random selection
  - Industry standard value is 42, but any number can be used consistently
  - Once you set a random state, you must use the same number to regenerate identical results

### 2. **Data Information and Inspection**

- **`df.info()`**: Displays column names, data types, and count of non-null values
- **`df.head(n)`**: Shows first n rows of the dataframe
- **Identifying Data Quality Issues**:
  - Missing values (null entries)
  - Duplicate records
  - Unrealistic or invalid data
  - Inconsistent data formats

### 3. **Handling Missing Data**

#### Detecting Missing Values
- **`df.isnull()`**: Returns boolean dataframe showing True for missing values and False for present values
- **`df.isnull().sum()`**: Counts number of missing values per column
- **`df.isnull().any()`**: Checks if any missing data exists in the dataframe
- **Calculating Missing Data Percentage**: `(df.isnull().sum() / len(df)) * 100`
  - Important concept: True = 1 and False = 0 in boolean operations
  - Sum of boolean values equals count of True values

#### Two Approaches to Handle Missing Data

**Approach 1: Deletion (Drop Missing Values)**
- **`df.dropna()`**: Removes any row containing missing values
- By default, returns new dataframe without modifying original
- Store result: `df_cleaned = df.dropna()`
- Use `inplace=True` to modify original: `df.dropna(inplace=True)`

**Approach 2: Imputation (Fill Missing Values)**
- **Fill with Median**: Replace missing numerical values with column median
  - Example: `df['age'] = df['age'].fillna(df['age'].median())`
- **Fill with Specific Values**: `df.fillna('Unknown')` for categorical data
- Use `inplace=True` for permanent changes
- Corresponding column rule: Fill missing age with age median, marks with marks median, etc.

### 4. **Removing Duplicate Records**

- **`df.duplicated()`**: Returns boolean series marking duplicate rows as True
  - Original record is marked False
  - Subsequent duplicate occurrences marked True
- **`df.duplicated().sum()`**: Counts total number of duplicate rows
- **`df.drop_duplicates()`**: Removes duplicate rows
  - Returns new dataframe by default
  - Store result: `df_clean = df.drop_duplicates()`
  - Use `inplace=True` for permanent changes: `df.drop_duplicates(inplace=True)`

### 5. **Filtering Invalid and Unrealistic Values**

- **`df.between(start, end)`**: Checks if values fall within range (inclusive on both ends)
- **Boolean Indexing/Masking**: Filter data using multiple criteria
  - Example: `criteria = (df['age'].between(16, 100)) & (df['marks'].between(0, 100)) & (df['attendance'].between(0, 100))`
  - Apply filter: `cleaned_df = df[criteria]`
- **Use AND (`&`) operator** to combine multiple conditions (not `and` keyword)

### 6. **Handling Inconsistent Data**

**Common Issues**:
- Inconsistent capitalization
- Unnecessary whitespace in text
- Mixed case formats

**String Operations Using `str` Accessor**:
- **`df['column'].str.strip()`**: Removes leading and trailing whitespace
- **`df['column'].str.title()`**: Converts to title case (first letter capital)
- **`df['column'].str.upper()`**: Converts to uppercase
- **`df['column'].str.lower()`**: Converts to lowercase
- **`df['column'].str.capitalize()`**: Capitalizes first letter only
- **`df['column'].str.contains()`**: Checks if string contains substring

**Important Note**: Don't memorize all string functions. Use `df['column'].str.` and explore available options. Most commonly used: `strip()`, `upper()`, `lower()`, `title()`, `capitalize()`

### 7. **Creating Clean Data Workflow**

Complete data cleaning example:
```
1. Copy original dataframe to preserve it
2. Remove or fill missing values
3. Remove duplicate records
4. Handle inconsistent data formats
5. Filter invalid/unrealistic values using boolean masking
6. Store final cleaned dataframe
```

## Practical Workflow

When working with real data:
- Always check data quality first with `df.info()` and `df.isnull().sum()`
- Make a copy of original data before modifications
- Apply cleaning operations systematically
- Use `inplace=True` only when you want permanent changes
- Combine multiple filtering criteria with `&` (AND) or `|` (OR) operators
- Store results in new variables to preserve data at each stage

## Key Takeaways

- Data cleaning is a fundamental daily task in data science work
- Reproducibility matters—use random_state for consistent results
- Boolean indexing/masking is powerful for filtering complex conditions
- Most functions have default parameters; modify only when necessary
- Practice these techniques regularly for proficiency
