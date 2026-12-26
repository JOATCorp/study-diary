# Skill Analysis (`skill.md`) — 23. Academic Session 10 - Introduction to Pandas - Data Frames and Series

- **Date:** 27 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-27`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **Transcript Coverage:** 42,707 characters

## 1. Core Topics & Concepts Covered
- Introduction to Pandas and Working with Tabular Data
- Overview
- What is Structured Data?
- Introduction to Pandas
- What is Pandas?
- Key Difference from NumPy
- Creating and Loading Data Frames
- Creating a Data Frame from a Dictionary
- Loading from a CSV File
- Creating a CSV File Programmatically
- Understanding Data Frame Components
- Basic Data Exploration Functions
- head() and tail()
- shape

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_169662_1aCI4HJpo_L17sOA9RsDgiqay8SJgYi8n.ipynb` (60 cells)
**Notebook Sections:** `Pandas`
**Libraries / Imports:** `from google.colab import files`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
| Student_ID | Name  | Branch | Marks | Attendance |
| ---------- | ----- | ------ | ----: | ---------: |
| 101        | Rahul | CSE    |    85 |         92 |
| 102        | Priya | ECE    |    78 |         88 |
| 103        | Amit  | CSE    |    91 |         95 |
| 104        | Sneha | IT     |    
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- `df.loc[a:b]` is label-based and **inclusive** of `b`; `df.iloc[a:b]` is integer-position-based and **exclusive** of `b`!
- `df.loc` does NOT support negative integer indexing unless `-1` is an actual index label.
- Many Pandas methods (`dropna`, `fillna`, `drop`, `rename`) return a new DataFrame unless `inplace=True` or reassigned.
- `df.shape` and `df.dtypes` are attributes (no `()`); `df.info()` and `df.describe()` are methods (need `()`).

## 4. Key Session Takeaways
- **Colon notation**: `:` represents "all" (all rows or all columns)
- **List syntax**: Square brackets `[]` for multiple column selection
- **Label vs. position**: loc uses labels (row indices, column names); negative indexing not supported with loc
- **Flexible ordering**: Columns can be selected in any order
- **Practice importance**: Mastering these concepts requires consistent practice and application

## 5. Chronological Study Flow
- **Before This:** [← 22. Academic Session 9 - NumPy for Data Manipulation](../22_2026-09-26_Academic_Academic-Session-9-NumPy-for-Data-Manipulation/links.md)
- **After This:** [24. Tutorial Session →](../24_2026-09-29_Tutorial_Tutorial-Session/links.md)
