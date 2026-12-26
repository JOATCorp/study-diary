# Skill Analysis (`skill.md`) — 15. Academic Session 22 - Classification Metrics and Model Comparison

- **Date:** 15 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-15`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 4,765 characters

## 1. Core Topics & Concepts Covered
- Classification Metrics and Decision Tree Implementation
- Overview
- Dataset Preparation and Exploration
- Train-Test Split with Stratification
- Decision Tree Model Creation and Configuration
- Model Training and Prediction
- Classification Metrics and Evaluation
- Confusion Matrix Components
- Key Performance Metrics
- Classification Report
- Important Considerations
- Code Imports Summary

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_176227_1dRGOyqeVYgkME3nU411o__vpwcjGWPGo.ipynb` (35 cells)
**Notebook Sections:** `Linkedin: https://www.linkedin.com/in/aditya-jain-iit-bombay/`
**Libraries / Imports:** `from sklearn import tree`, `from sklearn.metrics import accuracy_score`, `from sklearn.metrics import classification_report`, `from sklearn.metrics import confusion_matrix`, `from sklearn.model_selection import train_test_split`, `from sklearn.tree import DecisionTreeClassifier`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`

**Sample Code Block from Class Notebook:**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.metrics import classification_report
from sklearn import tree
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Confusion matrix layout: `TP`, `FP` (Type I error / False Alarm), `FN` (Type II error / Miss), `TN`.
- `Precision = TP / (TP + FP)` (how reliable positive flags are); `Recall = TP / (TP + FN)` (how few positives were missed); `F1 = 2*P*R / (P + R)`.
- Accuracy is misleading on **imbalanced classes**; inspect PR-AUC vs ROC-AUC (`ROC` plots `TPR` vs `FPR`).

## 5. Chronological Study Flow
- **Before This:** [<- 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees](../14_2026-11-14_Academic_Academic-Session-21-Random-Forests-Stronger-Predictions/links.md)
- **After This:** [16. Tutorial Session - 13 ->](../16_2026-11-17_Tutorial_Tutorial-Session-13/links.md)
