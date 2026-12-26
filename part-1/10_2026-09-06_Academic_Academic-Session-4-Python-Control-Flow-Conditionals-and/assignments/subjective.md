# Python Control Flow - Conditionals and Loops - Subjective

- **Assignment ID:** `83162`
- **Lecture:** Academic Session 4 - Python Control Flow - Conditionals and Loops
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

A backend engineer is building a small utility that flags certain multiples of a value for a report — specifically, the multiples that are odd. Given a positive integer n entered by the user, print n's first 10 multiples, but only the ones that are odd, separated by spaces on a single line.

2. Approach:


Read the input value and convert it to an integer with int(), since input() always returns a string.

Loop i from 1 to 10, inclusive, using range().

For each i, compute the multiple n * i.

Use the modulo operator to test whether that multiple is odd (its remainder when divided by 2 is not 0).

Print only the qualifying multiples, space-separated, using the end parameter instead of the default newline.


3. Expected Output:

Sample input:

3

Expected output for that input:

3 9 15 21 27

4. Starter Code:

# Read the number from the user
n = int(input())

# TODO: loop i from 1 to 10 (inclusive) to generate n's first 10 multiples
# TODO: for each multiple, use the modulo operator to check if it is odd
# TODO: print only the odd multiples, separated by spaces, on the same line

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
