# Skill Analysis (`skill.md`) — 14. Academic Session 6 - What is Data Science? Structured Data and Descriptive Statistics

- **Date:** 12 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-12`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **Transcript Coverage:** 48,411 characters

## 1. Core Topics & Concepts Covered
- Descriptive Statistics and Basic Introduction to Data Science
- Overview
- Key Concepts and Topics
- What is Data and Data Points
- Data-Driven Decision Making
- Introduction to Data Science
- Understanding Relationships in Data
- Data Science Pipeline/Framework
- Important Statistical Measures
- Structured vs. Unstructured Data
- NumPy Library for Numerical Computation
- Mean vs. Median: A Critical Comparison
- Special Considerations for Even Number of Data Points
- Classification Problems

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_165903_1u-7qXBHdZbvQEWpjR5QgNHcyiTtNV9xL.ipynb` (23 cells)
**Notebook Sections:** `Structured vs Unstrutured data`
**Libraries / Imports:** `import numpy as np`

**Sample Code Block from Class Notebook:**
```python
marks = [45, 65, 80, 55, 90]
sm = 0

for m in marks:
  sm += m

n = len(marks)
sm/n
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Mean is sensitive to outliers; median (50th percentile) is robust to skewed distributions.
- Sample variance/std uses `n - 1` (ddof=1 in Pandas) vs population uses `n` (ddof=0 in NumPy by default!).
- Structured (tabular) vs unstructured data (images, audio, raw text).

## 5. Chronological Study Flow
- **Before This:** [← 13. Academic Session 5 - Python Functions and File Handling](../13_2026-09-11_Academic_Academic-Session-5-Python-Functions-and-File-Handling/links.md)
- **After This:** [15. Academic Session 7 - Probability Basics for Data Science →](../15_2026-09-13_Academic_Academic-Session-7-Probability-Basics-for-Data-Science/links.md)
