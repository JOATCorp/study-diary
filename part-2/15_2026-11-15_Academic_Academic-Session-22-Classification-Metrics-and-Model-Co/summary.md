# 15. Academic Session 22 - Classification Metrics and Model Comparison

- **Session ID:** `176227`
- **Date & Time:** 15 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-15`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1dRGOyqeVYgkME3nU411o__vpwcjGWPGo?usp=sharing

---

## Official LMS AI Summary

### Classification Metrics and Decision Tree Implementation

## Overview
This lecture covers the practical implementation of decision tree classification models with a focus on evaluation metrics. The session combines theoretical understanding with hands-on coding, including data preprocessing, model training, predictions, and comprehensive performance evaluation.

## Dataset Preparation and Exploration

- **Data Type Identification**: The dataset is classification-based (placement data with placed/unplaced target variable)
- **Data Analysis Methods**:
  - Use `.head()` to view first five rows
  - Use `.shape` to determine dataset dimensions
  - Use `.info()` for consolidated information including null values and data types
  - Use `.value_counts()` to identify class distribution
  - Use `.value_counts(normalize=True)` to calculate class proportions as percentages (industrial-standard approach)

- **Feature vs Target Separation**:
  - Features (X): Study hours and attendance
  - Target (Y): Placement status
  - Index should never be included as a feature since it adds no descriptive value
  - X is a pandas DataFrame; Y is a pandas Series

## Train-Test Split with Stratification

- **Basic Split**: Use `train_test_split()` with `test_size=0.25` for 25% test data
- **Key Parameters**:
  - `random_state=42`: Enables reproducible results across multiple runs
  - `stratify=y`: Maintains the same class proportion in both train and test sets as the original dataset, preventing random imbalance
  - Example: If original data is 40% positive and 60% negative, stratified split preserves this ratio in both sets
- **Output Dimensions**: Train and test sets split accordingly (e.g., 12×2 features for training, 4×2 for testing)

## Decision Tree Model Creation and Configuration

- **Model Initialization**: `DecisionTreeClassifier(random_state=42, max_depth=4, criterion='gini')`
- **Hyperparameter Explanation**:
  - `criterion='gini'`: Uses Gini impurity for selecting optimal splits
  - `max_depth=4`: Limits tree to maximum of 4 levels
  - `random_state=42`: Ensures reproducibility

- **Purpose of max_depth**:
  - Prevents overfitting by limiting model complexity
  - Without depth restrictions, trees create increasingly specific branches
  - Excessive branching leads to memorization of noise rather than learning general patterns
  - More levels = more specific conditions = higher risk of overfitting

## Model Training and Prediction

- **Training**: `model.fit(X_train, y_train)` - Trains the model on training data
- **Prediction**: `y_pred = model.predict(X_test)` - Generates predictions only on test data (X_test, never y_test)
- **Output**: Returns predicted class labels (e.g., 'no', 'yes', 'no', etc.)

## Classification Metrics and Evaluation

### Confusion Matrix Components
- **True Positives (TP)**: Correctly predicted positive cases
- **True Negatives (TN)**: Correctly predicted negative cases
- **False Positives (FP)**: Incorrectly predicted as positive
- **False Negatives (FN)**: Incorrectly predicted as negative
- **Access via**: `from sklearn.metrics import confusion_matrix`

### Key Performance Metrics

- **Accuracy**: (TP + TN) / (TP + TN + FP + FN)
  - Measures overall correctness of predictions
  - Calculated using `accuracy_score(y_test, y_pred)`

- **Precision**: TP / (TP + FP)
  - Measures accuracy of positive predictions
  - Indicates how many predicted positives were actually correct

- **Recall**: TP / (TP + FN)
  - Measures coverage of actual positive cases
  - Indicates what proportion of actual positives were correctly identified

- **F1 Score**: 2 × (Precision × Recall) / (Precision + Recall)
  - Harmonic mean of precision and recall
  - Useful when classes are imbalanced

### Classification Report
- Use `classification_report(y_test, y_pred)` to get precision, recall, and F1 score for each class simultaneously
- Provides class-wise performance metrics in a single output
- Eliminates need for manual metric calculation

## Important Considerations

- **Defining Positive and Negative**: Always establish what constitutes positive vs negative outcome before error analysis
- **Error Types Depend on Definition**: 
  - Same prediction error can be classified differently based on positive/negative definition
  - False Positive: Model predicts positive when actual is negative
  - False Negative: Model predicts negative when actual is positive
- **Model Evaluation Purpose**: To understand how accurately the model makes predictions on unseen data

## Code Imports Summary
Essential libraries: Pandas, NumPy, Matplotlib (data analytics); DecisionTreeClassifier (model); train_test_split (data splitting); accuracy_score, classification_report (metrics); confusion_matrix (error analysis)
