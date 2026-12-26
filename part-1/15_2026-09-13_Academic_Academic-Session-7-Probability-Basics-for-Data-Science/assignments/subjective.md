# Probability Basics for Data Science - Subjective

- **Assignment ID:** `83439`
- **Lecture:** Academic Session 7 - Probability Basics for Data Science
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that computes a conditional probability from student records using the reduced-sample-space method.

You are a data analyst at a coding bootcamp. You track each student's branch and whether they know SQL (Structured Query Language). Your manager wants a reusable function that reports what fraction of students in a given branch know SQL.

2. Approach:


Filter the records list to keep only the rows matching the given branch, the condition.

Count how many filtered rows have knows_sql equal to "Yes", the event.

Divide that count by the total number of filtered rows to get the probability.

Round the result to 2 decimal places before returning it.

Use plain Python only, with no external libraries.


3. Expected Output:

Sample input:

records = [
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "No"},
    {"branch": "CAC", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "No"},
]

Expected output for that input (calling the function for branch "CAC"):

0.67

4. Starter Code:

records = [
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "Yes"},
    {"branch": "CAC", "knows_sql": "No"},
    {"branch": "CAC", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "Yes"},
    {"branch": "CSE", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "No"},
    {"branch": "CSE", "knows_sql": "No"},
]

def conditional_probability(records, branch, event_value="Yes"):
    # TODO: filter records to only the given branch, then compute the
    # fraction of those filtered records with knows_sql == event_value,
    # rounded to 2 decimal places.
    pass

if __name__ == "__main__":
    print(conditional_probability(records, "CAC"))

Bonus (Optional):

Extend your function to also compute the reverse conditional probability: given a student knows SQL, the probability they are from the CAC branch. Use the same reduced-sample-space approach.

Submission Format:

Paste your complete answer (including code) into the text box on the platform, following the structure shown in the Starter Code above.
