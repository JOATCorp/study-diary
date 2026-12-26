# Skill Analysis (`skill.md`) — 10. Academic Session 20 - Decision Trees - How They Work and When to Use Them

- **Date:** 7 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-07`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,040 characters

## 1. Core Topics & Concepts Covered
- Decision Trees: Classification, Splitting, and Implementation
- Overview
- Classification vs Regression Review
- Decision Tree Fundamentals
- What is a Decision Tree?
- Key Terminologies
- Core Principle of Decision Trees
- Practical Example: Animal Classification
- Data Splitting Logic
- Example Dataset
- Decision Tree Splitting Process
- Gini Impurity
- Definition
- Gini Formula
- Example Calculations
- Weighted Gini (Gini Split)

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_174613_1LkaTjP8oOWJuxPEzCmOJ_Sq2I6KEdZtb.ipynb` (28 cells)
**Notebook Sections:** `Recap` · `Information Gain and Gini Impurity`
**Libraries / Imports:** `from sklearn.model_selection import train_test_split`, `from sklearn.tree import DecisionTreeClassifier`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
# 1- Classificaiton - predicting a category
# 2- Regression --> predicting a numerical value
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Splitting criteria: Gini Impurity (`1 - sum(p_i^2)`) vs Entropy (`-sum(p_i log2 p_i)`); lower impurity / higher Information Gain wins.
- Unconstrained decision trees easily **overfit** (`max_depth=None`); control via `max_depth`, `min_samples_split`, `min_samples_leaf`.
- Decision trees are scale-invariant (monotonic transformations / StandardScaler generally aren't needed for splits).

## 5. Chronological Study Flow
- **Before This:** [<- 09. Revisiting: Introduction to Autonomous Vehicles](../09_2026-11-06_Revisiting-Masterclass_Revisiting-Introduction-to-Autonomous-Vehicles/links.md)
- **After This:** [11. Tutorial Session - 12 ->](../11_2026-11-10_Tutorial_Tutorial-Session-12/links.md)
