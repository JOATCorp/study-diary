# Python Data Types and Type Conversion - Subjective

- **Assignment ID:** `82827`
- **Lecture:** Academic Session 3 - Python Data Types and Type Conversion
- **LMS Status:** `overdue` (Practice Mode)
- **Downloaded Dataset(s):** [transactions.csv](./transactions.csv)

---

1. Problem Statement:

A backend engineer at a fintech startup is building a small transaction-tagging utility for a nightly batch job. Given a transaction amount, the utility must report which risk tier the amount falls into and whether the amount lines up with the finance team's fixed batch size. The engineer needs a single function that returns both pieces of information together.

2. Approach:


Define a function classify_transaction(amount) that takes one numeric argument.

Use an if/elif/else chain to assign a tier: "high" when amount is above 10000, "medium" when it is from 1000 up to 10000 inclusive (drop the now-guaranteed lower-bound check, the same shortcut used for the shipment-weight bands earlier in this assignment), otherwise "low".

Use the modulo operator to compute a batch_note: "batch-aligned" when amount % 500 == 0, otherwise "not batch-aligned".

Return tier and batch_note together as a single tuple, in that order.

Use plain Python only — no external libraries.


3. Expected Output:

Sample input:

SAMPLE_AMOUNTS = [15000, 5000, 750, 1000]

Expected output for that input:

15000 ('high', 'batch-aligned')
5000 ('medium', 'batch-aligned')
750 ('low', 'not batch-aligned')
1000 ('medium', 'batch-aligned')

4. Starter Code:

# Sample inputs are given - already filled in for you.
SAMPLE_AMOUNTS = [15000, 5000, 750, 1000]

def classify_transaction(amount):
    # TODO: assign tier ("high" / "medium" / "low") using an if/elif/else chain
    # TODO: compute batch_note ("batch-aligned" / "not batch-aligned") using amount % 500
    pass

if __name__ == "__main__":
    for amt in SAMPLE_AMOUNTS:
        print(amt, classify_transaction(amt))

Bonus (Optional):

Extend classify_transaction to also report "divisible by both 500 and 1000" when applicable, using an elif chain with the most specific condition placed first — the same ordering rule that mattered for the divisibility-by-4-and-6 example earlier in this assignment. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.

Resources (Optional Practice)


The required portion of this question is fully completable from the inlined sample data above. The resources below are provided for ambitious learners who want to practice against a realistic-scale dataset locally.


resources:
  - filename: transactions.csv
    type: csv
    rows: 2000
    seed: 7
    schema:
      - {name: transaction_id, type: int, range: [100000, 199999]}
      - {name: amount, type: float, range: [50.0, 50000.0], decimals: 2}

Download links:


transactions.csv — https://s13n-curr-images-bucket.s3.ap-south-1.amazonaws.com/q11-resources/165896/transactions.csv
