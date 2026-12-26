# Python Functions and File Handling - Subjective

- **Assignment ID:** `83362`
- **Lecture:** Academic Session 5 - Python Functions and File Handling
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write one Python function that grades a list of students and writes each result to a text file.

You are a backend engineer at an ed-tech company that relies on functions and file handling to email a result file to instructors after every test. Each student has marks out of a fixed total. Instructors want a plain text file listing each name with "pass" or "fail", using 40% as the passing cutoff.

2. Approach:


Define a function grade_students(students, total, filename) that takes a list of (name, marks) pairs, the total marks, and an output filename.

For each student, compute the percentage as marks divided by total, multiplied by 100.

Mark the student "pass" if the percentage is 40 or higher, otherwise mark "fail".

Open the output file in write mode and write one line per student in the format "name: result".

Close the file after writing every line so the changes are saved permanently.

Return the count of students marked "pass".


3. Expected Output:

Sample input:

students = [("Student A", 34), ("Student B", 41), ("Student C", 18), ("Student D", 45)]
total = 50
filename = "results.txt"

Expected output for that input:

The function call returns 3 (Student A scores 68% and passes, Student B scores 82% and passes, Student C scores 36% and fails, Student D scores 90% and passes).

The file results.txt should contain:

Student A: pass
Student B: pass
Student C: fail
Student D: pass

4. Starter Code:

# Sample input is already defined for you.
students = [("Student A", 34), ("Student B", 41), ("Student C", 18), ("Student D", 45)]
total = 50

def grade_students(students, total, filename):
    passed_count = 0
    file = open(filename, "w")
    for name, marks in students:
        # TODO: compute the percentage for this student
        # TODO: decide "pass" or "fail" using the 40% cutoff
        # TODO: write "name: result" as one line to the file
        # TODO: increment passed_count when the student passes
        pass
    file.close()
    return passed_count

if __name__ == "__main__":
    print(grade_students(students, total, "results.txt"))

Bonus (Optional):

Extend grade_students so it also writes a final summary line, such as "Total passed: 3", to the same file right before closing it. Not graded.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
