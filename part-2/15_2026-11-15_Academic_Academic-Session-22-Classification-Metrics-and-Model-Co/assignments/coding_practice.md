# Classification Metrics and Model Comparison | Coding Practice

- **Assignment ID:** `86175`
- **Lecture:** Academic Session 22 - Classification Metrics and Model Comparison
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Coding Problems:** 3

---

## Problem 1

Description
Score a Defect Camera from Flagged, Correct and Missed Counts
Description
A quality engineer tests a camera that flags defective parts on an assembly line. A defective part is the positive class. The test log does not list TP, FP and FN directly. It gives three totals instead.
• flagged: an integer, how many parts the camera flagged as defective
• correct: an integer, how many of the flagged parts really were defective
• missed: an integer, how many defective parts the camera did not flag
Write a function screening_scores(flagged, correct, missed) that returns a tuple of three floats in this order: precision, recall and F1 score.
Use the usual formulas:
Precision = TP / (TP + FP)
Recall = TP / (TP + FN)
F1 = 2 * Precision * Recall / (Precision + Recall)
Work out TP, FP and FN from the three totals first. Flagged parts that were not defective are false positives.
Zero rules: when a formula's denominator is 0, that value is 0.0. So precision is 0.0 when nothing was flagged, recall is 0.0 when there were no defective parts at all, and F1 is 0.0 when precision and recall are both 0.
Do not round inside the function. The harness formats the values.
Input Description
One line with three integers separated by spaces: flagged, correct, missed.
0 ≤ correct ≤ flagged ≤ 10^6 and 0 ≤ missed ≤ 10^6.
Output Description
One line: precision, recall and F1 score separated by single spaces. The harness prints each value with "{:.4f}", so every value has exactly 4 decimal places.
Sample input
20 15 15
Sample output
0.7500 0.5000 0.6000
Here TP = 15, FP = 20 - 15 = 5 and FN = 15.
Sample Input 1
Copy
20 15 15
Sample Output 1
Copy
0.7500 0.5000 0.6000
Sample Input 2
Copy
8 6 1
Sample Output 2
Copy
0.7500 0.8571 0.8000
Hint
Turn the three totals into TP, FP and FN with a subtraction, then guard each division with an if check before applying the formula.
```python
def screening_scores(flagged, correct, missed):
    # Return (precision, recall, f1) as floats.
    pass
Your Code
Run CodeSubmit Code
Test Cases
Case 1
Case 2
Input
20 15 15
1
2
3
>
```

---

## Problem None

Description
Score a Defect Detector Against One Chosen Defect Label
Description
A quality inspector at a factory tests a model that labels each part on a production line. Each part has an actual label (what the part really is) and a predicted label (what the model said). Labels are words such as crack, dent, scratch or ok.
The inspector checks the model against one chosen label, the positive label. Every other label counts as negative, whatever word it is.
Write a function evaluate_labels(actual, predicted, positive) that compares the two lists position by position and counts:
• TP: actual is the positive label and predicted is the positive label
• TN: actual is not the positive label and predicted is not the positive label (this includes rows like actual dent, predicted scratch)
• FP: actual is not the positive label but predicted is the positive label
• FN: actual is the positive label but predicted is not the positive label
Then compute accuracy as a percentage: (TP + TN) / (TP + TN + FP + FN) × 100, rounded to 2 decimal places.
Parameters:
• actual: a list of strings, the actual labels
• predicted: a list of strings of the same length, the predicted labels
• positive: a string, the positive label (it may appear in neither list)
Return a list of five values in this order: TP, TN, FP, FN (integers) and the accuracy percentage (a float rounded to 2 decimal places).
Input Description
Line 1: the positive label.
Line 2: the actual labels separated by single spaces.
Line 3: the predicted labels separated by single spaces.
1 ≤ number of parts ≤ 1000, and both lines have the same number of labels. Every label is 1 to 12 lowercase letters (a to z).
Output Description
Line 1: TP, TN, FP and FN separated by single spaces.
Line 2: the accuracy percentage printed with exactly 2 decimal places (the harness uses "{:.2f}" on the value you return).
Sample input
crack
crack ok ok crack ok
crack crack ok ok ok

Sample output
1 2 1 1
60.00
Sample Input 1
Copy
crack
crack ok ok crack ok
crack crack ok ok ok
Sample Output 1
Copy
1 2 1 1
60.00
Hint
Walk through both lists together, one position at a time, and decide which of the four counters each row belongs to by first asking whether the actual label is the positive one. zip pairs the two lists.
```python
def evaluate_labels(actual, predicted, positive):
    # Return [TP, TN, FP, FN, accuracy percentage rounded to 2 decimal places].
    pass
 
Your Code
Run CodeSubmit Code
Test Cases
Case 1
Input
crack
crack ok ok crack ok
crack crack ok ok ok
1
2
3
>
```

---

## Problem None

Description
Per-Class Inspection Report with Unsure Predictions Skipped
Description
A quality inspector tests an image model that labels each machine part with one of two classes, for example ok or defect. When the model is not sure it outputs ? instead of a class. The inspector wants the confusion matrix and a per-class report, the way a classification report shows precision, recall and F1 score for every class.
Write a function inspection_report(actual, predicted, negative, positive).
• actual: a list of strings, the true class of each part. Every value equals negative or positive.
• predicted: a list of strings of the same length, the model output for each part. Every value equals negative, positive or ?.
• negative, positive: the names of the negative class and the positive class.
Rules:
1. A part whose prediction is ? is left out of every count and every score.
2. Count the remaining parts into the confusion matrix with positive as the positive class: TN (actual negative, predicted negative), FP (actual negative, predicted positive), FN (actual positive, predicted negative), TP (actual positive, predicted positive).
3. For each class, treat that class as the positive one and compute Precision = correct predictions of the class / all predictions of the class, Recall = correct predictions of the class / all actual parts of the class, and F1 = 2 * Precision * Recall / (Precision + Recall).
4. A precision or recall whose denominator is 0 is 0.0. F1 is 0.0 when Precision + Recall is 0.
Return a list of 10 numbers in this order: TN, FP, FN, TP (integers), then precision, recall and F1 of the negative class, then precision, recall and F1 of the positive class (floats, not rounded).
Input Description
Line 1: the negative class name, a space, then the positive class name. Line 2: the actual classes separated by spaces. Line 3: the predicted values separated by spaces. Lines 2 and 3 are empty when there are no parts.
0 ≤ number of parts ≤ 1000. Class names are 1 to 10 lowercase letters, the two names differ, and neither is ?.
Output Description
Four lines. Line 1: TN and FP separated by a space. Line 2: FN and TP separated by a space. Line 3: the negative class name followed by its precision, recall and F1. Line 4: the positive class name followed by its precision, recall and F1. Each score is printed with exactly 2 decimal places using "{:.2f}" formatting (the harness does this, your function returns the raw floats).
Sample input
ok defect
ok ok ok ok defect defect defect defect
ok defect ok ok ok ok defect defect
Sample output
3 1
2 2
ok 0.60 0.75 0.67
defect 0.67 0.50 0.57
Sample Input 1
Copy
ok defect
ok ok ok ok defect defect defect defect
ok defect ok ok ok ok defect defect
Sample Output 1
Copy
3 1
2 2
ok 0.60 0.75 0.67
defect 0.67 0.50 0.57
Hint
Walk the two lists together with zip and fill the four cells once. For the negative class, think about which cells play the roles of true positive, false positive and false negative when the roles swap.
```python
def inspection_report(actual, predicted, negative, positive):
    # Return [TN, FP, FN, TP, neg_precision, neg_recall, neg_f1, pos_precision, pos_recall, pos_f1].
    pass
 
Your Code
Run CodeSubmit Code
Test Cases
Case 1
Input
ok defect
ok ok ok ok defect defect defect defect
ok defect ok ok ok ok defect defect
1
2
3
>
```

---
