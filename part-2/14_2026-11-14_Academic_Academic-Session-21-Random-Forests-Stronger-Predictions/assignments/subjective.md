# Random Forests - Stronger Predictions Using Many Trees - Subjective

- **Assignment ID:** `86139`
- **Lecture:** Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write an evaluation report for a three-tree random forest fraud model, from forest predictions to metrics and a metric recommendation.

You are a data scientist on a payments fraud team. Each transaction below was scored by three classification trees. Your manager wants to know how the combined forest performs before it goes live. Missing a fraud is very costly for the business.

2. Approach:

For each transaction, take the majority of the three tree votes as the forest prediction.

Treat Fraud as the positive class. Tag each transaction TP (true positive), TN (true negative), FP (false positive) or FN (false negative).

Count the four tags to get the confusion matrix counts.

Compute accuracy, precision, recall and F1 score from the counts, rounded to 2 decimal places.

Name the one metric the fraud team should watch most, and justify it in two sentences using your counts.

Write everything as plain text and bullets, with no tables.

3. Expected Output:

Sample input (12 transactions, three tree votes each):

Transaction	Actual	Tree 1	Tree 2	Tree 3
T1	Fraud	Fraud	Fraud	Genuine
T2	Genuine	Genuine	Genuine	Genuine
T3	Genuine	Fraud	Genuine	Fraud
T4	Fraud	Genuine	Fraud	Genuine
T5	Genuine	Genuine	Fraud	Genuine
T6	Fraud	Fraud	Fraud	Fraud
T7	Genuine	Genuine	Genuine	Fraud
T8	Fraud	Fraud	Genuine	Fraud
T9	Genuine	Genuine	Genuine	Genuine
T10	Genuine	Fraud	Genuine	Fraud
T11	Fraud	Fraud	Fraud	Genuine
T12	Genuine	Genuine	Genuine	Fraud

Example of one filled line in the expected style (for T1 only):

T1 - votes Fraud 2, Genuine 1 - forest predicts Fraud - actual Fraud - TP

Each metric line shows the formula, the numbers and the result, for example "Recall = TP / (TP + FN) = ... = ...".

4. Starter Code:

Use this structure for your answer:

Section 1 - Forest predictions
  T1 - votes Fraud 2, Genuine 1 - forest predicts Fraud - actual Fraud - TP
  T2 - [votes] - forest predicts [class] - actual Genuine - [tag]
  ... (one line per transaction, T3 to T12)

Section 2 - Confusion matrix counts
  - TP: [count]
  - FN: [count]
  - FP: [count]
  - TN: [count]

Section 3 - Metrics
  - Accuracy = [formula] = [numbers] = [value]
  - Precision = [formula] = [numbers] = [value]
  - Recall = [formula] = [numbers] = [value]
  - F1 score = [formula] = [numbers] = [value]

Section 4 - Recommendation
  - Metric to watch most: [metric]
  - Why: [two sentences using your counts]

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
