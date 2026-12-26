# 22. Academic Session 9 - NumPy for Data Manipulation

- **Session ID:** `169664`
- **Date & Time:** 26 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-26`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1MDJDDZcj-R7kvpomexppRdmMFtgQJUu_?usp=sharing

---

## Official LMS AI Summary

### ### NumPy Array Fundamentals and Data Manipulation

## Overview

This lecture covered the foundational concepts of NumPy, a powerful library for numerical data manipulation in Python. The session focused on understanding NumPy arrays, their structure, indexing mechanisms, slicing techniques, and practical applications for extracting and analyzing data efficiently.

## Core NumPy Concepts

### Importing NumPy
- The first and most important step when working with NumPy is to import the library using `import numpy as np`
- NumPy is preferred over standard Python lists because it is optimized and significantly more efficient for working with numerical data

### Understanding Array Dimensions

**One-Dimensional Arrays (1D):**
- Represented as a single list of elements
- Access properties using `ndim` (number of dimensions) and `shape` (structure)
- Example: `marks = [80, 85, 91, 88, 82]` creates a 1D array with shape `(5,)`
- The tuple notation `(5,)` indicates one dimension with 5 elements

**Two-Dimensional Arrays (2D):**
- Represented as a list of lists, similar to a matrix or table
- Structure: rows × columns
- Example: A 4×3 array represents 4 students with 3 subject marks each
- Shape representation: `(4, 3)` means 4 rows and 3 columns
- Practical use case: storing tabular data such as student marks across multiple subjects

## Indexing Techniques

### 1D Array Indexing
- **Forward indexing:** Access elements using positive indices starting from 0
  - Example: `marks[0]` returns the first element
  - Example: `marks[2]` returns 91
- **Negative indexing:** Access elements from the end using negative indices
  - Example: `marks[-1]` returns the last element (88)
  - Example: `marks[-2]` returns the second-to-last element
  - **Advantage:** Works regardless of array length; useful when array size changes dynamically

### 2D Array Indexing
- **Format:** `array[row_index, column_index]`
- Both row and column indices start from 0
- Example: `marks[2, 1]` accesses row 2, column 1
- **Extracting entire rows:** `marks[2]` returns the complete row 2 as a NumPy array
- **Negative indexing in 2D:** `marks[-1, -1]` returns the last element of the last row

## Slicing Concepts

### 1D Array Slicing
- **Basic syntax:** `array[start:end:step]`
- **Default behavior:** If start is omitted, it defaults to 0; if end is omitted, it extends to the array length
- **Examples:**
  - `marks[0:3]` returns first three elements
  - `marks[:3]` returns first three elements (start defaults to 0)
  - `marks[1:4]` returns elements at indices 1, 2, 3
- **Negative indexing in slicing:** `marks[-3:]` returns the last three elements without needing to know the array length
  - This approach is superior for dynamic arrays that may change in size

### 2D Array Slicing
- **Format:** `array[row_slice, column_slice]`
- **Colon notation:** `:` represents all rows or all columns
- **Examples:**
  - `marks[:, 0]` extracts entire first column (all rows, column 0)
  - `marks[:, -1]` extracts entire last column
  - `marks[0:2, :]` extracts first two rows with all columns
  - `marks[-2:, 1]` extracts last two rows from column 1

## Advanced Indexing

### Multiple/Fancy Indexing
- Access non-contiguous rows or columns by providing a list of specific indices
- **Example:** `students[[1, 3, 4]]` extracts rows 1, 3, and 4
- **Combining row and column selection:** `marks[[1, 2, 4], [0, 2]]` extracts specific row-column combinations
- **Advantage:** Useful when you need to access non-sequential data points

### Step-Based Slicing
- Include a step parameter to skip elements
- **Example:** `students[1:4:2]` extracts rows at indices 1 and 3 (starts at 1, ends before 4, steps by 2)
- Helpful for extracting alternating rows or columns

## Practical Data Extraction Examples

### Column Extraction
- Extract specific columns: `marks[:, 0]` gets the first column
- Extract multiple non-contiguous columns: `marks[:, [0, 2]]` gets columns 0 and 2

### Row Extraction
- Extract entire rows: `marks[2, :]` or simply `marks[2]`
- Extract first N rows: `marks[:3]`
- Extract last N rows: `marks[-3:]`

### Combined Operations
- Extract specific student information: `students[2, :]` returns all data for the third student
- Extract subject marks for specific students: `marks[1:3, 1:3]` gets rows 1-2 and columns 1-2

## Aggregation Functions

NumPy provides built-in functions for statistical calculations:
- **Sum:** `np.sum(array)` calculates total sum
- **Mean:** `np.mean(array)` calculates average
- **Median:** `np.median(array)` returns the middle value of sorted data
- **Minimum/Maximum:** `np.min(array)` and `np.max(array)` find extreme values
- These functions can be applied to entire arrays or specific rows/columns

## Key Takeaways

- NumPy arrays are more efficient than Python lists for numerical operations
- Understanding indexing and slicing is crucial for data manipulation
- Negative indexing provides flexibility for dynamic array handling
- The colon notation (`:`) is powerful for extracting rows and columns
- Multiple indexing allows extraction of non-contiguous data
- Aggregation functions enable quick statistical analysis
- Real-world applications include analyzing student marks, machine readings, and sales data
