# Classification Metrics and Model Comparison - Subjective

- **Assignment ID:** `86174`
- **Lecture:** Academic Session 22 - Classification Metrics and Model Comparison
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that computes the four outcome counts and the accuracy, precision, recall and F1 score for a chosen positive class.

You are a machine learning engineer on a customer retention team. You must check a churn model's predictions by hand, without scikit-learn. The same function must work whether Yes or No is the positive class.

2. Approach:

Walk through the actual and predicted labels together, one pair at a time.

Count TP (true positive), TN (true negative), FP (false positive) and FN (false negative) for the given positive class.

Compute accuracy as (TP + TN) / (TP + TN + FP + FN).

Compute precision as TP / (TP + FP) and recall as TP / (TP + FN). Use 0.0 when a denominator is zero.

Compute F1 as 2 * precision * recall / (precision + recall). Use 0.0 when the denominator is zero.

Round the four metrics to 2 decimal places and return everything in one dictionary. Use plain Python only, with no external libraries.

3. Expected Output:

Sample input (actual and predicted churn labels for 12 customers):

Y_TRUE = ["Yes", "No", "No", "Yes", "Yes", "No", "Yes", "No", "No", "Yes", "No", "Yes"]
Y_PRED = ["Yes", "No", "Yes", "No", "Yes", "No", "Yes", "No", "Yes", "No", "No", "No"]

Expected output for that input:

Positive = Yes: {'TP': 3, 'TN': 4, 'FP': 2, 'FN': 3, 'accuracy': 0.58, 'precision': 0.6, 'recall': 0.5, 'f1': 0.55}
Positive = No: {'TP': 4, 'TN': 3, 'FP': 3, 'FN': 2, 'accuracy': 0.58, 'precision': 0.57, 'recall': 0.67, 'f1': 0.62}

4. Starter Code:

# Sample data is given above - already filled in for you.
Y_TRUE = ["Yes", "No", "No", "Yes", "Yes", "No", "Yes", "No", "No", "Yes", "No", "Yes"]
Y_PRED = ["Yes", "No", "Yes", "No", "Yes", "No", "Yes", "No", "Yes", "No", "No", "No"]

def evaluate(y_true, y_pred, positive):
    tp = tn = fp = fn = 0
    # TODO: loop over the label pairs and update the four counts

    # TODO: compute the four metrics (use 0.0 for a zero denominator)
    accuracy = precision = recall = f1 = 0.0

    return {
        "TP": tp, "TN": tn, "FP": fp, "FN": fn,
        "accuracy": round(accuracy, 2),
        "precision": round(precision, 2),
        "recall": round(recall, 2),
        "f1": round(f1, 2),
    }

if __name__ == "__main__":
    print("Positive = Yes:", evaluate(Y_TRUE, Y_PRED, "Yes"))
    print("Positive = No:", evaluate(Y_TRUE, Y_PRED, "No"))

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
