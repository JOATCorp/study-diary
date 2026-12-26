# What is Machine Learning? Supervised vs Unsupervised Learning - Objective

- **Assignment ID:** `85172`
- **Lecture:** Academic Session 15 - What is Machine Learning? Supervised vs Unsupervised Learning
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager is writing a pitch for a photo-search feature. The engineering lead explains that the system was trained on data so it can identify patterns in new photos, the way a person learns from experience. The lead adds one detail: the model is built with neural networks.

Which description of this system is correct?
Deep learning, which sits outside machine learning entirely
Deep learning, which is also machine learning and also AI
Machine learning, but not a part of artificial intelligence
Artificial intelligence, but not machine learning itself

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst at a real-estate portal is building a model. The inputs are locality, size or area, number of BHK, car parking and amenities. The model must output the selling price of each house in rupees.

Which type of machine learning problem is this?
Binary classification, since the output is one of two classes
Multi-class classification, since there are many localities
Clustering, since similar houses are grouped into buckets
Regression, since the output is a numerical price value

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A QA engineer is testing a review tagger. Its rule is: if the word "good" appears in a review, label it positive, otherwise label it negative. The review "This was not a good purchase at all" is truly negative, but the tagger labels it positive.

Which term describes this error?
A false positive: actually negative, but labelled positive
A false negative: actually negative, but labelled positive
A false negative: actually positive, but labelled negative
A correct label, since the word "good" really is present

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A support engineer runs this early keyword-based spam check on one incoming message:

message = "Claim your lotery reward now"
message = message.lower()

if "win" in message or "prize" in message or "lottery" in message:
    print("Possible spam")
else:
    print("Probably not spam")

What does the code print?
Possible spam, since "lotery" is close enough to lottery
Possible spam, since "claim" matches a listed spam word
Probably not spam, since no listed word appears in it
An error, since capital letters break the in check

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An ML engineer has 1,500 labelled rows for a pass-or-fail model. The engineer wants a fair measure of how the model performs on unseen data, using the standard 80/20 train-test split.

Which procedure should the engineer follow?
Train on all 1,500 rows, then test on 300 of those same rows
Split into 1,200 and 300 rows first, train on 1,200, test on 300
Train on 1,200 rows, then test on 300 rows taken from the 1,200
Train on all 1,500 rows and report the training result as a score

---

## Question 6 (`MCQ`)

A data engineer collects 2,350 rows for a churn model. During cleaning and pre-processing, 150 duplicate rows are removed. The cleaned data is then split with the standard 80/20 train-test split.

As a whole number, how many rows go into the testing data?
Section 01 - What is Machine Learning? Supervised vs Unsupervised Learning - Objective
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
A platform team is sorting its upcoming ML projects into supervised and unsupervised learning. Supervised learning needs training data that has both the records and their labels. Unsupervised learning works on unlabelled data and returns a group or a pattern.

Which of these projects are supervised learning problems?
A spam filter trained on emails each tagged spam or not spam
Grouping app users into buckets when no user carries a label
An oil price model trained on past rows that include the price
Flagging unusual card transactions in data with no fraud tag

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A growth analyst at a subscription app is setting up a customer churn model. Churn means an existing customer leaving the platform. A sample of the training data looks like this:




































days_since_last_login	tickets_raised	money_spent	churned
3	0	5400	No
41	4	900	Yes
12	1	2600	No
58	6	300	Yes

Which two statements about this setup are correct?
It is regression, because money spent is a numerical column
The churned column is the target, also called the label
tickets_raised is the target, since it shows dissatisfaction
It is binary classification, since the outcome is yes or no

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A product analyst tests a rule-based review tagger. The rule lowercases each review, labels it positive if "good" appears, and labels it negative otherwise. Six reviews with their actual labels:









































#	Review	Actual label
1	Good battery life	Positive
2	Not a good fit for me	Negative
3	Excellent build quality	Positive
4	Screen cracked in a week	Negative
5	Amazing camera	Positive
6	Delivery was slow	Negative

Which statements about the rule's results hold true?
The rule produces exactly 2 false negatives, reviews 3 and 5
Review 2 is a false positive, labelled positive by mistake
The rule gives 4 of the 6 reviews their actual label overall
A model trained on labelled reviews learns patterns, not one word

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A food-delivery company is planning two features. One uses unsupervised learning to send different notifications to different user types. The other replaces a fixed checkout discount rule. The team lead lists four claims about these two features in the planning document.

Which claims should the team lead accept as correct?
A rule "discount if the amount is above 3000" counts as ML
A trained model is guaranteed to match fixed rules like marks >= 40
Grouping users as new, high-paying or low-paying is clustering
Understanding the problem statement comes before data collection

---
