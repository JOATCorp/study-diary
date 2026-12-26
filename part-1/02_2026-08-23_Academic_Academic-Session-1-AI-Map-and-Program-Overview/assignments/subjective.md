# AI Map and Program Overview - Subjective

- **Assignment ID:** `82507`
- **Lecture:** Academic Session 1 - AI Map and Program Overview
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

As a hands-on programming exercise, a junior developer at a company is building a simple onboarding script for an internal tool, similar to how consumer apps greet a logged-in user by name instead of showing the same message to everyone. The developer must write one Python function that, given a new hire's name and department as text, builds a single three-line welcome message ready to be printed. In the finished tool this data would arrive via Python's input() function at runtime; for this task the function should accept the two values as parameters so it can be tested with fixed sample values.

2. Approach:


Build the first line by joining the text "Welcome, ", the name value, and "!" using the + operator.

Build the second line by joining the text "Department: " with the department value using +.

Find the data type of the name value and convert that type information into a string.

Build the third line by joining the text "Name type: " with the string from step 3 using +.

Join all three lines together using the newline character so a single print() call displays them on three separate lines.

Return the single combined string from the function — do not call print() inside the function itself.


3. Expected Output:

Sample input:

name = "Aditya"
department = "Data Science"

Expected output for that input:

Welcome, Aditya!
Department: Data Science
Name type: <class 'str'>

4. Starter Code:

def generate_welcome(name, department):
    # TODO: build and return the three-line welcome message described above
    pass

if __name__ == "__main__":
    print(generate_welcome("Aditya", "Data Science"))

Bonus (Optional): Extend generate_welcome to also accept an employee_id (a whole number) parameter, and add a fourth line, "ID type: <class 'int'>", using the same type-reporting technique as the name line. Not graded.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
