# AI Map and Program Overview - Objective

- **Assignment ID:** `82506`
- **Lecture:** Academic Session 1 - AI Map and Program Overview
- **LMS Status:** `completed` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ`)

A senior data analyst wants to store a city name for a customer profile using a variable name that will run without a syntax error, following Python's variable naming rules.

Which of these assignments is syntactically valid?
📊
Score: 1
`first_city = "Mumbai"`
✓ Your Correct Answer
`1st_city = "Mumbai"`
`first-city = "Mumbai"`
`First City = "Mumbai"`
Answer Explanation:

A) Correct — the name starts with an alphabet letter and joins the two words with an underscore, following the snake_case convention; the camelCase version, firstCity, would be equally valid, since Python permits either style and leaves the choice to team convention rather than enforcing one.

B) Wrong — a variable name may never start with a digit, and 1st_city starts with 1, which causes a syntax error.

C) Wrong — hyphens are never allowed anywhere in a variable name, so first-city is invalid.

D) Wrong — a space between "First" and "City" is not permitted inside a single variable name.

---

## Question 2 (`Multi-Select`)

A security engineer is auditing the following Colab cell before it ships to production, checking each statement independently for validity and, for the statements that would execute without error, predicting their output:

UserID = 101
userid = "guest"
_active_flag = True
2fa_enabled = False

print(type(UserID))
print(type(userid))
print(type(_active_flag))

Which of the following statements about this audit are accurate?
📊
Score: 0
`print(type(_active_flag))` outputs `<class 'bool'>` only if written as lowercase `true`
`UserID` and `userid` are two distinct variables because Python names are case-sensitive
✓ Your Correct Answer
`2fa_enabled = False` causes a syntax error because the name starts with a digit
✓ Your Correct Answer
`print(type(UserID))` outputs `<class 'int'>`, since `101` has no decimal point
★ Correct Answer (Not Selected)
Answer Explanation:

A) Wrong — _active_flag is already written correctly as the capitalized True, which is what makes type() report <class 'bool'> in the first place; writing it as lowercase true would not produce this output, it would instead raise a "name is not defined" error, since Python only recognizes the capitalized True/False as boolean values.

B) Correct — because Python is case-sensitive, UserID and userid are treated as two completely separate variable names, even though they differ only in capitalization.

C) Correct — a variable name can never start with a digit, which is exactly the rule 2fa_enabled breaks, causing a syntax error before the cell can even run.

D) Correct — 101 has no decimal point, making it an integer, so type() correctly reports <class 'int'>.

---

## Question 3 (`MCQ`)

A backend engineer writes the following two lines in a single Google Colab code cell and runs the cell once:

print("Step 1 complete")
print("Step 2 complete")

What appears on the screen when this cell runs?
📊
Score: 1
`Step 1 complete Step 2 complete` on a single line, separated by one space
`Step 1 completeStep 2 complete` on a single line, with no space between them
`Step 1 complete` and `Step 2 complete` printed on two separate lines
✓ Your Correct Answer
An error, because two separate `print()` calls cannot run inside the same cell
Answer Explanation:

A) Wrong — the two lines are never merged onto one line at all; a single space between values only happens with comma-separated values inside one print() call, not two separate calls.

B) Wrong — for the same reason as A, the two calls do not merge into a single line with no space between them either.

C) Correct — the print() function's end parameter defaults to a newline character, so every separate print() call automatically moves the cursor to a new line before the next output, exactly as print("A"), print("B"), print("C") each land on their own line.

D) Wrong — multiple print() statements run fine, one after another, inside a single cell; nothing about this code raises an error.

---

## Question 4 (`MCQ`)

A product manager reviewing sample code wants to understand why these two lines behave differently before running them:

print("10 / 2")
print(10 / 2)

Which option correctly explains what each line prints, in order, and why?
📊
Score: 1
`5.0` first, then the literal text `10 / 2` second
`5` first, then the literal text `10 / 2` second
The literal text `10 / 2` first, then `5` second
The literal text `10 / 2` first, then `5.0` second
✓ Your Correct Answer
Answer Explanation:

A) Wrong — this reverses the order of the two lines; the quoted text is printed first, not second.

B) Wrong — the order is correct, but the unquoted division should evaluate to 5.0, not the integer 5, since Python's division operator always returns a float.

C) Wrong — the order is correct, but the result is wrongly given as 5 instead of 5.0, again ignoring that division always returns a float.

D) Correct — anything written inside quotes prints exactly as written, so print("10 / 2") outputs the literal text first; the second line has no quotes, so Python evaluates it, and because division always returns a float, 10 / 2 evaluates to 5.0.

---

## Question 5 (`Multi-Select`)

A junior ML engineer writes the following two lines in a Colab cell:

is_active = True
print(is_Active)

What happens when this code runs, and why?
📊
Score: 0
It prints `True`, because Python treats `is_active` and `is_Active` as the same variable name
It raises a "name is not defined" error, because `is_active` and `is_Active` are different variable names due to case sensitivity
★ Correct Answer (Not Selected)
It prints `False`, because Python automatically flips mismatched capitalization to the opposite boolean value
It raises a syntax error, because boolean-related variable names cannot contain capital letters
✗ Your Incorrect Answer
Answer Explanation:

A) Wrong — case sensitivity means the two names are never treated as identical, so this scenario cannot print True.

B) Correct — Python is case-sensitive, so is_active and is_Active are two distinct names; only is_active was ever assigned a value, so referencing is_Active triggers a "name is not defined" error, the same kind of error produced when a lowercase false is used instead of the required capitalized False.

C) Wrong — this invents a Python behavior (auto-flipping booleans on a capitalization mismatch) that does not exist; assuming names are case-insensitive is a common programming mistake for beginners.

D) Wrong — capital letters are allowed inside variable names generally; the actual problem here is an undefined name, not a syntax error.

---

## Question 6 (`Multi-Select`)

A DevOps engineer is reviewing a list of proposed variable names before approving a script for merge.

Which of these variable names are syntactically valid in Python?
📊
Score: 0
`2nd_region = "North"`
`region name = "South"`
✗ Your Incorrect Answer
`_region = "East"`
✓ Your Correct Answer
`region2 = "West"`
✓ Your Correct Answer
Answer Explanation:

A) Wrong — a variable name can never start with a digit, and 2nd_region starts with 2, which causes a syntax error.

B) Wrong — spaces are never allowed anywhere inside a variable name; this is exactly the kind of naming mistake the snake_case (region_name) or camelCase (regionName) conventions exist to avoid.

C) Correct — a variable name may start with an underscore, so _region is valid.

D) Correct — the name starts with an alphabet letter, and digits are permitted anywhere after the first character, so region2 is valid.

---

## Question 7 (`MCQ`)

A new coding bootcamp student is asked to first describe, in plain English, every step needed to sort a list of numbers before writing a single line of code. Only once those plain-English steps are ready does the student translate them into working Python statements that a computer can execute.

What is the correct term for this plain-English, language-independent set of step-by-step instructions?
📊
Score: 1
An algorithm — step-by-step instructions to solve a problem, independent of any language
✓ Your Correct Answer
A program — the running implementation of those instructions on a machine
A programming language — the tool used to communicate with a computer
The syntax — the grammatical rules a language's statements must follow
Answer Explanation:

A) Correct — an algorithm is pure logic, not tied to any specific language, and can be expressed in a human language like plain English; this language-independent form is also called pseudocode.

B) Wrong — a program is what results after the algorithm is implemented in a language a machine can run, and the student in this scenario has not written any code yet.

C) Wrong — a programming language (such as Python, valued for its easy, English-like syntax and its rich libraries, e.g. NumPy and Pandas) is the tool used to communicate with the computer, not the plain-English description of the steps itself.

D) Wrong — syntax refers to the grammatical rules a language enforces on its statements, which is a different concept from a language-independent set of steps.

---

## Question 8 (`MCQ`)

A student opens a brand-new Google Colab notebook for the first module. They want to add a heading titled "Variables" so that it later shows up automatically in Colab's generated table of contents, and they also want to write one line of executable Python code right below it.

Which pair of cell types should the student use for the heading and the code line, respectively?
📊
Score: 1
A code cell for the heading and a text cell for the Python line
A text cell for the heading and a code cell for the Python line
✓ Your Correct Answer
A code cell for both, since Colab only has one kind of cell
A text cell for both, since Colab renders code the same way as notes
Answer Explanation:

A) Wrong — this reverses the two cell types; a heading placed in a code cell never reaches the table of contents, and Python written in a text cell never executes.

B) Correct — Colab's table of contents is generated from headings placed in text cells, while executable Python must live in a code cell, so this pairing is the only one that satisfies both requirements.

C) Wrong — Colab explicitly offers two distinct cell types, text and code, chosen separately whenever a new cell is added; a # comment (added with Ctrl + / on selected lines) inside a code cell does not turn that cell into a text cell.

D) Wrong — a text cell is for notes and headings only and never executes Python; only a code cell runs statements.

---

## Question 9 (`Multi-Select`)

A product manager is reviewing the following Colab cell submitted by a new hire before a demo:

score = 20
score = 35
label = "Level" + "Up"
combo = "5" + "5"
total = 5 + 5

print(score)
print(label)
print(combo)
print(total)

Which of the following statements correctly predict the final value held by each variable once this snippet finishes running?
📊
Score: 1
`print(score)` outputs `35`, because a variable always holds only its most recently assigned value
✓ Your Correct Answer
`print(combo)` outputs the number `10`, because Python treats quoted numeric text as if it were an actual number here
`print(label)` outputs `LevelUp`, because concatenating two strings with `+` joins them without inserting a space
✓ Your Correct Answer
`print(total)` outputs `10`, because `+` performs arithmetic addition when both operands are numbers
✓ Your Correct Answer
Answer Explanation:

A) Correct — score is reassigned from 20 to 35 using the assignment operator before it is printed, and a variable always stores only its latest assigned value, so 35 is printed.

B) Wrong — "5" and "5" are written inside quotes, so they are strings, not numbers, and + concatenates them into the two-character string "55" rather than adding them into the number 10.

C) Correct — "Level" and "Up" are both strings, so + performs string concatenation, joining them directly into LevelUp with no space inserted.

D) Correct — 5 and 5 are both numbers, so + performs straightforward arithmetic addition, giving 10; this is a plain evaluation, not the kind of subtler logical error that can hide in more complex code.

---

## Question 10 (`Multi-Select`)

A frontend developer runs the following Colab cell:

print("2", "+", "2")
print(2 + 2)
print("2 + 2")

Which of the following statements about this cell's output are correct?
📊
Score: 1
The first `print()` call outputs `2 + 2`, since comma-separated values print with a space
✓ Your Correct Answer
The second `print()` call outputs `4`, since the unquoted expression `2 + 2` is evaluated
✓ Your Correct Answer
The third `print()` call also outputs `4`, treating the quoted text as a math expression
All three `print()` calls end up producing exactly the same output on the screen
Answer Explanation:

A) Correct — when multiple comma-separated values are passed to print(), Python inserts a single space between them by default, so "2", "+", "2" prints as 2 + 2.

B) Correct — the unquoted expression 2 + 2 is evaluated as arithmetic, giving 4.

C) Wrong — text written inside quotes is always printed exactly as written rather than evaluated, so "2 + 2" prints the literal characters 2 + 2, not 4.

D) Wrong — the second call's output (4) differs from the first and third calls' output (2 + 2), so the three calls are not all identical.

---
