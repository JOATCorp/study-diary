# 24. Tutorial Session

- **Session ID:** `170450`
- **Date & Time:** 29 Sept 2026, 7:00 pm – 8:00 pm (`2026-09-29`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-1 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Overview of NumPy and Pandas Fundamentals

This lecture covered essential concepts in NumPy and Pandas, focusing on array operations, data structure differences, and practical data manipulation techniques.

## NumPy (Numerical Python)

### Key Characteristics
- **Homogeneous Data Structure**: NumPy arrays can only store one data type per array. If mixed types are provided, they are automatically converted to the highest priority type (e.g., integers convert to floats if floats are present).
- **Advantages over Python Lists**: NumPy is optimized for numerical operations, providing faster performance and more efficient memory usage for numerical data manipulation.

### Understanding Array Dimensions
- **Shape vs. Dimensions**: 
  - `shape` attribute returns the number of rows and columns
  - `ndim` attribute returns the number of dimensions
- **Bracket Counting Trick**: The number of opening brackets at the start of an array definition indicates its dimensions. For example:
  - `[1, 2, 3]` = 1D array (1 bracket)
  - `[[1, 2], [3, 4]]` = 2D array (2 brackets)
  - `[[[1, 2]]]` = 3D array (3 brackets)

### Indexing and Slicing
- **Basic Formula**: `array[start:end:step]`
- **Key Rules**:
  - The end index is always excluded
  - Negative indexing allows access from the end (e.g., `-1` for the last element)
  - Negative step values reverse the direction of traversal
  - When slicing backwards, use negative step values (e.g., `-2` for every second element in reverse)

### Important Distinctions
- **Attributes vs. Functions**: 
  - Attributes (like `shape`) do not use parentheses
  - Functions (like `head()`, `info()`) require parentheses
- **Tuples vs. Arrays**: Tuples are immutable data structures where elements cannot be added, deleted, or modified after creation, unlike arrays

## Pandas (Python Data Analysis Library)

### Primary Purpose
- Enables data manipulation including handling, cleaning, and analyzing structured data
- Designed for working with tabular data (rows and columns) such as CSV files and Excel spreadsheets
- Can handle large datasets efficiently

### Core Data Structures
- **Series**: One-dimensional data structure (single column of data)
- **DataFrame**: Two-dimensional tabular structure with both rows and columns

### Loading and Exploring Data
- **Reading CSV Files**: Use `pd.read_csv('file_path')` to load data
- **Key Exploration Commands**:
  - `df.head(n)`: Displays the first n rows (default is 5)
  - `df.tail(n)`: Displays the last n rows
  - `df.info()`: Provides data type information and non-null value counts
  - `df.shape`: Returns (number of rows, number of columns)
  - `df.columns`: Displays all column names

### Data Selection Methods
- **loc**: Uses row and column labels for selection
- **iloc**: Uses integer positions for selection
- **Column Selection**: Use `df[['column1', 'column2']]` to select multiple columns as a DataFrame

### Converting Data Formats
- Data can be converted between formats using methods like:
  - `pd.to_csv()` for saving to CSV
  - `pd.to_excel()` for saving to Excel
  - Requires first creating a properly structured DataFrame before conversion

## Practical Applications Demonstrated

### Common Scenarios
- Accessing the last element of an array with unknown size using negative indexing (`-1`)
- Selecting non-contiguous rows and columns from a DataFrame
- Handling different data types within different columns of a DataFrame
- Using negative indexing when array size is dynamic or unknown

## Resources Provided
- **NumPy Cheat Sheet**: An interactive HTML file containing:
  - Array creation methods (zeros, ones, arrange, linspace)
  - Common operations and when to use them
  - Indexing and slicing examples
  - Aggregate functions (sum, mean, median)
  - Common pitfalls and traps to avoid

## Next Steps
- A dedicated comprehensive session on Pandas will be conducted to provide deeper coverage of data manipulation techniques
- Emphasis on practical, hands-on examples with real datasets
- Students encouraged to provide feedback for improving learning materials and session frequency
