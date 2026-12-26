# What is Machine Learning? Supervised vs Unsupervised Learning - Subjective

- **Assignment ID:** `85173`
- **Lecture:** Academic Session 15 - What is Machine Learning? Supervised vs Unsupervised Learning
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that applies a keyword rule to labelled reviews and counts its false positives and false negatives.

You are a QA engineer at an online electronics store. The store tags reviews with a rule: if "good" appears, the review is positive, otherwise negative. Before the team replaces this rule with an ML model, you must measure how often the rule is wrong.

2. Approach:


Write a helper that lowercases a review and returns "positive" if "good" appears in it, otherwise "negative".

Loop over every review and its actual label in the sample list.

Count a false positive when the actual label is negative but the rule says positive.

Count a false negative when the actual label is positive but the rule says negative.

Return both counts, then print them in the exact format shown below.

Use plain Python only, with no external libraries.


3. Expected Output:

Sample input (each item is a review and its actual label):

REVIEWS = [
    ("Good value for the price", "positive"),
    ("Fabulous sound quality", "positive"),
    ("Not good, it stopped working", "negative"),
    ("The strap broke in two days", "negative"),
    ("Really good packaging", "positive"),
    ("Loved it, works perfectly", "positive"),
    ("Arrived late and damaged", "negative"),
    ("Battery drains too fast", "negative"),
]

Expected output for that input:

False positives: 1
False negatives: 2

4. Starter Code:

REVIEWS = [
    ("Good value for the price", "positive"),
    ("Fabulous sound quality", "positive"),
    ("Not good, it stopped working", "negative"),
    ("The strap broke in two days", "negative"),
    ("Really good packaging", "positive"),
    ("Loved it, works perfectly", "positive"),
    ("Arrived late and damaged", "negative"),
    ("Battery drains too fast", "negative"),
]


def predict_label(review):
    # TODO: apply the "good" keyword rule and return "positive" or "negative"
    pass


def count_errors(reviews):
    # TODO: compare each prediction with the actual label
    # and return (false_positives, false_negatives)
    false_positives = 0
    false_negatives = 0
    return false_positives, false_negatives


fp, fn = count_errors(REVIEWS)
print("False positives:", fp)
print("False negatives:", fn)

Bonus (Optional):

Add "fabulous" and "loved" to the rule's positive words and re-run the count. Report how the false negatives change, and name one review a spammer-style rewording (such as a dropped letter) could still slip past.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
