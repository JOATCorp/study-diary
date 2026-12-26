# Random Forests - Stronger Predictions Using Many Trees - Objective

- **Assignment ID:** `86138`
- **Lecture:** Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer is explaining to a product manager why the team's random forest is described as an example of bagging. The product manager wants to know what the word itself stands for.

Which statement correctly describes where the name bagging comes from?
Bagging stands for bootstrap plus averaging, used only for regression forests
Bagging stands for bootstrap plus aggregating the predictions of many models
Bagging stands for balancing plus aggregating the counts of the two classes
Bagging stands for bootstrap plus Gini impurity checks made at every split

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A healthcare data scientist is reviewing a model that predicts whether a patient has a disease, with "has the disease" as the positive class. For one patient, the patient actually has the disease, but the model predicted "no disease".

Which term describes this prediction?
True negative, because the model's prediction is negative
False positive, because actual and predicted values differ
True positive, because the patient really has the disease
False negative, because the negative prediction was wrong

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A credit risk analyst runs a classification random forest with five trees on one loan application. The five trees vote as follows: Approve, Reject, Approve, Approve, Reject.

What final prediction does the forest return?
Approve, since three of the five trees voted for it
Reject, because the last tree to vote said Reject
Reject, because any dissenting tree vetoes approval
No result, because all five trees must agree first

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A risk analyst at a payments company has 2,000 transactions, of which 40 are fraudulent. A baseline "model" predicts every single transaction as genuine without looking at any data.

What does this baseline achieve?
2% accuracy, and it catches all 40 of the frauds
98% accuracy, and it catches 39 of the 40 frauds
98% accuracy, and it misses all 40 of the frauds
40% accuracy, and it misses all 40 of the frauds

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An email security team runs a spam classifier, with "spam" as the positive class. Customers complain that genuine emails keep landing in the spam folder. The team wants to cut down these false positives.

Which metric should the team prioritise?
Recall, because false positives sit in its denominator
Precision, because false positives sit in its denominator
Accuracy, since it already counts every kind of error
Recall, because it covers all of the actual positive cases

---

## Question 6 (`MCQ`)

A fraud analytics lead evaluates a classifier on 100 transactions, with fraud as the positive class. The confusion matrix gives these counts: TP = 24, FP = 8, FN = 6, TN = 62. The lead reports the F1 score, the harmonic mean of precision and recall.

Rounded to 2 decimal places, what is the model's F1 score?
Section 01 - Random Forests - Stronger Predictions Using Many Trees - Objective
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
A data scientist is preparing training data for a three-tree random forest from a 1,000-row dataset. Each tree will be trained on its own bootstrap sample.

Which two statements about these bootstrap samples are correct?
Each picked row is removed first, so no row can repeat inside one sample
A single row may be picked several times and repeat within one sample
Tree 1, tree 2 and tree 3 each get their own separate random sample
All three trees train on one shared sample so that their votes line up well

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A product manager is choosing between a single decision tree and a random forest for a price-prediction (regression) model. The data science lead lists four claims about the two options.

Which statements are correct?
The random forest is less sensitive to the training data and more stable
The random forest trains faster, since it spreads the work over many trees
A regression forest combines its trees' outputs by taking a majority vote
The single decision tree is faster to train because it is the simpler model

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst evaluates a customer churn model on 200 customers, with "churn" as the positive class. Actual classes are the rows and predicted classes are the columns.

Predicted churn	Predicted stay
Actual churn	36	12
Actual stay	9	143

Which of the following readings of this matrix are correct?
Accuracy is 89.5%, since 179 of the 200 predictions are correct
Precision is 0.75, found by dividing 36 by the 48 actual churners
Recall is 0.75, since 36 of the 48 actual churners were caught
The 12 churners predicted to stay are false positives of the model

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An ML engineer is reviewing a random forest trained on a dataset with eight features, F1 to F8. At their first split, the three trees considered these features:

Tree	Features considered at the first split
Tree 1	F1, F4, F7
Tree 2	F2, F3, F8
Tree 3	F5, F6, F7

Which statements about this setup are correct?
A traditional decision tree on this data would also try three features per split
Since each tree sees different features, the trees can grow different nodes
Random feature selection runs after aggregation, as a separate final step
Had all trees used F1 to F8 on the same sample, they would add no extra value

---
