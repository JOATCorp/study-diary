# 16. Tutorial Session - 13

- **Session ID:** `176229`
- **Date & Time:** 17 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-17`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Overview of Machine Learning Concepts and Decision Tree Implementation

This lecture provided a comprehensive review of supervised learning concepts, with a focus on decision trees, confusion matrices, and practical hands-on implementation.

## Machine Learning Hierarchy

- **Supervised Learning**: Divided into two main categories
  - Regression: Linear Regression
  - Classification: Logistic Regression, Decision Trees, Random Forest
- **Unsupervised Learning**: Yet to be covered
- Note: Decision Trees and Random Forest support both regression and classification tasks

## Decision Trees: Core Concepts

### Definition and Structure
- A decision tree is a flowchart-like structure that makes decisions by asking sequential yes/no questions
- **Real-world example**: Loan approval process checks income → credit score → final decision
- **Components**:
  - **Root Node**: Initial question/condition
  - **Decision Nodes**: Intermediate questions
  - **Branches**: Paths based on answers
  - **Leaf Nodes**: Final outcomes/decisions

### Three Critical Concepts

**1. Entropy**
- Measures how mixed or impure the data is
- Range: 0 to 1
  - Entropy = 0: Pure data (clear decision)
  - Entropy = 1: Maximum confusion (50-50 split)
- Lower entropy indicates better data purity and easier decision-making
- Example: If 90% prefer destination A and 10% prefer B, entropy is low (good); if 50-50 split, entropy is high (confusing)

**2. Information Gain**
- Identifies which question/feature reduces confusion the most
- Determines which feature becomes the root node or next decision point
- Higher information gain = more important feature for splitting
- Selection criterion: Feature with highest information gain reduces impurity most effectively

**3. Gini Impurity (Gini Index)**
- Similar purpose to entropy but different formula
- Range: 0 to 0.5
- Both measure impurity in data
- **Key Differences**:
  - Gini Index: Splits on lowest Gini impurity
  - Entropy: Splits on highest information gain
  - Gini Index is computationally faster than entropy
  - Gini Index is more commonly used in practice

## Confusion Matrix: Understanding Model Performance

### Structure and Components
- **Actual vs Predicted**: Matrix compares true labels against model predictions
- **Four Outcomes**:
  - **True Positive (TP)**: Correctly predicted positive (spam predicted as spam)
  - **True Negative (TN)**: Correctly predicted negative (not spam predicted as not spam)
  - **False Positive (FP)**: Incorrectly predicted positive (not spam predicted as spam)
  - **False Negative (FN)**: Incorrectly predicted negative (spam predicted as not spam)

### Key Performance Metrics

**Accuracy**
- Formula: (TP + TN) / (TP + TN + FP + FN)
- Represents overall correctness of predictions
- **Limitation**: Unreliable with imbalanced datasets
  - Example: 950 genuine and 50 fraudulent transactions; predicting all as genuine gives 95% accuracy but is a poor model

**Precision**
- Formula: TP / (TP + FP)
- Answers: "Of positive predictions, how many were correct?"

**Recall (Sensitivity)**
- Formula: TP / (TP + FN)
- Answers: "Of actual positives, how many did we find?"

### Critical Insight on Imbalanced Data
- Accuracy can be misleading with imbalanced datasets
- Use Precision and Recall instead to evaluate model performance accurately
- Classification Report: Provides comprehensive metrics in one place

## Linear Regression Assumptions

Understanding assumptions helps identify when linear regression is appropriate:

1. **Linearity**: Linear relationship between independent and dependent variables
2. **Independence of Errors**: Errors should not depend on each other
3. **Homoscedasticity**: Constant variance of residuals across all levels
4. **Normality of Errors**: Errors should follow normal distribution
5. **No Multicollinearity**: Independent variables should not be correlated with each other

### Multicollinearity Issue
- Occurs when independent variables are highly correlated
- **Consequence**: Unstable coefficient estimates
- **Example**: House price prediction where square footage, area, and dimensions are related
- **Solution**: Variance Inflation Factor (VIF) helps identify and remove problematic correlated variables

## Practical Hands-On: Decision Tree Implementation

### Dataset: Heart Disease Prediction
- **Target Variable**: 0 (no heart disease) or 1 (has heart disease)
- **Problem Type**: Binary Classification
- **Features**: Age, sex, chest pain, blood pressure, and other medical indicators

### Implementation Steps
1. Load and explore dataset
2. Handle missing values and duplicates
3. Identify and treat outliers
4. Apply label encoding where needed
5. Build Decision Tree Classifier
6. Evaluate using accuracy and classification report

### Hyperparameter Tuning
- Adjusting parameters like `max_depth` and `criterion` to optimize model performance
- Not about finding single correct values, but optimizing for best accuracy
- Example: `max_depth = 5` and `random_state = 42` are configurable parameters

## Key Takeaways

- Decision trees work by recursively splitting data to minimize impurity (entropy/Gini Index)
- Information gain guides feature selection for splits
- Confusion matrix provides detailed insight into classification performance beyond simple accuracy
- Accuracy alone is insufficient for imbalanced datasets; use Precision and Recall
- Understanding linear regression assumptions prevents model misuse
- Hands-on practice with real datasets reinforces theoretical concepts
- Interactive tools and simulators enhance learning effectiveness
