# Skill Analysis (`skill.md`) — 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees

- **Date:** 14 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-14`)
- **Session Type:** `Academic` (Exam-Tested (Core))
- **Instructor / Host:** Aditya Jain
- **AI Summary Coverage:** 5,906 characters

## 1. Core Topics & Concepts Covered
- Overview of Evaluation Metrics, Classification Performance, and Random Forest
- Introduction to Model Evaluation
- Confusion Matrix and Classification Terms
- Four Key Terms:
- Evaluation Metrics for Classification Models
- Accuracy
- Precision
- Recall
- F1 Score
- Class Imbalance Problem
- Random Forest - Ensemble Learning Approach
- Concept of Ensemble Learning
- Decision Tree vs. Random Forest
- How Random Forest Works
- Bagging (Bootstrap Aggregating)
- Key Takeaways

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_176225_1B8yyF2N7dxQoiCeaHnxQ58G-yBGtUvUr.ipynb` (20 cells)

**Sample Code Block from Class Notebook:**
```python
# total = 10
# correct = 7
# incorrect = 3
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- Random Forest = **Bagging** (bootstrap sampling with replacement) + **Feature Randomness** (`max_features` per split) to decorrelate trees and reduce **variance**.
- Out-of-Bag (OOB) samples (~36.8% unused per tree) act as built-in validation.
- Feature importance can be biased toward high-cardinality continuous features; permutation importance is more reliable.

## 4. Key Session Takeaways
- Evaluation metrics (accuracy, precision, recall, F1 score) are fundamental to assessing model performance throughout your career
- Understanding confusion matrix and the four classification outcomes (TP, TN, FP, FN) is essential
- Random forest improves upon single decision trees by combining multiple diverse trees through bootstrap sampling and random feature selection
- Ensemble learning provides more stable and robust predictions compared to single models
- Different metrics serve different purposes depending on the business problem and the cost of different types of errors

## 5. Chronological Study Flow
- **Before This:** [<- 13. Revisiting Masterclass: Sensors and Activation](../13_2026-11-13_Revisiting-Masterclass_Revisiting-Masterclass-Sensors-and-Activation/links.md)
- **After This:** [15. Academic Session 22 - Classification Metrics and Model Comparison ->](../15_2026-11-15_Academic_Academic-Session-22-Classification-Metrics-and-Model-Co/links.md)
