# 07. Tutorial Session - 11

- **Session ID:** `174608`
- **Date & Time:** 3 Nov 2026, 6:30 pm – 8:00 pm (`2026-11-03`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-2 (`recommended`)

---

## Shared Session Notes & Links

[Colab file link](https://colab.research.google.com/drive/1lcbd0GRsokhVZWCfTszdzfaMM0jQsGE6?usp=sharing)

---

## Official LMS AI Summary

### Linear Regression Model Implementation and Data Encoding

This session covered the practical implementation of linear regression on an insurance dataset with a focus on data preprocessing, encoding techniques, and model evaluation metrics.

## Overview of the Session

The instructor reviewed the linear regression hands-on project from the previous session, where the insurance dataset (containing features like age, sex, BMI, children, and smoker status) was preprocessed and cleaned to 851 rows with 13 columns. The main objective is to predict insurance charges using linear regression.

## Data Encoding

**What is Encoding?**
- Encoding is the process of converting non-numeric (object/text) data into numerical format so that machine learning models can process it
- Identified columns requiring encoding: sex, smoker, and region (all object data types)

**Types of Encoding:**

- **Label Encoding**: Converts categorical values into numbers based on alphabetical order
  - Example: Female → 0, Male → 1 (F comes before M alphabetically)
  - Example: No → 0, Yes → 1 (N comes before Y alphabetically)
  - Use case: When there is no inherent order in the data
  - Implementation: Using `LabelEncoder()` from scikit-learn with `fit_transform()` method

- **Ordinal Encoding**: Assigns numbers based on a specific order where sequence matters
  - Example: Educational levels (Preschool → 0, School → 1, High School → 2, Engineering → 3)
  - Use case: When data has a hierarchical or sequential relationship
  - Note: Order must be manually specified

- **One-Hot Encoding**: Creates separate binary columns for each unique category
  - Example: City column (Bangalore, Delhi, Chennai, Kashmir) becomes 4 separate columns
  - Use case: When there are no implicit relationships between categories
  - Limitation: Increases data dimensionality

**Implementation Code:**
```python
from sklearn.preprocessing import LabelEncoder
for i in df.columns:
    if df[i].dtype == 'object':
        df[i] = LabelEncoder().fit_transform(df[i])
```

## Data Splitting for Model Training and Testing

**Conceptual Framework (Classroom Analogy):**
- Imagine an instructor with 10 questions total
- First 8 questions are for study/preparation phase
- Last 2 questions are reserved for the exam

**The Four Components:**
- **X_train**: Independent features for training (8 questions) - Features used during the learning phase
- **y_train**: Target values for training (8 answers) - Correct answers provided during learning
- **X_test**: Independent features for testing (2 questions) - Features for evaluation
- **y_test**: Target values for testing (2 answers) - Actual values to compare predictions against

**Train-Test Split Implementation:**
```python
from sklearn.model_selection import train_test_split
X = df.drop(columns=['charges'])  # All columns except target
y = df['charges']  # Target column
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

- **test_size=0.2**: Allocates 20% of data for testing and 80% for training (optimal ratio)
- **random_state**: Ensures consistent data split across multiple runs; same number always produces identical splits

## Model Training and Prediction

**Training Phase:**
```python
from sklearn.linear_model import LinearRegression
lr = LinearRegression()
lr.fit(X_train, y_train)  # Training with questions and answers
```

**Prediction Phase:**
```python
y_predict = lr.predict(X_test)  # Only pass questions (X_test), not answers
```

## Model Evaluation Metrics

**R-Squared (R²) Score:**
- Represents the proportion of variance explained by the model
- Range: 0 to 1 (or can be negative for poor models)
- Interpretation: Closer to 1 is better (higher values indicate better fit)
- Example: R² = 0.95 means 95% of variance in target variable is explained by the model

**Mean Absolute Error (MAE):**
- Calculates average absolute difference between predicted and actual values
- Formula: |Actual - Predicted|
- Interpretation: Lower values are better; represents average prediction error in original units
- Example: MAE = 5 lakhs means average error is 5 lakhs

**Mean Squared Error (MSE):**
- Squares the errors to eliminate negative values
- Formula: (Actual - Predicted)²
- Makes larger errors more significant
- Interpretation: Lower values are better

**Root Mean Squared Error (RMSE):**
- Takes the square root of MSE to return to original units
- Most accurate and commonly used metric
- Formula: √[Mean of (Actual - Predicted)²]
- Interpretation: Lower values are better

**Implementation:**
```python
from sklearn.metrics import r2_score, mean_absolute_error, mean_squared_error
import numpy as np

r2 = r2_score(y_test, y_predict)
mae = mean_absolute_error(y_test, y_predict)
mse = mean_squared_error(y_test, y_predict)
rmse = np.sqrt(mse)
```

## Visualization of Regression Line

**Regression Plot:**
```python
import seaborn as sns
sns.regplot(x=y_predict, y=y_test)
plt.show()
```
- Displays the best-fit line through the data points
- Visual representation of model's ability to capture the relationship between variables

## Model Performance Concepts

**Good Fit:**
- High accuracy on training data and maintained accuracy on test data
- Indicates the model has learned the underlying pattern

**Overfitting:**
- High accuracy on training data but low accuracy on test data
- Model memorized training data rather than learning patterns
- Does not generalize well to new data

**Underfitting:**
- Low accuracy on both training and test data
- Model is too simple to capture the relationship

## Practical Exercise

Students were given a hands-on task to implement the same linear regression process using "claim amount" as the target variable instead of "charges" to practice the complete workflow independently.
