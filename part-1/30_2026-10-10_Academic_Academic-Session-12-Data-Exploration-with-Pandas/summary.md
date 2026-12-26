# 30. Academic Session 12 - Data Exploration with Pandas

- **Session ID:** `171870`
- **Date & Time:** 10 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-10`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1hkrEQDL8s2RWqDb7QDhwZIb_cv8mrHIZ?usp=sharing

---

## Official LMS AI Summary

### Introduction to Pandas Data Filtering and Column Selection

This lecture continues the discussion on pandas operations, focusing on practical methods to filter data based on conditions and select specific columns from datasets. The session demonstrates how to efficiently handle large datasets like those with 500 students, moving beyond manual data inspection to programmatic solutions.

## Basic Dataset Operations

- **Checking Dataset Structure**: Use `df.head()` to view the first five rows, `df.shape` to get dimensions (rows, columns), and `df.columns` to see all column names
- **Example**: A dataset with 10 rows and 7 columns can be quickly inspected using these basic methods

## Single Condition Filtering

- **Simple Comparison**: Filter rows using comparison operators within square brackets
  - Syntax: `students[students['marks'] > 80]`
  - This creates a boolean mask for each row (True/False) and returns only rows where the condition is True
- **Equality Check**: Use double equals (`==`) to find exact matches
  - Example: `students[students['marks'] == 88]` returns only students with exactly 88 marks

## Multiple Condition Filtering

- **Using AND Operator (`&`)**: Combine conditions that must all be true
  - Syntax: `students[(students['marks'] > 80) & (students['attendance'] > 85)]`
  - Each condition must be enclosed in parentheses
  - Important: Do NOT use Python's `and` keyword; use the ampersand symbol (`&`) instead

- **Using OR Operator (`|`)**: Filter rows matching any of multiple conditions
  - Syntax: `students[(students['branch'] == 'IT') | (students['branch'] == 'CSE')]`
  - Use the pipe symbol (`|`) for OR operations
  - Each condition requires separate parentheses

- **Using NOT Operator**: Exclude specific values
  - Syntax: `students[students['branch'] != 'ECE']`
  - Simple alternative to writing multiple OR conditions for exclusion

## Range-Based Filtering

- **Between Method**: Filter values within a continuous range (inclusive on both ends)
  - Syntax: `students[students['marks'].between(75, 90)]`
  - This includes both 75 and 90
  - Works only for contiguous ranges

- **Range Exclusion**: Modify boundaries to exclude specific values
  - For marks between 76 and 89: `students[students['marks'].between(76, 89)]`

- **Manual Range with Multiple Conditions**: When the range is not contiguous
  - Syntax: `students[(students['hours'] == 4) | (students['hours'] == 5) | (students['hours'] == 7)]`
  - Use multiple OR conditions for non-contiguous values

## Using isin() for Multiple Values

- **Purpose**: Filter rows where a column matches any value in a given list, eliminating repetitive OR statements
  - Syntax: `students[students['hours'].isin([4, 5, 7])]`
  - More efficient and readable than chaining multiple OR conditions
  - Particularly useful when checking against many possible values

## String-Based Filtering

- **Contains Method**: Filter based on substring matching
  - Syntax: `products[products['product'].str.contains('laptop')]`
  - Must use `.str.` prefix to access string methods
  - By default, this is case-sensitive

- **Case-Insensitive Search**: Use the `case=False` parameter
  - Syntax: `products[products['product'].str.contains('laptop', case=False)]`
  - Finds matches regardless of letter capitalization

- **Handling Missing Data**: Use `na=False` to skip missing values
  - Treats missing data as non-matches rather than causing errors

## Row and Column Selection Combined

- **Filtering Rows and Selecting Columns Separately**: 
  - First filter rows: `filtered_data = students[students['marks'] > 80]`
  - Then select columns: `result = filtered_data[['name', 'marks']]`

- **Using loc() for Combined Operations**:
  - Syntax: `students.loc[students['marks'] > 80, ['name', 'marks']]`
  - First part (before comma): specifies which rows to filter
  - Second part (after comma): specifies which columns to select
  - This method allows row and column selection in a single line

## Key Takeaways

- Always enclose multiple conditions in parentheses when combining filters
- Use `&` for AND, `|` for OR, and `!=` for NOT operations in pandas (not Python's built-in keywords)
- The `.str.` accessor is required for string operations on columns
- `.isin()` provides a cleaner alternative to multiple OR conditions
- The `.loc[]` method enables efficient combined row and column filtering in a single operation
