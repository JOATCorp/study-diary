# 16. Tutorial Session

- **Session ID:** `165905`
- **Date & Time:** 15 Sept 2026, 8:00 pm – 9:00 pm (`2026-09-15`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-1 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Comprehensive Review of Python Concepts and Data Science Fundamentals

## Overview
This session covered a thorough review of previously discussed Python concepts including control flow statements, functions, file handling, and introductory data science principles. The instructor emphasized key distinctions between similar concepts and clarified common misconceptions through practical examples and interactive quizzes.

## Control Flow Statements

### Pass Statement
- **Purpose**: A placeholder statement used when a condition is defined but the code block is not yet implemented
- **Use Case**: Prevents syntax errors when you want to add logic later
- **Example**: Using `pass` in an `if-else` block temporarily to avoid errors while developing code

## Functions

### Function Types
- **Built-in Functions**: Pre-defined functions in Python (e.g., `print()`, `len()`, `max()`, `min()`)
- **User-defined Functions**: Custom functions created by programmers using the `def` keyword

### Function Definition Rules
- Use the `def` keyword followed by function name and parentheses
- Function names follow variable naming conventions (cannot use built-in function names)
- Functions must be called to execute; definition alone does not run the code

### Parameters vs. Arguments
- **Parameters**: Variable names listed in the function definition (e.g., `A` and `B` in `def add(A, B)`)
- **Arguments**: Actual values passed when calling the function (e.g., `2` and `3` in `add(2, 3)`)

### Print vs. Return
- **Print**: Displays output directly to the console; used for simple display purposes
- **Return**: Sends a value back to the caller; used when a function needs to compute and pass data to other parts of the program
- **Key Difference**: Return statements exit the function immediately; subsequent code lines are not executed

## File Handling

### Access Modes
- **Write Mode (W)**: Creates a new file or completely overwrites existing content; erases all previous data
- **Append Mode (A)**: Adds new content to an existing file while preserving previous data
- **Key Distinction**: Write mode removes old content; append mode retains and adds to it

## Data Science Fundamentals

### Definition and Scope
- **Data Science**: Process of converting raw data into useful insights through programming, statistics, and analytical thinking
- **Context**: Approximately 2.5 quintillion bytes of data generated daily worldwide; not all data is useful
- **Purpose**: Transform massive amounts of unstructured data into actionable information

### Data Science Workflow/Pipeline
1. **Data Collection**: Gather data from relevant sources
2. **Pre-processing**: Examine data to identify issues without making changes
3. **Data Cleaning**: Address identified problems (null values, duplicates, outliers)
4. **Data Analysis**: Explore patterns and relationships in cleaned data
5. **Prediction/Decision Making**: Use insights to make informed predictions or decisions

### Pre-processing vs. Data Cleaning
- **Pre-processing (Primary Step)**: Understanding the data first by checking for null values, duplicates, and outliers
- **Data Cleaning (Secondary Step)**: Taking action to fix issues only after pre-processing confirms their existence
- **Analogy**: Similar to medical checkup before surgery; assessment precedes treatment

## Handling Outliers

### Definition
- **Outlier**: A data point that exhibits significantly different characteristics from the majority of data
- **Characteristic**: Notably distant from other values in the dataset

### Impact on Statistical Measures
- **Mean**: Highly susceptible to outlier influence; changes significantly when outliers are present
- **Median**: More resistant to outliers; provides stable central tendency measure

### Management Strategies
- **Removal**: Delete outliers if they constitute less than 5-10% of data (subjective based on problem requirements)
- **Replacement**: Replace outliers with appropriate values when they represent a larger percentage (10-30% or more)
- **Consideration**: Decision depends on data loss percentage and specific use case requirements

## Interactive Quiz Highlights

Key concepts tested through practical coding questions:
- Loop control statements with `range()` and `continue`/`break` statements
- Function definitions and return values vs. print statements
- Understanding `None` output when using `print()` instead of `return`
- Tuple and list creation differences
- Proper use of `return` to exit functions immediately

## Recommendations for Students

- **Practice**: Complete provided quiz exercises to assess understanding
- **Hands-on Work**: Apply concepts through practical coding exercises
- **Clarification**: Request specific topic reviews if concepts remain unclear
- **Regular Participation**: Engage in tutorial discussions and assessments for better retention
