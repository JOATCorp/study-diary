# Module Wrap-up: Hands-On Predictive Modelling Practice - Subjective

- **Assignment ID:** `87612`
- **Lecture:** Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice
- **LMS Status:** `Continue practice` (Practice Mode)

---

Problem Statement:

You are a junior data scientist at a college placement cell. The cell keeps past records of study hours, attendance, previous marks, internships and whether each student was placed. The placement officer wants a predictive model that flags students likely to be placed, so others get support early. Before anyone relies on it, the team needs proof of how often it is right on students it has never seen.

Your task: Complete the Python program that trains a logistic regression model to predict placement and reports its test accuracy.

Use the 20 records already typed into the Starter Code. Use Pandas and scikit-learn only.

Columns in the data dictionary, all whole numbers:

study_hours: hours the student studied.

attendance: the student's attendance in percent.

previous_marks: the student's earlier marks.

internship: 1 means the student did an internship, 0 means no.

placed: the target, where 1 means placed and 0 means not placed.

Key Terms:

X and y: the features and the target that you build in Task 1.

results: the data frame you build in Task 4, with the columns actual, predicted and correct.

accuracy: the share of test predictions the model gets right, which you compute in Task 5.

Tasks:

Task 1: Separate the features and the target. Put the four feature columns in X and the placed column in y. Remove the target column instead of typing every feature name.

Task 2: Split the data into training and testing sets. Keep 20% of the rows for testing, use a random state of 42, and stratify on y. Print both feature shapes with the labels shown under Output.

Task 3: Train a logistic regression model. Create the model with its default settings and train it on the training data only.

Task 4: Predict and compare. Predict the placement of the test students. Build results with the actual values, the predicted values and a correct column that is True when they match, then print it.

Task 5: Measure the accuracy. Compute the test accuracy and print it rounded to 2 decimal places, after the label Accuracy:.

Bonus (Optional): Score two new students. Print the placement probability, rounded to 2 decimal places, for two new students. The first studied 5 hours with 78 attendance, 70 previous marks and an internship. The second studied 4 hours with 70 attendance, 64 previous marks and no internship.

Output:

Your answer is the completed Python program. When it runs, it prints the two shapes, the results data frame and the accuracy.

Expected output for the sample input:

Training shape: (16, 4)
Testing shape: (4, 4)
    actual  predicted  correct
14       0          1    False
6        0          0     True
5        1          1     True
11       1          1     True
Accuracy: 0.75

Why: the student at index 14 was not placed but is predicted as placed, so 3 of the 4 test predictions are right.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code below.

Starter Code:

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

data = {
    "study_hours":    [2, 7, 4, 8, 1, 6, 3, 9, 5, 7, 2, 8, 4, 6, 7, 9, 5, 1, 6, 4],
    "attendance":     [60, 88, 72, 91, 55, 85, 65, 95, 78, 70, 62, 89, 74, 82, 86, 93, 80, 58, 76, 66],
    "previous_marks": [52, 81, 64, 86, 48, 77, 58, 90, 70, 74, 55, 84, 61, 79, 80, 88, 72, 50, 69, 63],
    "internship":     [0, 1, 0, 1, 0, 1, 0, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1, 0],
    "placed":         [0, 1, 0, 1, 0, 1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 1, 1, 0, 0, 0],
}
df = pd.DataFrame(data)

# TODO: Task 1 - build X (the four features) and y (the placed column).

# TODO: Task 2 - split with 20% for testing, random state 42, stratify on y,
#       then print "Training shape:" and "Testing shape:" with the feature shapes.

# TODO: Task 3 - create a logistic regression model and train it on the training data.

# TODO: Task 4 - predict on the test features, build results with actual,
#       predicted and correct columns, and print results.

# TODO: Task 5 - compute the accuracy and print "Accuracy:" with it rounded to 2 places.
