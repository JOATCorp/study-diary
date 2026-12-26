# 18. Academic Session 8 - Introduction to NumPy - Arrays and Operations

- **Session ID:** `165907`
- **Date & Time:** 19 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-19`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1vmL9B3h8YKwdDTB4QRG_5k_bOnMq1brf?usp=sharing

---

## Official LMS AI Summary

### Introduction to NumPy and Numerical Arrays

This lecture provides a comprehensive introduction to NumPy, a fundamental library for working with numerical data in Python, covering array creation, manipulation, and basic operations.

## Overview of NumPy

**NumPy** stands for "Numerical Python" and is the most widely used library for working with numerical data. It is a predefined choice when handling mathematical operations and numerical computations.

- **Import convention**: `import numpy as np` (where `np` is the standard alias)
- The alias is not mandatory but is universally followed by convention
- NumPy enables efficient mathematical operations on arrays without explicit loops

## Key Differences: Python Lists vs. NumPy Arrays

### Python Lists
- Can store multiple data types in a single list (heterogeneous data)
- Cannot perform element-wise operations directly
- Operations like adding a value to all elements require loops

### NumPy Arrays
- All elements must be of the same data type (homogeneous)
- Support element-wise operations without explicit loops
- When mixed data types are provided, all elements are converted to the same type (typically string)
- Enable vectorized operations that are more efficient and concise

## Converting Lists to NumPy Arrays

```python
np_array = np.array(python_list)
```

### Element-Wise Operations

Once converted to NumPy arrays, operations automatically apply to all elements:
- **Addition/Subtraction**: `np_array + value` or `np_array - value`
- **Multiplication/Division**: `np_array * value` or `np_array / value`
- **Power operations**: `np_array ** 2` (for squaring)
- **In-place operations**: `np_array += value` (modifies the original array)

**Example**: Adding bonus marks to all students:
- Python list approach: Requires a loop
- NumPy approach: `updated_marks = marks_array + 5` (single line)

## Indexing in NumPy Arrays

### Standard Indexing
- Indexing starts from `0`
- Access specific elements: `array[index]`
- Works identically to Python lists

### Negative Indexing
- Access elements from the end using negative indices
- Last element: `array[-1]`
- Second last element: `array[-2]`
- Third last element: `array[-3]`
- **Advantage**: No need to calculate array length

## 2D NumPy Arrays (Matrices)

- Created from lists containing lists: `np.array([[row1], [row2], [row3]])`
- Accessed using two indices: `array[row_index][column_index]`
- First index represents the row; second index represents the column
- Example: `array[1][1]` accesses the element in row 1, column 1

## Creating Arrays with Built-in Functions

### np.zeros() and np.ones()
- `np.zeros(shape)`: Creates array filled with zeros (default type: float)
- `np.ones(shape)`: Creates array filled with ones (default type: float)
- For 2D arrays, pass shape as tuple: `np.zeros((rows, columns))`

**Examples**:
- `np.zeros(3)`: Creates 1D array with 3 zeros
- `np.ones((3, 2))`: Creates 3×2 array with all ones

### np.arange()
- Similar to Python's `range()` function
- Syntax: `np.arange(start, end, step)`
- **Important**: Start is included; end is excluded
- Creates evenly spaced values within a specified interval

**Example**: Even numbers from 1 to 10:
- `np.arange(2, 11, 2)` produces `[2, 4, 6, 8, 10]`

### np.linspace()
- Creates specified number of evenly spaced values
- Syntax: `np.linspace(start, end, number_of_elements)`
- **Important**: Both start and end are included
- Useful when you know how many points you need, not the step size

**Example**: Five equally spaced numbers between 0 and 10:
- `np.linspace(0, 10, 5)` produces `[0, 2.5, 5, 7.5, 10]`

## Element-Wise Operations Between Arrays

When performing operations between two NumPy arrays, operations are applied element-wise:
- `array1 + array2`: Adds corresponding elements
- `array1 - array2`: Subtracts corresponding elements
- `array1 * array2`: Multiplies corresponding elements
- `array1 / array2`: Divides corresponding elements

**Note**: Division operations result in float data type, even if numbers are perfectly divisible

## Important Concepts

### Data Type Homogeneity
NumPy arrays require all elements to be of the same data type. If mixed types are provided, NumPy converts all elements to a common type (usually string if any non-numeric type is present).

### Practical Application
Operations that would require loops in Python (such as adding a bonus to all grades or calculating GST on multiple prices) can be accomplished in a single line with NumPy arrays, making code more efficient and readable.
