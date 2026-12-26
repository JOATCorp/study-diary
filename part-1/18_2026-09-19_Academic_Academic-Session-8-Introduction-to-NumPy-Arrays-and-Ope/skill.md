# Skill Analysis (`skill.md`) — 18. Academic Session 8 - Introduction to NumPy - Arrays and Operations

- **Date:** 19 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-19`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **Transcript Coverage:** 35,581 characters

## 1. Core Topics & Concepts Covered
- Introduction to NumPy and Numerical Arrays
- Overview of NumPy
- Key Differences: Python Lists vs. NumPy Arrays
- Python Lists
- NumPy Arrays
- Converting Lists to NumPy Arrays
- Element-Wise Operations
- Indexing in NumPy Arrays
- Standard Indexing
- Negative Indexing
- 2D NumPy Arrays (Matrices)
- Creating Arrays with Built-in Functions
- np.zeros() and np.ones()
- np.arange()

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_165907_1vmL9B3h8YKwdDTB4QRG_5k_bOnMq1brf.ipynb` (50 cells)
**Libraries / Imports:** `import numpy as np`

**Sample Code Block from Class Notebook:**
```python
import numpy as np
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- NumPy arrays are homogeneous — mixing `int` and `float`/`str` upcasts all elements to one dtype.
- Array slicing creates a **view** (modifying slice mutates original unless `.copy()` is used!).
- `axis=0` operates down rows (per column); `axis=1` operates across columns (per row).
- Broadcasting shape compatibility: dimensions must match or one must be `1`.

## 5. Chronological Study Flow
- **Before This:** [← 17. Program Coordinator Connect](../17_2026-09-18_Connect_Program-Coordinator-Connect/links.md)
- **After This:** [19. Masterclass 1 : Introduction to Autonomous Vehicles →](../19_2026-09-20_Masterclass_Masterclass-1-Introduction-to-Autonomous-Vehicles/links.md)
