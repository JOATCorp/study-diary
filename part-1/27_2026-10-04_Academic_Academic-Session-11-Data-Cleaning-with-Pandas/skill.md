# Skill Analysis (`skill.md`) — 27. Academic Session 11 - Data Cleaning with Pandas

- **Date:** 4 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-04`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **Transcript Coverage:** 38,713 characters

## 1. Core Topics & Concepts Covered
- Overview of Pandas Data Manipulation and Missing Data Handling
- Key Topics Covered
- 1. Data Extraction and Column Selection
- 2. Loc and Iloc Indexing Methods
- 3. Data Aggregation Functions
- 4. Counting with Python Dictionary (Alternative Approach)
- 5. Sorting Data
- 6. Missing Data (NaN/Null) Detection and Handling

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_170447_1ymSQN7xs_vqa24yawEe-iaDrg4NVc4Ko.ipynb` (49 cells)
**Libraries / Imports:** `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
import pandas as pd
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- `df.loc[a:b]` is label-based and **inclusive** of `b`; `df.iloc[a:b]` is integer-position-based and **exclusive** of `b`!
- `df.loc` does NOT support negative integer indexing unless `-1` is an actual index label.
- Many Pandas methods (`dropna`, `fillna`, `drop`, `rename`) return a new DataFrame unless `inplace=True` or reassigned.
- `df.shape` and `df.dtypes` are attributes (no `()`); `df.info()` and `df.describe()` are methods (need `()`).

## 5. Chronological Study Flow
- **Before This:** [← 26. Program Coordinator Connect](../26_2026-10-03_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [28. Tutorial Session →](../28_2026-10-06_Tutorial_Tutorial-Session/links.md)
