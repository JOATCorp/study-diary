# 14. Academic Session 6 - What is Data Science? Structured Data and Descriptive Statistics

- **Session ID:** `165903`
- **Date & Time:** 12 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-12`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1u-7qXBHdZbvQEWpjR5QgNHcyiTtNV9xL?usp=sharing

---

## Official LMS AI Summary

### Descriptive Statistics and Basic Introduction to Data Science

## Overview
This lecture introduces fundamental concepts of data science, starting from the basic definition of data and progressing through statistical measures, data types, and the data science workflow. The session emphasizes intuitive understanding and practical applications of data science principles.

## Key Concepts and Topics

### What is Data and Data Points
- **Data** is raw information collected about something that can be analyzed to extract useful insights
- **Data points** are individual pieces of information (e.g., student names, ages, marks, product prices, social media metrics)
- Data exists everywhere and is often referred to as "the new oil" in modern business
- Examples: student performance metrics, product attributes, cricket statistics, social media engagement metrics

### Data-Driven Decision Making
- Organizations aggregate data to create summary metrics that represent overall performance
- **Average (Mean)** is a cumulative representation used to summarize performance across multiple data points
- Calculation: Sum of all numbers divided by the count of numbers
- Code example:
  ```python
  sum = 0
  for m in marks:
      sum += m
  average = sum / len(marks)
  ```

### Introduction to Data Science
- **Data Science** is the process of converting raw data into useful information for decision-making
- It combines data analysis, programming, statistics, and analytical thinking
- Applications include:
  - Predicting future outcomes
  - Identifying patterns and correlations
  - Fraud detection
  - Pricing optimization
  - Inventory management
  - Personalized recommendations

### Understanding Relationships in Data
- **Correlation**: Examining whether two variables are related (e.g., attendance vs. marks, study hours vs. grades)
- **Pattern Recognition**: Identifying direct relationships where higher values in one metric correspond to higher values in another
- Example: Students with higher attendance and study hours tend to score higher marks

### Data Science Pipeline/Framework
The typical workflow for solving any data science problem:
1. **Understand the Problem Statement** - Define what needs to be solved
2. **Collect Relevant Data** - Gather data related to the problem
3. **Data Cleaning and Preprocessing** - Remove inconsistencies, handle missing values
4. **Analyze the Data** - Examine patterns and relationships
5. **Visualization** - Present findings in visual format
6. **Make Predictions or Decisions** - Use insights to make informed decisions

### Important Statistical Measures
- **Mean (Average)**: Sum of all values divided by count
- **Median**: Middle value when data is sorted in ascending or descending order
- **Mode**: Most frequently occurring value
- **Standard Deviation**: Measure of data spread
- **Probability**: Foundation for statistical analysis

### Structured vs. Unstructured Data

**Structured Data:**
- Organized in tabular format (rows and columns)
- Highly organized and well-formatted
- Examples: Excel spreadsheets, CSV files, SQL databases
- Stored efficiently in tables
- Easier for machines to process

**Unstructured Data:**
- No fixed or predefined format
- Any data that is not in tabular form
- Examples: Emails, text documents, images, videos, audio files, social media posts, PDFs
- More complex but increasingly manageable with modern AI
- Represents majority of data generated today

### NumPy Library for Numerical Computation
- **NumPy** stands for "Numerical Python"
- Purpose: Efficiently work with numerical data and perform numerical computations
- Basic usage:
  ```python
  import numpy as np
  a = np.array([list of numbers])
  np.mean(a)  # Calculate mean
  np.median(a)  # Calculate median
  ```

### Mean vs. Median: A Critical Comparison

**Key Distinction:**
- **Mean** is sensitive to outliers and can drastically change due to extreme values
- **Median** is robust to outliers and remains relatively stable

**Outliers** are unusual data points that deviate significantly from the pattern of the data

**Practical Example:**
- Dataset: 10, 30, 40, 50, 90
  - Mean: 44
  - Median: 40
- Same dataset with 10,000 added: 10, 30, 40, 50, 90, 10,000
  - Mean: 1,700 (drastically changed)
  - Median: 45 (relatively stable)

**When to Use Which:**
- Use **Median** when outliers are likely (e.g., salary expectations, real estate prices)
- Use **Mean** when data is normally distributed without extreme outliers
- Median is generally preferred in business contexts where outliers can skew expectations

### Special Considerations for Even Number of Data Points
- When data has an even number of elements, median is calculated as the average of the two middle values
- Example: For sorted data [10, 30, 40, 50], median = (30 + 40) / 2 = 35

### Classification Problems
- **Classification** involves categorizing data into predefined classes
- **Binary Classification** has only two possible outcomes (e.g., pass/fail, yes/no)
- Predicting student pass/fail based on attendance and study hours is an example of binary classification

### Important Coding Concepts
- Avoid using function names as variable names (e.g., don't use `sum` as a variable since it's a built-in function in Python)
- Use descriptive variable names instead (e.g., `sm` instead of `sum`)
- NumPy data type notation: `float64` indicates decimal numbers with 64-bit precision
- Use `type()` function to check data types
- Use `len()` function to get the number of elements in an array
