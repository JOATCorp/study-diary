# Evaluating Regression Models - Subjective

- **Assignment ID:** `85686`
- **Lecture:** Academic Session 18 - Evaluating Regression Models
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python script that scores two delivery-time models with MAE, MSE and R², then prints the preferred model.

You are a data scientist at a food delivery company. Two models predict delivery time in minutes for the same eight orders. MAE is mean absolute error and MSE is mean squared error. Your manager wants one clear report that names the better model.

2. Approach:

Import mean_absolute_error, mean_squared_error and r2_score from sklearn.metrics.

Complete the evaluate function so it returns MAE, MSE and R² for one model.

Call evaluate once for Model A and once for Model B.

Print one line per model, with every value shown to 3 decimal places.

Pick the model with the lower MAE, because for MAE lower is better.

Print the name of the preferred model on the last line.

3. Expected Output:

Sample input (delivery minutes for eight orders):

actual  = [30, 45, 25, 50, 40, 35, 55, 20]
model_a = [32, 43, 27, 47, 41, 33, 58, 22]
model_b = [35, 40, 30, 45, 45, 30, 50, 25]

Expected output for that input:

Model A -> MAE: 2.125, MSE: 4.875, R2: 0.963
Model B -> MAE: 5.000, MSE: 25.000, R2: 0.810
Preferred model: Model A

4. Starter Code:

from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

actual = [30, 45, 25, 50, 40, 35, 55, 20]
model_a = [32, 43, 27, 47, 41, 33, 58, 22]
model_b = [35, 40, 30, 45, 45, 30, 50, 25]

def evaluate(actual, predicted):
    # TODO: compute MAE, MSE and R2 for this model
    # and return them as a tuple (mae, mse, r2)
    pass

scores_a = evaluate(actual, model_a)
scores_b = evaluate(actual, model_b)

# TODO: print one line per model, values to 3 decimal places

# TODO: compare the two MAE values and print the preferred model

Bonus (Optional):

Add a bar plot of Model A's absolute error for each of the eight orders using matplotlib. Label the axes and give the chart a title. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
