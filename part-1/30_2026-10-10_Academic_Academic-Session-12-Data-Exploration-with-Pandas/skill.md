# Skill Analysis (`skill.md`) — 30. Academic Session 12 - Data Exploration with Pandas

- **Date:** 10 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-10`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **Transcript Coverage:** 33,684 characters

## 1. Core Topics & Concepts Covered
- Introduction to Pandas Data Filtering and Column Selection
- Basic Dataset Operations
- Single Condition Filtering
- Multiple Condition Filtering
- Range-Based Filtering
- Using isin() for Multiple Values
- String-Based Filtering
- Row and Column Selection Combined
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_171870_1hkrEQDL8s2RWqDb7QDhwZIb_cv8mrHIZ.ipynb` (34 cells)
**Libraries / Imports:** `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
import pandas as pd
import numpy as np

students = pd.DataFrame({
    "Student_ID": [101, 102, 103, 104, 105, 106, 107, 108, 109, 110],
    "Name": [
        "Rahul", "Priya", "Amit", "Sneha", "Rohan",
        "Neha", "Arjun", "Pooja", "Karan", "Meera"
    ],
    "Branch": [
        "CSE", "ECE", "C
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- `df.loc[a:b]` is label-based and **inclusive** of `b`; `df.iloc[a:b]` is integer-position-based and **exclusive** of `b`!
- `df.loc` does NOT support negative integer indexing unless `-1` is an actual index label.
- Many Pandas methods (`dropna`, `fillna`, `drop`, `rename`) return a new DataFrame unless `inplace=True` or reassigned.
- `df.shape` and `df.dtypes` are attributes (no `()`); `df.info()` and `df.describe()` are methods (need `()`).

## 4. Key Session Takeaways
- Always enclose multiple conditions in parentheses when combining filters
- Use `&` for AND, `|` for OR, and `!=` for NOT operations in pandas (not Python's built-in keywords)
- The `.str.` accessor is required for string operations on columns
- `.isin()` provides a cleaner alternative to multiple OR conditions
- The `.loc[]` method enables efficient combined row and column filtering in a single operation

## 5. Chronological Study Flow
- **Before This:** [← 29. Program Coordinator Connect](../29_2026-10-09_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [31. Academic Session 13 - Data Visualisation with Matplotlib →](../31_2026-10-11_Academic_Academic-Session-13-Data-Visualisation-with-Matplotlib/links.md)
