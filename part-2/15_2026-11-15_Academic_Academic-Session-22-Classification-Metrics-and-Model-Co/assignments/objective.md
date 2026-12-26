# Classification Metrics and Model Comparison - Objective

- **Assignment ID:** `86173`
- **Lecture:** Academic Session 22 - Classification Metrics and Model Comparison
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst has just loaded a placement dataset into a pandas DataFrame named df. Before any modelling, the analyst wants one call that reports the number of rows, the number of columns, the column names, the count of missing values per column and the data type of each column.

Which call should the analyst run?
df.head()
df.info()
df.shape
len(df)

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior data scientist at a subscription company is given a table with four columns: the row index, monthly_spend, tenure_months and churned. The churned column holds Yes or No for each customer, and the goal is to predict it.

Which framing of this problem is correct?
Regression, with the index, monthly_spend and tenure_months as features
Classification, with the index, monthly_spend and tenure_months as features
Classification, with only monthly_spend and tenure_months as features
Regression, with only monthly_spend and tenure_months as features

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer has 20 rows with 12 No and 8 Yes labels in the target y. The engineer needs a 25% test set that keeps the same No to Yes proportion as the full data. The split must also give the same rows on every run.

Which call meets both needs?
train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)
train_test_split(X, y, test_size=0.25, random_state=42)
train_test_split(X, y, test_size=0.25, stratify=y)
train_test_split(X, y, test_size=0.25, random_state=y)

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data engineer builds X as a DataFrame with 3 feature columns and y as a single-column Series. Both have 24 rows. The engineer runs train_test_split(X, y, test_size=0.25, random_state=42) and then prints X_test.shape and y_test.shape.

What do the two shape calls print?
(18, 3) and (18,)
(6, 3) and (6, 1)
(6, 3) and (6, 3)
(6, 3) and (6,)

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data scientist trains the scikit-learn model DecisionTreeClassifier(random_state=42) with no other settings. Training accuracy reaches 1.0, but test accuracy is much lower. Many final groups in the tree hold only one or two rows, which suggests the tree memorised the data.

Which change best addresses this problem?
Change random_state from 42 to 7 so the tree picks a different set of splits
Set max_depth=4 so the tree cannot grow beyond four levels of splits
Add stratify=y to the split so the training rows carry more varied patterns
Leave depth unset and let fit() learn the best depth from the training data

---

## Question 6 (`MCQ`)

A risk analyst computes classification metrics for a fraud detection model on 100 test transactions, with Fraud as the positive class. The outcome counts are:

Outcome	Count
True positive (TP)	21
False positive (FP)	9
False negative (FN)	7
True negative (TN)	63

Rounded to 2 decimal places, what is the F1 score for the Fraud class, written as a decimal between 0 and 1?
Section 01 - Classification Metrics and Model Comparison - Objective
1
2
3
4
5
6
7
8
9
10
Skipped Question
Attempted Question
Help
PreviousSkipSubmit

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A business analyst prepares churn data with 20 customers, of whom 15 are labelled No and 5 are labelled Yes. The analyst runs this code:

X = df[['Tenure', 'Monthly_Bill']]
y = df['Churned']
y.value_counts(normalize=True)

Which two statements about this code are correct?
y.value_counts(normalize=True) returns 0.75 for No and 0.25 for Yes
y.value_counts(normalize=True) returns 75 for No and 25 for Yes as percentages
X is the dependent variable, because y goes as input into computing X
type(X) shows a DataFrame and type(y) shows a Series, as X holds two columns

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A junior ML engineer writes four notes while building a decision tree workflow in scikit-learn and asks a reviewer to check them.

Which notes should the reviewer mark as correct?
random_state=42 keeps the class ratio the same in the training and test sets
stratify=y keeps the class label proportions the same in both sets
fit() receives X_train and y_train, while predict() receives only X_test
predict() is called before fit() so the model can first see the test labels

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A placement-cell data analyst checks a model on 8 test students, with Yes (placed) as the positive class.

Student	Actual	Predicted
1	Yes	Yes
2	No	Yes
3	Yes	No
4	Yes	Yes
5	No	No
6	No	No
7	Yes	No
8	No	No

Which of the following metric readings are correct?
Accuracy is 0.625, because 5 of the 8 predictions match the actual labels
Precision for Yes is 0.5, because 2 of the 4 actual Yes rows were predicted Yes
Precision for No is 0.6, because 3 of the 5 rows predicted No are actually No
Recall for Yes is 0.67, because 2 of the 3 rows predicted Yes are actually Yes

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A product analyst evaluates a model that predicts whether a customer leaves the platform. Yes means the customer left, and Yes is the positive class. The analyst runs confusion_matrix(y_test, y_pred) on 100 customers. Rows are actual labels (No, then Yes) and columns are predicted labels (No, then Yes).

[[50  5]
 [10 35]]

Which statements about this output and its metrics hold true?
Recall for Yes is 35 / 40 = 0.875, because 40 customers in total were predicted to leave
The bottom-left 10 counts customers who left but were predicted to stay: false negatives
If No were the positive class, the top-right 5 would still be false positives
Accuracy is (50 + 35) / 100 = 0.85, because the diagonal holds the correct predictions

---
