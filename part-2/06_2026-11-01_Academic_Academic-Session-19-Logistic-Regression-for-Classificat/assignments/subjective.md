# Logistic Regression for Classification - Subjective

- **Assignment ID:** `85664`
- **Lecture:** Academic Session 19 - Logistic Regression for Classification
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python script that trains a logistic regression model on study hours and predicts pass or fail for the test rows.

You are a data scientist at an online tutoring company. Advisers want to flag students likely to fail, using only their weekly study hours. The result column is already encoded as fail = 0 and pass = 1.

2. Approach:

Load the sample data into a pandas DataFrame and print its shape.

Put study hours in X as a DataFrame and result in y as a Series.

Split the data with 25% as the test set and random_state=42.

Create a LogisticRegression model and train it on the training data.

Predict a class for every test row.

Print the training and test row counts, the test features and the predictions.

3. Expected Output:

Sample input (12 students):

data = {
    "study hours": [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5],
    "result":      [0,   0,   0,   0,   0,   1,   0,   1,   1,   1,   1,   1],
}

Expected output for that input:

(12, 2)
Training rows: 9 | Test rows: 3
    study hours
10          6.0
9           5.5
0           1.0
[1 1 0]

4. Starter Code:

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

data = {
    "study hours": [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5],
    "result":      [0,   0,   0,   0,   0,   1,   0,   1,   1,   1,   1,   1],
}

df = pd.DataFrame(data)
print(df.shape)

# TODO: separate the feature X and the target y

# TODO: split into X_train, X_test, y_train, y_test (25% test, random_state=42)

# TODO: create the LogisticRegression model and fit it on the training data

# TODO: predict the class of every test row and store it in predictions

# print("Training rows:", len(X_train), "| Test rows:", len(X_test))
# print(X_test)
# print(predictions)

Bonus (Optional):

Write a sigmoid function with NumPy and print its value for inputs -2, 0 and 2, rounded to 3 decimal places. Check that every value lies between 0 and 1 and that the middle one is 0.5. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
