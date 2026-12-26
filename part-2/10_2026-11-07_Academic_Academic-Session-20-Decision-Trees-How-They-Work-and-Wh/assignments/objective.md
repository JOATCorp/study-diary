# Decision Trees - How They Work and When to Use Them - Objective

- **Assignment ID:** `86005`
- **Lecture:** Academic Session 20 - Decision Trees - How They Work and When to Use Them
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer receives four supervised learning requests from different teams. Three of them need a decision tree classifier, which predicts a category. Only one needs a decision tree regressor, which predicts a number.

Which request needs a decision tree regressor?
Predict whether an email is spam or not spam
Predict whether a patient's fever is high or low
Predict the monthly sales figure for each store
Predict pass or fail for each student in a class

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior ML engineer has split the placement data with train_test_split and trained a model with model.fit(X_train, y_train). The next step is to generate predictions on the held-out rows so they can be compared with the true labels later.

Which line should the engineer write to generate those predictions?
`y_pred = model.predict(X_test, y_test)`
`y_pred = model.predict(X_test)`
`y_pred = model.predict(y_test)`
`y_pred = model.fit(X_test, y_test)`

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A data science lead reviews a set of claims that junior analysts wrote about how decision trees choose splits. The lead wants to keep only the claims that describe how trees really work.

Which claims should the lead accept?
Information gain is parent entropy minus weighted child entropy
A binary target can always be separated fully with one split
For study hours, a tree tests thresholds like ≤ 2.5 and ≤ 3.5
A good question leaves the number of possible outcomes the same

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data scientist inspects one node of a placement tree. The node holds 6 students, and all 6 were placed. No student in the node was left unplaced. The Gini impurity formula is Gini = 1 - Σ (p_i)^2, where p_i is the proportion of the group in class i.

What is the Gini impurity of this node, and why?
0, because every sample in the node is one class
1, because the placed proportion equals exactly 1
0.5, because the target column has two classes
0.75, because 1 minus 0.5 squared gives 0.75

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
A retention analyst has 12 customers labelled churned (yes) or stayed (no): 7 yes and 5 no. The tree compares two candidate thresholds on monthly visits.

Split	Left group	Right group
S1: visits ≤ 2.5	4 customers: 4 no, 0 yes	8 customers: 1 no, 7 yes
S2: visits ≤ 4.5	6 customers: 5 no, 1 yes	6 customers: 0 no, 6 yes

Use Gini = 1 - Σ (p_i)^2 and Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R.

Which conclusions follow from these numbers?
S1 is the better split, since its left group has a Gini of 0
S2 has the lower weighted Gini, so the tree should choose S2
The right group of S2, with 6 yes and 0 no, has a Gini of 0
The right group of S1 has a Gini impurity of about 0.22

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A credit-risk analyst sketches a decision tree for loan approval on a whiteboard. Every node in the sketch is a question, and the junior analysts keep mixing up the node names. One of them points at a node at the very bottom of a path that has no children and stops the decision process there.

Which description fits the node the junior analyst is pointing at?
The top node, where the data is first divided
A node with no children that ends in a conclusion
An internal node that sits below the root question
A possible outcome of the question asked at a node

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A biology-app developer builds a small tree that sorts animals into exactly three classes: fish, bird or mammal. The tree only needs to tell apart the classes present in its data. It works like this:

1. Does it live primarily in water?  Yes -> fish
2. If no: does it have feathers?     Yes -> bird, No -> mammal

A new animal arrives. It does not live primarily in water, and it has no feathers.

What class does the tree output for this animal?
Fish, since the first question decides the class
Bird, since the second question was then asked
No class, since a third question is still needed
Mammal, since both questions were answered no

---

## Question 8 (`MCQ`)

A credit-risk analyst tests one candidate split on 10 loan applications. The split sends 4 applications to the left group and 6 to the right group.

Group	Applications	Approved	Rejected
Left	4	0	4
Right	6	4	2

The analyst uses Gini = 1 - Σ (p_i)^2 for each group and Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R for the whole split.

Rounded to 2 decimal places, what is the weighted Gini of this split?
Section 01 - Decision Trees - How They Work and When to Use Them - Objective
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

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A data analyst at a sports club builds a tree to decide whether to play badminton outdoors. The tree looks like this:

Weather
├── Sunny  -> Humidity
│            ├── High   -> No
│            └── Normal -> Yes
├── Cloudy -> Yes
└── Rainy  -> Wind
             ├── Strong -> No
             └── Weak   -> Yes

Which statements about this tree are correct?
Weather is a decision node, because it is internal
Humidity and Wind are both decision nodes in the tree
Sunny, Cloudy and Rainy are all leaf nodes of the tree
The Cloudy path reaches a leaf after a single question

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A senior ML engineer reviews a teammate's placement model. The DataFrame df has a placement target column.

from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier

X = df.drop('placement', axis=1)
y = df['placement']
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=7)
model = DecisionTreeClassifier(criterion='gini', max_depth=2, random_state=7)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

Which statements about this code hold true?
`criterion='gini'` scores each candidate split by Gini impurity
`max_depth=2` allows up to 4 decisions from the root to a leaf
`random_state=7` is a bug, since only 42 gives reproducible runs
`X` keeps every column except `placement`, which becomes `y`

---
