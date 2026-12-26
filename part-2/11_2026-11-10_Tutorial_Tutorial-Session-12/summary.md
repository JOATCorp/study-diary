# 11. Tutorial Session - 12

- **Session ID:** `174616`
- **Date & Time:** 10 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-10`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

[Tutorial Session - 12 Colab file
](https://colab.research.google.com/drive/1kNUjI6spS0ELSAo7mOPaCT7qNtwZlhMK?usp=sharing)

---

## Official LMS AI Summary

### Logistic Regression and Bank Deposit Classification

## Overview
This lecture focused on implementing logistic regression for a practical classification problem using bank marketing data. The goal was to predict whether customers will subscribe to a term deposit based on their banking and personal information.

## Main Topics Covered

### 1. **Introduction to Logistic Regression**
- **Purpose**: Solves classification problems (yes/no, binary outcomes) in supervised machine learning
- **Key Concept**: Predicts the probability that an input belongs to a specific class
- **Why "Regression" in the Name**: Despite the name, it performs classification by converting continuous scores into probabilities (0 to 1) using the sigmoid function
- **Decision Boundary**: If probability > 0.5, assign to Class A; otherwise, Class B
- **Common Applications**: Email spam detection, loan approval/rejection, customer purchase prediction

### 2. **Data Loading and Preprocessing**
- **Data Source**: Bank marketing campaign dataset with 41,199 rows and multiple features
- **Handling CSV Format Issues**: 
  - Default separator is comma; if data uses semicolon, specify `sep=';'` parameter in `pd.read_csv()`
  - Always validate data loading by checking output format
- **Data Cleaning Steps**:
  - **Null Values**: Identified 76 null values (0.18% of data); removed using `df.dropna(inplace=True)`
  - **Duplicates**: Found 13 duplicate rows; removed using `df.drop_duplicates(inplace=True)`
  - **Outliers**: Visualized using box plots; decision to remove depends on data context (e.g., medical data is sensitive and requires careful handling)

### 3. **Data Encoding**
- **Objective**: Convert categorical (object) data to numerical format for model compatibility
- **Method**: Used `LabelEncoder` from sklearn
- **Process**: Applied encoding to all columns with object data type
- **Result**: All data successfully converted to numerical format for model training

### 4. **Model Implementation**
- **Required Imports**: `train_test_split`, `LogisticRegression` from sklearn
- **Feature Separation**:
  - **X (Independent Features)**: All columns except target variable (y)
  - **Y (Target Variable)**: Only the column indicating subscription decision
- **Train-Test Split**: 
  - 80% training data, 20% testing data
  - `random_state=42` ensures reproducibility
  - Follows the same format as linear regression

### 5. **Model Training and Prediction**
- **Training Phase**: `model.fit(X_train, Y_train)` - Fits the model to training data
- **Testing Phase**: `model.predict(X_test)` - Makes predictions on test data
- **Storage**: Predictions stored in `Y_pred` variable for evaluation

### 6. **Model Evaluation**
- **Classification vs. Regression Metrics**:
  - **For Regression Models**: Use R² score, Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE)
  - **For Classification Models**: Use Accuracy Score (NOT R² score - this is a common mistake)
- **Accuracy Achieved**: ~90% accuracy on the bank deposit prediction task
- **Important Note**: Using R² score for classification is incorrect; always use accuracy score for evaluating classification models

### 7. **Confusion Matrix (Not Yet Covered)**
- **Concept**: Foundation for understanding classification model performance
- **Related Metrics**: Precision, Recall, and Accuracy are derived from confusion matrix
- **When Covered**: Will be explained in upcoming tutorials after formal lecture coverage
- **Importance**: Essential for proper evaluation of classification models

## Key Takeaways

1. **Model Selection**: Choose logistic regression for binary classification problems; use appropriate evaluation metrics
2. **Data Preprocessing**: Always check for and handle null values, duplicates, and outliers before modeling
3. **Encoding Requirement**: Convert all categorical data to numerical format before training
4. **Train-Test Consistency**: Use same encoding and preprocessing on both training and testing data
5. **Metric Selection**: Never confuse regression and classification evaluation metrics
6. **Context Matters**: Data handling decisions (e.g., outlier removal) depend on domain knowledge and data characteristics
7. **Hands-On Practice**: Similar structure to linear regression makes logistic regression easier to implement with practice

## Recommended Practice
- Implement logistic regression on different datasets to strengthen understanding
- Review linear regression concepts as foundation for logistic regression
- Wait for confusion matrix lecture coverage for deeper evaluation insights
- Experiment with outlier removal to see impact on model performance
