# 14. Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees

- **Session ID:** `176225`
- **Date & Time:** 14 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-14`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1B8yyF2N7dxQoiCeaHnxQ58G-yBGtUvUr?usp=sharing

---

## Official LMS AI Summary

### Overview of Evaluation Metrics, Classification Performance, and Random Forest

## Introduction to Model Evaluation

When creating machine learning models, it is essential to validate and evaluate their performance. **Evaluation metrics** serve as performance measures to understand the quality and effectiveness of a model. Rather than just knowing the percentage of correct predictions, we need to understand the types of mistakes the model makes and categorize different error scenarios.

## Confusion Matrix and Classification Terms

A **confusion matrix** is a representation that segregates different types of mistakes a model makes by showing all possible combinations of actual vs. predicted values for binary classification problems.

### Four Key Terms:

- **True Positive (TP)**: Actual positive and predicted positive (correctly identified positive case)
- **True Negative (TN)**: Actual negative and predicted negative (correctly identified negative case)
- **False Positive (FP)**: Actual negative but predicted positive (incorrectly predicted as positive)
- **False Negative (FN)**: Actual positive but predicted negative (incorrectly predicted as negative)

**Example Use Case**: In disease prediction, True Positive means the model correctly predicted the patient has the disease, while False Negative means the model missed identifying a patient who actually has the disease.

## Evaluation Metrics for Classification Models

### Accuracy
- **Definition**: Percentage of total predictions that were correct
- **Formula**: (TP + TN) / (TP + TN + FP + FN)
- **Limitation**: Accuracy alone is insufficient, especially when dealing with imbalanced classes (where one class significantly outnumbers another)

### Precision
- **Definition**: Of all positive predictions made, how many were actually correct?
- **Formula**: TP / (TP + FP)
- **Use Case**: Prefer precision when you need to reduce false positives
- **Example**: In email spam detection, precision measures what percentage of emails marked as spam are actually spam

### Recall
- **Definition**: Of all actual positive cases, how many did the model correctly identify?
- **Formula**: TP / (TP + FN)
- **Use Case**: Prefer recall when you need to reduce false negatives
- **Example**: In disease detection, recall measures what percentage of actual disease cases were correctly identified

### F1 Score
- **Definition**: Harmonic mean of precision and recall, providing a balanced combination of both metrics
- **Formula**: 2 × (Precision × Recall) / (Precision + Recall)
- **Importance**: Useful when you need to consider both precision and recall equally

## Class Imbalance Problem

When one class is significantly more frequent than another (e.g., 99% genuine transactions vs. 1% fraudulent transactions), high accuracy alone is misleading. A model could achieve 99% accuracy by always predicting the majority class while missing all fraud cases. This is why precision, recall, and F1 score become critical evaluation metrics.

## Random Forest - Ensemble Learning Approach

### Concept of Ensemble Learning

**Ensemble learning** combines multiple machine learning models together to predict a final outcome, similar to seeking multiple opinions before making a decision. This approach is more robust than relying on a single model.

### Decision Tree vs. Random Forest

| Aspect | Decision Tree | Random Forest |
|--------|--------------|---------------|
| Number of Trees | Uses one tree | Uses multiple trees |
| Model Predictions | One model makes prediction | Multiple models make predictions |
| Sensitivity | Highly sensitive to training data | Comparatively more stable |
| Training Speed | Faster to train | Slower to train |
| Overfitting Risk | Higher | Lower |

### How Random Forest Works

**Bootstrap Sampling**
- Randomly select observations from the original dataset **with replacement**
- This means the same data point can be picked multiple times
- Create multiple different samples for different decision trees

**Training Process**
- Train separate decision trees on each bootstrap sample
- Each tree considers only a **random subset of features** at each split
- This ensures diversity among trees—each tree learns slightly different patterns

**Feature Selection**
- Unlike traditional decision trees that consider all features, random forest randomly selects a subset of features for each split
- This random feature selection ensures that different trees focus on different aspects of the data
- Example: Tree 1 might use features 2, 5, 6; Tree 2 might use features 1, 3, 4; Tree 3 might use features 8, 9, 10

**Combining Predictions**
- For **classification problems**: Use majority voting to determine the final class
- For **regression problems**: Use average (or other aggregation methods) of predictions from all trees

### Bagging (Bootstrap Aggregating)

**Definition**: Combination of bootstrapping and aggregation
- **Bootstrapping**: Creating different samples from the original dataset using sampling with replacement
- **Aggregation**: Combining predictions from different models

**Random Forest as an Example of Bagging**: Random forest implements bagging by first bootstrapping data samples and then aggregating predictions from multiple decision trees trained on these samples.

## Key Takeaways

- Evaluation metrics (accuracy, precision, recall, F1 score) are fundamental to assessing model performance throughout your career
- Understanding confusion matrix and the four classification outcomes (TP, TN, FP, FN) is essential
- Random forest improves upon single decision trees by combining multiple diverse trees through bootstrap sampling and random feature selection
- Ensemble learning provides more stable and robust predictions compared to single models
- Different metrics serve different purposes depending on the business problem and the cost of different types of errors
