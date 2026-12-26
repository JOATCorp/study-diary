# Personal AI & ML Diary — Complete Practice Question Bank & Keys


## Diary #1 (Part 1) — Academic Session 1 - AI Map and Program Overview (`23 Aug, 02:00 PM`)

### AI Map and Program Overview - Objective (`objective`)

**Q1 (mcq):** A senior data analyst wants to store a city name for a customer profile using a variable name that will run without a syntax error, following Python's variable naming rules.
Which of these assignments is syntactically valid?
- A. `first_city = "Mumbai"`
- B. `1st_city = "Mumbai"`
- C. `first-city = "Mumbai"`
- D. `First City = "Mumbai"`
- **Answer:** `A` — A) Correct — the name starts with an alphabet letter and joins the two words with an underscore, following the snake_case convention; the camelCase version, firstCity, would be equally valid, since Python permits either style and leaves the choice to team convention rather than enforcing one.

B) Wrong — a variable name may never start with a digit, and 1st_city starts with 1, which causes a syntax error.

C) Wrong — hyphens are never allowed anywhere in a variable name, so first-city is invalid.

D) Wrong — a space between "First" and "City" is not permitted inside a single variable name.

**Q2 (multi):** A security engineer is auditing the following Colab cell before it ships to production, checking each statement independently for validity and, for the statements that would execute without error, predicting their output:
UserID = 101
userid = "guest"
_active_flag = True
2fa_enabled = False
print(type(UserID))
print(type(userid))
print(type(_active_flag))
Which of the following statements about this audit are accurate?
- A. `print(type(_active_flag))` outputs `<class 'bool'>` only if written as lowercase `true`
- B. `UserID` and `userid` are two distinct variables because Python names are case-sensitive
- C. `2fa_enabled = False` causes a syntax error because the name starts with a digit
- D. `print(type(UserID))` outputs `<class 'int'>`, since `101` has no decimal point
- **Answer:** `B, C, D` — A) Wrong — _active_flag is already written correctly as the capitalized True, which is what makes type() report <class 'bool'> in the first place; writing it as lowercase true would not produce this output, it would instead raise a "name is not defined" error, since Python only recognizes the capitalized True/False as boolean values.

B) Correct — because Python is case-sensitive, UserID and userid are treated as two completely separate variable names, even though they differ only in capitalization.

C) Correct — a variable name can never start with a digit, which is exactly the rule 2fa_enabled breaks, causing a syntax error before the cell can even run.

D) Correct — 101 has no decimal point, making it an integer, so type() correctly reports <class 'int'>.

**Q3 (mcq):** A backend engineer writes the following two lines in a single Google Colab code cell and runs the cell once:
print("Step 1 complete")
print("Step 2 complete")
What appears on the screen when this cell runs?
- A. `Step 1 complete Step 2 complete` on a single line, separated by one space
- B. `Step 1 completeStep 2 complete` on a single line, with no space between them
- C. `Step 1 complete` and `Step 2 complete` printed on two separate lines
- D. An error, because two separate `print()` calls cannot run inside the same cell
- **Answer:** `C` — A) Wrong — the two lines are never merged onto one line at all; a single space between values only happens with comma-separated values inside one print() call, not two separate calls.

B) Wrong — for the same reason as A, the two calls do not merge into a single line with no space between them either.

C) Correct — the print() function's end parameter defaults to a newline character, so every separate print() call automatically moves the cursor to a new line before the next output, exactly as print("A"), print("B"), print("C") each land on their own line.

D) Wrong — multiple print() statements run fine, one after another, inside a single cell; nothing about this code raises an error.

**Q4 (mcq):** A product manager reviewing sample code wants to understand why these two lines behave differently before running them:
print("10 / 2")
print(10 / 2)
Which option correctly explains what each line prints, in order, and why?
- A. `5.0` first, then the literal text `10 / 2` second
- B. `5` first, then the literal text `10 / 2` second
- C. The literal text `10 / 2` first, then `5` second
- D. The literal text `10 / 2` first, then `5.0` second
- **Answer:** `D` — A) Wrong — this reverses the order of the two lines; the quoted text is printed first, not second.

B) Wrong — the order is correct, but the unquoted division should evaluate to 5.0, not the integer 5, since Python's division operator always returns a float.

C) Wrong — the order is correct, but the result is wrongly given as 5 instead of 5.0, again ignoring that division always returns a float.

D) Correct — anything written inside quotes prints exactly as written, so print("10 / 2") outputs the literal text first; the second line has no quotes, so Python evaluates it, and because division always returns a float, 10 / 2 evaluates to 5.0.

**Q5 (mcq):** A junior ML engineer writes the following two lines in a Colab cell:
is_active = True
print(is_Active)
What happens when this code runs, and why?
- A. It prints `True`, because Python treats `is_active` and `is_Active` as the same variable name
- B. It raises a "name is not defined" error, because `is_active` and `is_Active` are different variable names due to case sensitivity
- C. It prints `False`, because Python automatically flips mismatched capitalization to the opposite boolean value
- D. It raises a syntax error, because boolean-related variable names cannot contain capital letters
- **Answer:** `B` — A) Wrong — case sensitivity means the two names are never treated as identical, so this scenario cannot print True.

B) Correct — Python is case-sensitive, so is_active and is_Active are two distinct names; only is_active was ever assigned a value, so referencing is_Active triggers a "name is not defined" error, the same kind of error produced when a lowercase false is used instead of the required capitalized False.

C) Wrong — this invents a Python behavior (auto-flipping booleans on a capitalization mismatch) that does not exist; assuming names are case-insensitive is a common programming mistake for beginners.

D) Wrong — capital letters are allowed inside variable names generally; the actual problem here is an undefined name, not a syntax error.

**Q6 (multi):** A DevOps engineer is reviewing a list of proposed variable names before approving a script for merge.
Which of these variable names are syntactically valid in Python?
- A. `2nd_region = "North"`
- B. `region name = "South"`
- C. `_region = "East"`
- D. `region2 = "West"`
- **Answer:** `C, D` — A) Wrong — a variable name can never start with a digit, and 2nd_region starts with 2, which causes a syntax error.

B) Wrong — spaces are never allowed anywhere inside a variable name; this is exactly the kind of naming mistake the snake_case (region_name) or camelCase (regionName) conventions exist to avoid.

C) Correct — a variable name may start with an underscore, so _region is valid.

D) Correct — the name starts with an alphabet letter, and digits are permitted anywhere after the first character, so region2 is valid.

**Q7 (mcq):** A new coding bootcamp student is asked to first describe, in plain English, every step needed to sort a list of numbers before writing a single line of code. Only once those plain-English steps are ready does the student translate them into working Python statements that a computer can execute.
What is the correct term for this plain-English, language-independent set of step-by-step instructions?
- A. An algorithm — step-by-step instructions to solve a problem, independent of any language
- B. A program — the running implementation of those instructions on a machine
- C. A programming language — the tool used to communicate with a computer
- D. The syntax — the grammatical rules a language's statements must follow
- **Answer:** `A` — A) Correct — an algorithm is pure logic, not tied to any specific language, and can be expressed in a human language like plain English; this language-independent form is also called pseudocode.

B) Wrong — a program is what results after the algorithm is implemented in a language a machine can run, and the student in this scenario has not written any code yet.

C) Wrong — a programming language (such as Python, valued for its easy, English-like syntax and its rich libraries, e.g. NumPy and Pandas) is the tool used to communicate with the computer, not the plain-English description of the steps itself.

D) Wrong — syntax refers to the grammatical rules a language enforces on its statements, which is a different concept from a language-independent set of steps.

**Q8 (mcq):** A student opens a brand-new Google Colab notebook for the first module. They want to add a heading titled "Variables" so that it later shows up automatically in Colab's generated table of contents, and they also want to write one line of executable Python code right below it.
Which pair of cell types should the student use for the heading and the code line, respectively?
- A. A code cell for the heading and a text cell for the Python line
- B. A text cell for the heading and a code cell for the Python line
- C. A code cell for both, since Colab only has one kind of cell
- D. A text cell for both, since Colab renders code the same way as notes
- **Answer:** `B` — A) Wrong — this reverses the two cell types; a heading placed in a code cell never reaches the table of contents, and Python written in a text cell never executes.

B) Correct — Colab's table of contents is generated from headings placed in text cells, while executable Python must live in a code cell, so this pairing is the only one that satisfies both requirements.

C) Wrong — Colab explicitly offers two distinct cell types, text and code, chosen separately whenever a new cell is added; a # comment (added with Ctrl + / on selected lines) inside a code cell does not turn that cell into a text cell.

D) Wrong — a text cell is for notes and headings only and never executes Python; only a code cell runs statements.

**Q9 (multi):** A product manager is reviewing the following Colab cell submitted by a new hire before a demo:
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
- A. `print(score)` outputs `35`, because a variable always holds only its most recently assigned value
- B. `print(combo)` outputs the number `10`, because Python treats quoted numeric text as if it were an actual number here
- C. `print(label)` outputs `LevelUp`, because concatenating two strings with `+` joins them without inserting a space
- D. `print(total)` outputs `10`, because `+` performs arithmetic addition when both operands are numbers
- **Answer:** `A, C, D` — A) Correct — score is reassigned from 20 to 35 using the assignment operator before it is printed, and a variable always stores only its latest assigned value, so 35 is printed.

B) Wrong — "5" and "5" are written inside quotes, so they are strings, not numbers, and + concatenates them into the two-character string "55" rather than adding them into the number 10.

C) Correct — "Level" and "Up" are both strings, so + performs string concatenation, joining them directly into LevelUp with no space inserted.

D) Correct — 5 and 5 are both numbers, so + performs straightforward arithmetic addition, giving 10; this is a plain evaluation, not the kind of subtler logical error that can hide in more complex code.

**Q10 (multi):** A frontend developer runs the following Colab cell:
print("2", "+", "2")
print(2 + 2)
print("2 + 2")
Which of the following statements about this cell's output are correct?
- A. The first `print()` call outputs `2 + 2`, since comma-separated values print with a space
- B. The second `print()` call outputs `4`, since the unquoted expression `2 + 2` is evaluated
- C. The third `print()` call also outputs `4`, treating the quoted text as a math expression
- D. All three `print()` calls end up producing exactly the same output on the screen
- **Answer:** `A, B` — A) Correct — when multiple comma-separated values are passed to print(), Python inserts a single space between them by default, so "2", "+", "2" prints as 2 + 2.

B) Correct — the unquoted expression 2 + 2 is evaluated as arithmetic, giving 4.

C) Wrong — text written inside quotes is always printed exactly as written rather than evaluated, so "2 + 2" prints the literal characters 2 + 2, not 4.

D) Wrong — the second call's output (4) differs from the first and third calls' output (2 + 2), so the three calls are not all identical.

### AI Map and Program Overview - Subjective (`subjective`)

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


## Diary #2 (Part 1) — Academic Session 2 - Python Basics - Variables and Data Types (`2026-08-29`)

### Python Basics - Variables and Data Types - Objective (`objective`)

**Q1 (multi):** An engineering manager is auditing four independent Python snippets for a training exercise:
# Snippet 1
p = "9"
q = "6"
print(p + q)
# Snippet 2
r = int("12") + 3
print(r)
# Snippet 3
print("E" in "Delivery")
# Snippet 4
print((4 ** 2) - (3 % 2))
The manager evaluates the following claims about what each snippet prints.
Which of these claims are correct?
- A. Snippet 2 prints `15` (integer conversion and addition)
- B. Snippet 3 prints `True` (uppercase `E` in lowercase-only string)
- C. Snippet 1 prints `15` (numeric addition of strings)
- D. Snippet 4 prints `15` (exponentiation and modulus)
- **Answer:** `A, D` — Snippet 2 prints 15 (int('12') + 3) and Snippet 4 prints 15 (16 - 1). Snippet 1 concatenates strings to '96' and Snippet 3 prints False because 'Delivery' has no uppercase 'E'.

**Q2 (multi):** A frontend developer is validating the conditional logic of a form-checking script and needs to know which comparison expressions evaluate to True.
7 <= 7
9 > 10
3 >= 2
6 != 6
Which of these expressions evaluate to True?
- A. `7 <= 7`
- B. `9 > 10`
- C. `3 >= 2`
- D. `6 != 6`
- **Answer:** `A, C` — 7 <= 7 and 3 >= 2 evaluate to True, while 9 > 10 and 6 != 6 evaluate to False.

**Q3 (multi):** A data engineer is auditing type-casting and floor-division behavior before writing a report, using these four expressions: int(7.9), int(-6.8), -13 // 4, and -13 // 5. The engineer evaluates the following claims about what each expression evaluates to.
Which of these claims are correct?
- A. `int(7.9)` gives `8` by rounding to the nearest whole number
- B. `int(-6.8)` gives `-6` via truncation toward zero (not flooring)
- C. `-13 // 4` gives `-3` by dropping the decimal part
- D. `-13 // 5` gives `-3` via floor to the largest integer ≤ result
- **Answer:** `B, D` — int(-6.8) truncates toward zero to -6, and -13 // 5 floors -2.6 to -3. Meanwhile int(7.9) is 7 and -13 // 4 is -4.

**Q4 (mcq):** A backend engineer is reviewing a teammate's code and must flag any variable name that breaks Python's naming rules before the code is merged. The candidate names are:
market@share
1stQuarter
customer-id
customerID
Which one of these names follows Python's variable naming rules?
- A. `market@share`
- B. `1stQuarter`
- C. `customer-id`
- D. `customerID`
- **Answer:** `D` — customerID is the only valid Python identifier; the others contain '@', start with a digit, or contain '-'.

**Q5 (multi):** A QA engineer is reviewing conditional test assertions built from logical operators and needs to identify which of the following evaluate to True.
(6 > 2) and (1 > 5)
not (2 > 9)
(6 > 2) or (1 > 5)
not (3 == 3)
Which of these expressions evaluate to True?
- A. `(6 > 2) and (1 > 5)` — and requires all true
- B. `not (2 > 9)` — negation flips false
- C. `(6 > 2) or (1 > 5)` — or needs one true
- D. `not (3 == 3)` — negation flips true
- **Answer:** `B, C` — not (2 > 9) is True because 2 > 9 is False, and (6 > 2) or (1 > 5) is True because the left side is True.

**Q6 (mcq):** A DevOps engineer is tracing through the following compound-assignment sequence to debug a monitoring script:
x = 8
x = x - 3
x -= 4
x *= 2
x /= 4
print(x)
What value does this script print?
- A. Integer `0`
- B. Float `1.0`
- C. Float `0.5`
- D. Integer `2`
- **Answer:** `C` — x goes 8 -> 5 -> 1 -> 2, and x /= 4 performs true division to yield float 0.5.

**Q7 (mcq):** A junior developer is exploring Python's type() function to understand how values are categorized before writing a data-validation script. They run the following four lines in a Python shell:
type(True)
type("True")
type(1)
type(1.0)
Which option correctly lists the four results in order?
- A. `str`, `bool`, `int`, `float`
- B. `bool`, `str`, `int`, `float`
- C. `bool`, `bool`, `int`, `float`
- D. `bool`, `str`, `float`, `int`
- **Answer:** `B` — True is bool, "True" is str, 1 is int, and 1.0 is float.

**Q8 (mcq):** A product manager is testing a script that is supposed to add two numbers entered by the user. The script reads both values with input() and adds them directly, with no casting: n1 = input(), n2 = input(), print(n1 + n2). During testing, the manager enters 7 at the first prompt and 8 at the second.
What does the script print?
- A. `15` (numeric addition)
- B. `7.8` (decimal output)
- C. `78` (string concatenation)
- D. A `TypeError` exception
- **Answer:** `C` — input() returns strings, so n1 + n2 concatenates '7' and '8' into '78'.

**Q9 (mcq):** A mobile app developer is writing a script that reads a package's weight from the user, must support decimal weights such as 2.5, and then prints double the weight.
Which casting approach should the developer use when reading the weight?
- A. Cast the input with `int()` to match the age-calculator pattern for whole numbers
- B. Cast the input with `float()` to match the rectangle-area pattern for decimals
- C. Skip casting entirely; `input()` already returns numeric values ready for arithmetic
- D. Cast with `int()` first, then multiply the resulting string by 2 as a workaround
- **Answer:** `B` — Using float() preserves decimal weights like 2.5 for arithmetic.

**Q10 (mcq):** A senior data analyst is reviewing floor-division behavior for negative numbers before writing a report. They evaluate the following four expressions in Python:
-15 // 4
-15 // 5
17 // 4
-17 // 4
Which option correctly matches what Python actually returns for these four expressions, in order?
- A. `-4`, `-3`, `4`, `-5`
- B. `-3`, `-3`, `4`, `-4`
- C. `-4`, `-3`, `4`, `-4`
- D. `-3`, `-3`, `4`, `-5`
- **Answer:** `A` — Floor division rounds toward negative infinity: -15 // 4 is -4, -15 // 5 is -3, 17 // 4 is 4, and -17 // 4 is -5.

### Python Basics - Variables and Data Types - Subjective (`subjective`)

1. Problem Statement:

A backend engineer at a small e-commerce company is building a lightweight order-total checker for an internal admin tool. The tool receives a product's price and the quantity ordered as separate text values — exactly the way Python's input() naturally returns them — and must report the total cost and flag orders large enough to qualify for free shipping. Build a solve function that takes these two raw text values, converts them to the correct numeric types, computes the total cost, and determines whether a free-shipping message applies using a single conditional (if) statement with no else branch.

2. Approach:

Treat price_str and quantity_str as the raw text values input() would return.

Cast price_str to a floating-point number (it can include decimals) and quantity_str to an integer.

Compute total by multiplying the two casted values.

Using a single conditional (if) statement (the if condition: pattern, no else), set a message to "Free shipping applied" only when total is strictly greater than 500; otherwise leave the message empty.

Return both total and the message so the caller can print them.

3. Expected Output:

Sample input:

price_str = "150.5"
quantity_str = "4"

Expected output for that input:

602.0
Free shipping applied

4. Starter Code:

SAMPLE_PRICE = "150.5"
SAMPLE_QUANTITY = "4"

def solve(price_str, quantity_str):
    price = None      # TODO: cast price_str to a float
    quantity = None    # TODO: cast quantity_str to an int
    total = None         # TODO: compute total cost
    message = ""           # TODO: set to "Free shipping applied" using a single if statement (no else)
    return total, message

if __name__ == "__main__":
    total, message = solve(SAMPLE_PRICE, SAMPLE_QUANTITY)
    print(total)
    if message:
        print(message)

Bonus (Optional):

Extend solve to apply a 10% discount to total whenever quantity is greater than or equal to 10, using the comparison operators covered, before checking the free-shipping threshold. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #3 (Part 1) — Academic Session 3 - Python Data Types and Type Conversion (`2026-08-30`)

### Python Data Types and Type Conversion - Objective (`objective`)

**Q1 (mcq):** A DevOps engineer is writing a quick sanity check and evaluates the following expression in a Python shell: print(3 % 7).
What value does this expression print?
- A. 7, because the divisor is what gets returned when the dividend is the smaller number.
- B. 0, because 3 // 7 (floor division) evaluates to 0 first, and that becomes the printed result.
- C. 3, because when the number being divided is smaller than the divisor, the entire dividend becomes the remainder.
- D. 0.428571..., because 3 / 7 (true division) is what the modulo operator actually returns.
- **Answer:** `C` — 3 % 7 evaluates to 3 because when the non-negative dividend is smaller than the divisor, the remainder is the dividend itself.

**Q2 (mcq):** "A learner wrote the following code to find the larger of two numbers, A and B:
if A > B:
    print(A)
else:
    print(B)
They test it with A = 6 and B = 6. The output is 6, which looks correct — but an instructor still flags the code as having a hidden problem.
What is the issue with this code?"
- A. The code is fully correct as written, because it happens to output the right value of 6 for this particular test case, and no further condition is ever needed for any pair of inputs.
- B. The comparison operator `>` should simply be replaced everywhere with `>=`, so that the `if` branch executes instead of the `else` branch whenever the two values are equal.
- C. When `A` and `B` are equal, the code falls into the `else` branch and prints `B`, silently treating equality as "B is greater" instead of reporting it, even though the number printed is correct here.
- D. The code will throw a runtime error and crash immediately whenever `A` and `B` happen to be exactly equal to one another, without printing anything at all.
- **Answer:** `C` — When A == B, A > B is False so control enters the else branch and prints B without handling or reporting equality.

**Q3 (multi):** A team lead is training new engineers on elif-based conditional chains and lists several claims about the general pattern if <cond1>: A  elif <cond2>: B  else: C.
Which of the following claims about this pattern are correct?
- A. `<cond2>` is evaluated on every single run of the chain, regardless of whether `<cond1>` has already evaluated to true or false.
- B. If `<cond1>` evaluates to true, `<cond2>` is never evaluated at all, even when `<cond2>` would also have been true.
- C. This pattern always requires at least one `elif` branch between the `if` and the `else`; zero `elif` branches is not allowed.
- D. The `else` block executes only when both `<cond1>` and `<cond2>` have evaluated to false, with neither one ever matching.
- **Answer:** `B, D` — elif short-circuits if an earlier condition is True, and the else block runs only when all preceding if/elif conditions are False.

**Q4 (mcq):** A site reliability engineer is classifying shipment weights into three non-overlapping bands — "light" for under 10kg, "medium" for 10 to 50kg inclusive, and "heavy" for above 50kg — and wants a conditional structure that avoids unnecessary checks once a matching band is found.
Which implementation should the engineer choose?
- A. A single `if`/`elif`/`else` chain, ordered low to high, dropping the lower bound once the chain already guarantees it.
- B. Three independent `if` statements, each checking its own weight range on every run, with no `elif` connecting any of them together.
- C. A single `if` statement nested three levels deep, with no `elif` branch and no `else` fallback anywhere in the structure.
- D. Three independent `if` statements, each condition combined with `and` to double-check the boundaries of the adjacent bands as well, just in case.
- **Answer:** `A` — A single ordered if/elif/else chain avoids redundant checks and lets subsequent elif branches omit already-ruled-out lower bounds.

**Q5 (multi):** An engineering manager is simplifying an elif chain that classifies employee tenure (in years) into bands: below 2 years is "junior", 2 to 5 years inclusive is "mid", and above 5 years is "senior". The original, explicit code is:
if years < 2:
    level = "junior"
elif years >= 2 and years <= 5:
    level = "mid"
else:
    level = "senior"
Which of the following changes to the middle condition preserve the original behavior for every possible value of years?
- A. Leaving the middle condition exactly as `years >= 2 and years <= 5:`, unchanged from the original chain.
- B. Rewriting the middle condition as `elif years >= 2:`, dropping the upper bound instead of the lower one.
- C. Rewriting the middle condition as `elif years <= 5:`, since reaching that `elif` already guarantees `years >= 2` is true.
- D. Rewriting the `if` line to `if years <= 2:`, while leaving the middle condition as `years >= 2 and years <= 5:` unchanged.
- **Answer:** `A, C` — Keeping years >= 2 and years <= 5 preserves behavior, and simplifying to years <= 5 is equivalent because years < 2 already failed.

**Q6 (mcq):** A data analyst is reviewing two versions of the same classification logic before a code review. Both versions are run with score = 40.
Version 1:
if score < 25:
    print("low")
if score >= 25 and score <= 75:
    print("medium")
if score > 75:
    print("high")
Version 2:
if score < 25:
    print("low")
elif score <= 75:
    print("medium")
else:
    print("high")
Which statement correctly identifies the key difference in evaluation between the two versions?
- A. Version 1 evaluates all three independent `if` conditions on every run even after one has matched, while Version 2 stops checking once a condition is found true.
- B. Version 1 and Version 2 differ in printed output for some values of `score`, because independent `if` statements cannot express the exact same ranges the way `elif` does here.
- C. Version 2 raises a syntax error because dropping the lower bound in its `elif` condition leaves part of the intended range completely unchecked.
- D. Version 1 is invalid Python because a sequence of independent `if` statements always needs a trailing `else` block at its very end.
- **Answer:** `A` — Independent if statements always evaluate all conditions, whereas an if/elif/else chain stops once a true condition is matched.

**Q7 (multi):** A platform engineer wrote the following order-sensitive conditional (elif) chain to classify integers by divisibility by 4 and 6:
if number % 4 == 0:
    print("divisible by only 4")
elif number % 4 == 0 and number % 6 == 0:
    print("divisible by both 4 and 6")
elif number % 6 == 0:
    print("divisible by only 6")
else:
    print("not divisible by 4 or 6")
The engineer runs this exact code for four values of number: 8, 12, 18, and 7.
Which of the following statements about running this code on these four values are correct?
- A. For `number = 8`, the code prints "not divisible by 4 or 6", even though 8 is divisible by 4.
- B. For `number = 12`, the code prints "divisible by only 4", which is factually incorrect because 12 is divisible by both 4 and 6.
- C. For `number = 18`, the code prints "divisible by only 6", which is the factually correct classification for 18.
- D. For `number = 7`, the code prints "not divisible by 4 or 6", which is the correct classification.
- **Answer:** `B, C, D` — 12 matches the first branch and misprints 'divisible by only 4', 18 falls through to 'divisible by only 6', and 7 hits the else branch; 8 prints 'divisible by only 4'.

**Q8 (mcq):** A quality-assurance engineer runs the following snippet:
x = 2 ** 4
if x > 20:
    print("A")
elif x > 10:
    print("B")
else:
    print("C")
What does this program print?
- A. The program prints "A", since `2 ** 4` is already greater than 20 before any other condition is checked.
- B. The program prints "C", since neither the `if` condition nor the `elif` condition ever evaluates to true here.
- C. The program prints both "B" and "C", since two separate branches of the chain end up matching at once.
- D. The program prints "B", since `2 ** 4` is greater than 10 but not greater than 20, so the `elif` branch runs.
- **Answer:** `D` — x = 2 ** 4 = 16, which fails x > 20 and matches elif x > 10, printing 'B'.

**Q9 (multi):** A junior engineer wrote the following program to assign a shipping tier and print a remainder check for an order:
if order_value > 100:
    tier = "gold"
elif order_value > 50:
    tier = "silver"
else:
    tier = "bronze"
remainder = order_value % 7
print(tier, remainder)
A colleague traces this program by hand for three values: order_value = 45, order_value = 3, and order_value = 120.
Which of the following statements about tracing this code are correct?
- A. For `order_value = 45`, the program prints `bronze 3`, since neither `order_value > 100` nor `order_value > 50` is true, and `45 % 7` leaves a remainder of 3.
- B. For `order_value = 3`, the program prints `bronze 3`, because when the dividend (3) is smaller than the divisor (7), the entire dividend becomes the remainder.
- C. For `order_value = 120`, the program prints `gold 1`, because the `elif order_value > 50` branch is checked and found true before the `if` branch ever runs.
- D. Replacing `if order_value > 100:` with `if order_value = 100:` would still correctly check whether `order_value` equals 100, since `=` and `==` behave identically inside a condition.
- **Answer:** `A, B` — Both order_value = 45 and 3 hit the else branch ('bronze') with remainder 3; option 2 gives a false reason (elif is not checked before if).

**Q10 (mcq):** A backend engineer is mentoring a new teammate on Python control flow and wants to explain how an elif condition behaves inside a conditional chain such as if <cond1>: ... elif <cond2>: ... else: ....
Which statement correctly describes how an elif condition is evaluated?
- A. Every `elif` condition in a chain is checked on each run, and the first true block found is the one that overrides any earlier match, regardless of order.
- B. An `elif` condition is checked only if every condition above it in the same chain — the `if` and any earlier `elif` — has already evaluated to false.
- C. An `elif` behaves exactly like an independent `if` statement, so every `elif` condition in the chain runs its own check no matter what happened earlier.
- D. An `elif` requires a matching `else` at the end of its chain, and without that trailing `else` present the whole chain simply fails to run at all.
- **Answer:** `B` — An elif condition is evaluated only if the initial if and every preceding elif condition in the chain evaluated to False.

### Python Data Types and Type Conversion - Subjective (`subjective`)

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


## Diary #4 (Part 1) — Academic Session 4 - Python Control Flow - Conditionals and Loops (`2026-09-06`)

### Python Control Flow - Conditionals and Loops - Objective (`objective`)

**Q1 (multi):** A senior data analyst is reviewing three snippets submitted by trainees, all intended to print the even numbers from 1 to 10.
Snippet 1:
i = 2
while i <= 10:
    print(i)
    i += 2
Snippet 2:
for i in range(1, 11):
    if i % 2 == 0:
        print(i)
Snippet 3:
for i in range(1, 10, 2):
    print(i)
Which snippets correctly print 2, 4, 6, 8, 10?
- A. Snippet 1, the while-loop version
- B. Snippet 2, the range-with-modulo version
- C. Snippet 3, the range-with-step-of-2 version
- D. None of the three snippets are correct
- **Answer:** `A, B` — Snippets 1 and 2 both print 2, 4, 6, 8, 10; Snippet 3 starts at 1 with step 2 and prints odd numbers.

**Q2 (mcq):** A product manager preparing a live demo asks a developer to make two log codes print on a single line instead of stacked on separate lines:
print(101, end=' ')
print(202)
What output does this code produce?
- A. 101 then 202, printed on two separate lines
- B. 101202, printed with no space in between
- C. A blank line printed before 101 202
- D. 101 202, printed on one line, space-separated
- **Answer:** `D` — Setting end=' ' replaces the default newline with a space, so 101 and 202 print on the same line separated by a space.

**Q3 (mcq):** A senior data analyst needs a for loop with print(i) in its body to print every multiple of 3 from 3 through 30, inclusive, and nothing else.
Which range() call produces exactly that sequence?
- A. range(3, 31, 3)
- B. range(3, 30, 3)
- C. range(3, 34, 3)
- D. range(0, 30, 3)
- **Answer:** `A` — range(3, 31, 3) starts at 3, steps by 3, and stops before 31, producing 3 through 30 inclusive.

**Q4 (multi):** A DevOps engineer is reviewing the behavior of the range() function before writing an on-call script.
Which of the following statements about range() are correct?
- A. `range()` cannot accept a negative step value to count downward
- B. `range(start, end, step)` always requires all three arguments to be given
- C. The end argument passed to `range()` is excluded from the sequence
- D. `range(7)` starts at 0 and stops before 7, using a default step of 1
- **Answer:** `C, D` — range() excludes the stop value, and range(7) defaults to start=0 and step=1, yielding 0 through 6.

**Q5 (multi):** A product manager is reviewing the following snippet used to tag qualifying batch IDs in a log line:
for i in range(15, 25):
    if i % 3 == 0:
        print(i, end='|')
Which of the following statements about this snippet's behavior are correct?
- A. The output is `15|18|21|24|`, with a trailing pipe and no newline
- B. `range(15, 24)` instead of `range(15, 25)` would still include 24
- C. The loop checks 10 numbers, 4 of which satisfy the modulo test
- D. Removing `end='|'` prints each qualifying number on its own line
- **Answer:** `A, C, D` — range(15, 25) checks 10 values (15..24), finds 4 multiples of 3 (15, 18, 21, 24), prints '15|18|21|24|', and removing end='|' restores newlines.

**Q6 (multi):** A backend engineer is reviewing the following snippet, which is meant to print the squares of 3 through 9:
for i in range(3, 10):
    print(i * i)
A teammate reviewing the snippet raises four claims about whether it behaves as intended.
Which of these claims hold up?
- A. `range(3, 10)` already covers the value 10, so no range change is needed
- B. This prints the squares of 3 through 9: 9, 16, 25, 36, 49, 64, 81
- C. Replacing `i * i` with `i ** 2` produces the same output values
- D. An equivalent `while` loop needs `i = 3`, `i <= 9`, and `i += 1` as steps
- **Answer:** `B, C, D` — range(3, 10) covers 3..9 so i * i prints 9 through 81; i ** 2 and a while loop from i=3 while i<=9 with i+=1 are equivalent.

**Q7 (mcq):** A DevOps engineer writes a script intended to print internal port numbers 3 through 9, inclusive:
for port in range(3, 9):
    print(port)
A teammate warns that this loop won't print the range the engineer expects. Which sequence of values does it actually print?
- A. Ports 3, 4, 5, 6, and 7
- B. Ports 4, 5, 6, 7, 8, and 9
- C. Ports 3, 4, 5, 6, 7, and 8
- D. Ports 3, 4, 5, 6, 7, 8, and 9
- **Answer:** `C` — range(3, 9) includes the start 3 and excludes the stop 9, printing 3, 4, 5, 6, 7, and 8.

**Q8 (mcq):** A data analyst writes the following code to classify a sensor reading:
if 7 < 3:
    print("Low")
elif 7 == 7:
    print("Medium")
else:
    print("High")
What does this code print?
- A. The output is "Low", because the first condition is true
- B. The output is "Medium", the first true branch in the chain
- C. The output is "High", because every earlier condition is false
- D. Nothing prints, because two conditions in the chain are true
- **Answer:** `B` — 7 < 3 is False and 7 == 7 is True, so the elif branch runs and prints 'Medium'.

**Q9 (mcq):** A backend engineer is mentoring a new hire whose custom loop keeps running forever. While reviewing the code together, the engineer points out that every loop needs three specific parts to run correctly and eventually stop.
Which three components must every loop include?
- A. Initialization, condition, and updation
- B. Declaration, iteration, and termination
- C. Assignment, comparison, and increment only
- D. A starting value, an ending value, and print
- **Answer:** `A` — Every loop requires initialization, a termination condition, and updation of the loop variable.

**Q10 (mcq):** A backend engineer's script hangs and has to be killed manually:
count = 5
while count > 0:
    print(count)
    count = count
Why does this loop never terminate, and what is the minimal fix?
- A. Use `count >= 0` instead of `count > 0` as the condition
- B. `count = count` never updates `count`; fix it to `count -= 1`
- C. `while` loops cannot contain a `print()` statement in their body
- D. Start `count` at 0 instead of 5, since 5 is too large a start
- **Answer:** `B` — count = count leaves count unchanged at 5 forever; changing it to count -= 1 ensures the loop terminates.

### Python Control Flow - Conditionals and Loops - Subjective (`subjective`)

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


## Diary #5 (Part 1) — Academic Session 5 - Python Functions and File Handling (`2026-09-11`)

### Python Functions and File Handling - Objective (`objective`)

**Q1 (multi):** A senior data analyst writes a function to compute tax and net pay for employee salaries, applying a flat 12% deduction rate:
def compute_payroll(salary):
    tax = 0.12 * salary
    net = salary - tax
    return tax, net
Which of the following are correct about calling compute_payroll(50000)?
- A. Calling compute_payroll(50000) prints 6000 44000 to the screen automatically because the function uses return.
- B. The function returns the tuple (6000.0, 44000.0), combining both the tax and the net pay in one return value.
- C. Storing the result in a variable lets the calling code later access both values using `result[0]` and `result[1]`.
- D. If the function used `print(tax, net)` instead of `return tax, net`, then result would store None instead of the two computed values.
- **Answer:** `B, C, D` — return tax, net returns the tuple (6000.0, 44000.0) without printing; elements are indexable via result[0]/result[1], whereas print() would return None.

**Q2 (multi):** A product manager reviews the following function used to classify a lead score:
def classify(score):
    if score >= 80:
        return "hot"
    return "cold"
Which statements correctly describe how this function behaves?
- A. The function needs an explicit else block, otherwise it raises an error when score is below 80.
- B. When score is 80 or higher, the function returns "hot" and the second return line never executes.
- C. Calling classify(50) prints "cold" to the screen, because return also prints the value it sends back.
- D. The missing else block works correctly here, because a return statement ends the function immediately.
- **Answer:** `B, D` — A return statement exits the function immediately, so score >= 80 returns 'hot' without reaching return 'cold', making an explicit else unnecessary.

**Q3 (multi):** A backend engineer refactors five separate blocks of code that each calculate a shipping cost (weight multiplied by rate) into a single function: def shipping_cost(weight, rate): return weight * rate.
Which statements correctly describe the benefit and mechanics of this refactor?
- A. The function can be reused for any weight and rate combination by simply passing different arguments, avoiding duplicated code.
- B. Because weight and rate are function parameters, their values are automatically shared with every other function in the script.
- C. Calling shipping_cost(20, 5) and shipping_cost(8, 12) reuses the same code template with different arguments, producing different results.
- D. The function only works for one specific weight and rate combination, since parameters are fixed once the function is defined.
- **Answer:** `A, C` — Defining shipping_cost(weight, rate) eliminates code duplication and lets callers pass different arguments on each call.

**Q4 (mcq):** A product manager is reviewing the following loop that a teammate wrote to summarize weekly check-in days:
for i in range(1, 8):
    if i == 4:
        continue
    print(i, end=" ")
What gets printed when this code runs?
- A. The loop prints 1 2 3 4 5 6 7, treating continue as if it does nothing at all here.
- B. The loop prints 1 2 3, since it stops running entirely once i reaches the value 4.
- C. The loop prints 1 2 3 5 6 7, skipping only the value 4 while continuing every other pass.
- D. The loop prints 5 6 7 only, as if continue skips every value up to and including 4.
- **Answer:** `C` — continue skips only the iteration where i == 4, so the loop prints 1 2 3 5 6 7.

**Q5 (multi):** A DevOps engineer writes the following function to scan a list of health-check response codes and return the first code that indicates failure, skipping any code equal to 0 (treated as "no data"):
def find_failure(codes):
    for code in codes:
        if code == 0:
            continue
        if code >= 500:
            return code
    return None
Given codes = [0, 200, 0, 503, 404, 500]:
Select all statements that correctly explain what happens when find_failure(codes) runs?
- A. The function returns 503, because that is the first nonzero code encountered that is 500 or greater.
- B. The function returns 500, because it is the last value in the list and the loop finishes before returning.
- C. The continue statement on code == 0 ends the function immediately, so the function returns None for this input.
- D. The return statement ends the function as soon as 503 is found, so 404 and the final 500 are never examined.
- **Answer:** `A, D` — continue skips 0s, 200 < 500, and 503 >= 500 triggers return 503 immediately, so 404 and 500 are never checked.

**Q6 (mcq):** A backend engineer notices that the same block of code that computes an order total is repeated in five different places in a script. A colleague suggests wrapping that block in a function instead.
Which statement best defines what a function is in this context?
- A. A function is a one-time script that runs automatically when the program starts and can never be called again.
- B. A function is a reusable block of code that performs a dedicated task and runs whenever it is called.
- C. A function is a variable that stores a single value which never changes once it is created.
- D. A function is a shortcut for writing loops so that break and continue are no longer needed.
- **Answer:** `B` — A function is a reusable block of code that performs a dedicated task whenever called.

**Q7 (mcq):** A DevOps engineer needs to log every deployment event to a file named deploy_log.txt without erasing the events already recorded from earlier deployments.
Which file mode should the engineer use when opening the file?
- A. Open the file in append mode ('a'), so new log lines are added after the existing content.
- B. Open the file in write mode ('w'), so the file is refreshed with only the latest log line.
- C. Open the file in read mode ('r'), so the new deployment event can be written directly.
- D. Open the file in append mode ('a'), but only after deleting the file so it starts out empty.
- **Answer:** `A` — Opening a file in append mode ('a') preserves existing contents and writes new log lines at the end.

**Q8 (mcq):** A data analyst defines a function def convert_currency(amount, rate): and later calls it in the script using convert_currency(500, 82).
Which statement correctly identifies the parameters and the arguments here?
- A. `amount` and `rate` are parameters; `500` and `82` are the arguments passed when the function is called.
- B. `500` and `82` are parameters; `amount` and `rate` are the arguments passed when the function is called.
- C. `amount` and `rate` are both arguments, and `500` and `82` are both return values.
- D. `convert_currency` itself is the only parameter; `amount` and `rate` are the arguments.
- **Answer:** `A` — amount and rate in the definition are parameters, while 500 and 82 passed at the call site are arguments.

**Q9 (mcq):** A senior data analyst runs the following code:
def show_total(a, b):
    print(a + b)
result = show_total(10, 15)
print(result)
What does the final print(result) line output?
- A. 25, because the function returns the sum of a and b to the caller.
- B. 10 15, because both parameters get printed separately by the function.
- C. An error, because a function without a return statement cannot be assigned to a variable.
- D. None, because the function only prints the sum and never returns a value.
- **Answer:** `D` — show_total prints 25 but has no return statement, so it implicitly returns None.

**Q10 (mcq):** A senior data analyst runs the following code and then immediately opens report.txt in a text editor, without running any further code:
file = open("report.txt", "w")
file.write("Quarterly summary")
What will the analyst most likely observe in the text editor?
- A. The file will contain "Quarterly summary" exactly as written, since write() commits changes instantly.
- B. Python will raise an error, because a file cannot be written to without first being read.
- C. The file may appear empty, because changes are not made permanent until the file is closed.
- D. The file will contain "Quarterly summary" written twice, since write() always duplicates its input.
- **Answer:** `C` — File writes are buffered and may not flush to disk until the file is closed (or flushed), so the file can appear empty.

### Python Functions and File Handling - Subjective (`subjective`)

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


## Diary #6 (Part 1) — Academic Session 6 - What is Data Science? Structured Data and Descriptive Statistics (`2026-09-12`)

### What is Data Science? Structured Data and Descriptive Statistics - Objective (`objective`)

**Q1 (mcq):** A product manager has clearly defined the business question to answer and has already gathered attendance and study-hour records for a batch of students. Several of the gathered records have missing values and incorrect data types.
Which pipeline step should the team perform next?
- A. Find patterns and insights hiding in the already-cleaned data.
- B. Fix the missing values and incorrect data types in the data.
- C. Make final decisions or predictions based on the data.
- D. Analyze the data by creating visualizations of it.
- **Answer:** `B` — After defining the question and gathering raw data with missing values and wrong types, the next step is data cleaning.

**Q2 (multi):** A senior data analyst is compiling examples of how large technology companies convert data into business value.
Which of these are genuine real-world data science applications?
- A. A retailer sets prices to maximize short-term revenue only, ignoring customer experience entirely.
- B. An online retailer uses purchase history, with consent, to recommend bread when a shopper adds milk to their cart.
- C. A logistics company uses data science only to design employee uniforms and office furniture.
- D. A bank analyzes transaction data patterns to identify vulnerabilities and detect fraud.
- **Answer:** `B, D` — Market-basket recommendations (with consent) and bank fraud detection are genuine data science applications.

**Q3 (mcq):** A senior data analyst is documenting a cricket match and records that a specific player scored 45 runs in that single match.
Which term best describes this observation?
- A. A data point — a single reported observation about something.
- B. Data — the general raw information collected about something.
- C. Structured data — data organized into fixed rows and columns.
- D. A descriptive statistic — one number that summarizes many values.
- **Answer:** `A` — A single recorded observation (45 runs by one player in one match) is a data point.

**Q4 (multi):** A product manager is onboarding a new analyst and reviews definitions of common statistical and analytical terms with them.
Which statements about these terms are correct?
- A. Mode is defined as the most frequently occurring value in a dataset overall.
- B. Standard deviation and variance both measure how spread out data values are.
- C. Probability is simply another name for the field of data science, with no real distinction.
- D. Data visualization shows data in a simplified visual format to reveal patterns.
- **Answer:** `A, B, D` — Mode is the most frequent value, variance/standard deviation measure spread, and data visualization reveals patterns visually.

**Q5 (mcq):** A backend engineer runs the following code:
import numpy as np
c = np.array([5, 15, 25, 55])
np.mean(c)
np.median(c)
What values do np.mean(c) and np.median(c) return?
- A. Mean = 20.0, Median = 25.0
- B. Mean = 25.0, Median = 25.0
- C. Mean = 100.0, Median = 20.0
- D. Mean = 25.0, Median = 20.0
- **Answer:** `D` — Mean is (5+15+25+55)/4 = 25.0, and median is the average of the two middle values (15+25)/2 = 20.0.

**Q6 (mcq):** A data analyst intern writes code to compute the average of a list of marks and names the running-total accumulator variable sum. A teammate reviews the code and flags it as a concern.
Which explanation correctly identifies the concern?
- A. Assigning to `sum` overwrites Python's built-in `sum()` function in that scope.
- B. Using `sum` as a variable name is illegal syntax, so the code will not run at all.
- C. `sum` is a reserved Python keyword, like `for` or `if`, so it cannot be reused as a name.
- D. Naming the accumulator `sum` instead of `sm` changes the numeric result produced.
- **Answer:** `A` — Using sum as a variable name shadows Python's built-in sum() function in that scope.

**Q7 (multi):** A senior data analyst collects attendance percentage, weekly study hours, and exam marks for four students:
Student	Attendance %	Study hours	Marks
W	60	2	55
X	75	3	68
Y	85	4	79
Z	95	5	91
The team wants to use this attendance and study-hour data to predict whether each student will pass or fail.
Which statements about this data are correct?
- A. Attendance and marks are positively correlated: as attendance rises across these four students, marks rise too.
- B. Study hours and marks are negatively correlated here: as study hours increase, marks decrease instead.
- C. Predicting pass or fail from this data is a binary classification problem, since exactly two outcomes are possible.
- D. Because the pattern is visible in the raw numbers, the pipeline's data cleaning step can be skipped for this dataset.
- **Answer:** `A, C` — Attendance and marks rise together (positive correlation), and predicting pass/fail is a binary classification problem.

**Q8 (multi):** A senior data analyst reviews the quarterly performance bonus points awarded to five employees on a team: 20, 25, 22, 18, and 15. A sixth employee then receives an exceptional one-time bonus of 500 points as part of a special retention award, making the new set of values 20, 25, 22, 18, 15, and 500.
Which statements about this data are correct?
- A. This demonstrates that the median is highly sensitive to outliers, more so than the mean.
- B. Before the bonus was added, the mean and the median were both exactly 20.
- C. After the outlier of 500 is added, the mean rises to 100, while the median moves only slightly, to 21.
- D. Because the median barely changed, it is the more reliable measure of the typical value here.
- **Answer:** `B, C, D` — Initially mean = median = 20; adding 500 raises the mean to 100 while median shifts slightly to 21, showing median's robustness to outliers.

**Q9 (mcq):** A senior data analyst records the number of support tickets closed by five agents in a single day: 12, 18, 22, 9, and 14.
What are the mean and median of this dataset?
- A. Mean = 14, Median = 15
- B. Mean = 75, Median = 14
- C. Mean = 15, Median = 14
- D. Mean = 15, Median = 18
- **Answer:** `C` — Sorted values are 9, 12, 14, 18, 22; the mean is 75/5 = 15 and the middle value (median) is 14.

**Q10 (mcq):** A product manager is auditing every file format the company stores about its customers: PDF invoices, product photos taken for the catalog, customer support emails, and Excel spreadsheets of purchase transactions.
Three of these four formats lack a fixed row-and-column layout. Which one has that layout, making it structured data?
- A. PDF invoices — free-form text with no fixed row-and-column layout.
- B. Excel spreadsheets of transactions — organized into fixed rows and columns.
- C. Product photos — image files with no row-and-column structure at all.
- D. Customer support emails — free-form text with no predefined structure.
- **Answer:** `B` — Excel spreadsheets organize records in fixed rows and columns (structured data), unlike PDFs, photos, or free-form emails.

### What is Data Science? Structured Data and Descriptive Statistics - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function that uses NumPy to compute the mean and median of a list of numbers and flags a likely outlier.

You are a senior data analyst at an HR analytics firm. Your team reviews reported salaries and wants a quick check for outliers before trusting the average. A large gap between the mean and the median usually signals an outlier, since the mean is far more sensitive to extreme values than the median.

2. Approach:

Convert the input list of numbers into a NumPy array using np.array().

Use np.mean() and np.median() to compute the mean and the median of the array.

Compute the absolute difference between the mean and the median.

If that difference is greater than 20% of the mean, treat the dataset as likely containing an outlier.

Return a dictionary with the mean, the median, and a boolean flag likely_outlier.

Print the returned dictionary for the sample input below.

3. Expected Output:

Sample input:

salaries = [42000, 45000, 41000, 47000, 39000, 250000]

Expected output for that input:

{'mean': 77333.33, 'median': 43500.0, 'likely_outlier': True}

4. Starter Code:

import numpy as np

SAMPLE_SALARIES = [42000, 45000, 41000, 47000, 39000, 250000]

def check_outlier(numbers):
    arr = np.array(numbers)
    mean_val = np.mean(arr)
    median_val = np.median(arr)
    # TODO: compute the absolute difference between mean_val and median_val,
    # compare it to 20% of mean_val, and build the result dictionary described
    # in the Approach above.
    pass

if __name__ == "__main__":
    print(check_outlier(SAMPLE_SALARIES))

Bonus (Optional):

Extend check_outlier to also return the flagged outlier's value (the maximum value in the array) as "outlier_value", but only when likely_outlier is True.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #7 (Part 1) — Academic Session 7 - Probability Basics for Data Science (`2026-09-13`)

### Probability Basics for Data Science - Objective (`objective`)

**Q1 (mcq):** A data engineer is testing a small helper function on a fresh list of outcomes before reusing it on production data:
outcomes = [10, 20, 30, 40, 50]
favorable = [20, 40]
def probability(outcomes, favorable):
    F = len(favorable)
    N = len(outcomes)
    return F / N
print(probability(outcomes, favorable))
What does this code print?
- A. 2.0
- B. 0.2
- C. 2.5
- D. 0.4
- **Answer:** `D` — len(favorable) is 2 and len(outcomes) is 5, so 2 / 5 returns 0.4.

### Probability Basics for Data Science - Subjective (`subjective`)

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


## Diary #8 (Part 1) — Academic Session 8 - Introduction to NumPy - Arrays and Operations (`2026-09-19`)

### Introduction to NumPy - Arrays and Operations - Objective (`objective`)

**Q1 (mcq):** A machine learning engineer needs to create a placeholder feature array with 4 rows and 2 columns, filled entirely with ones, before real data is loaded.
Which function call should the engineer use?
- A. `np.ones(4, 2)` — passes the dimensions as two separate arguments instead of a tuple.
- B. `np.zeros((4, 2))` — creates a 4x2 array of zeros instead of ones.
- C. `np.ones((4, 2))` — passes the shape as a single tuple with 4 rows and 2 columns.
- D. `np.ones([4, 2], fill=1)` — uses a keyword argument that `np.ones()` does not accept.
- **Answer:** `C` — np.ones((4, 2)) passes the shape as a tuple (4 rows, 2 columns) to create an array filled with ones.

**Q2 (multi):** A business intelligence analyst builds a 2D NumPy array from quarterly regional sales figures (rows = regions, columns = quarters):
sales_data = [
    [45, 60, 55],
    [72, 68, 90],
    [30, 25, 40]
]
sales_arr = np.array(sales_data)
Which statements correctly describe this array and its indexing?
- A. `sales_arr[1]` returns the entire second row, `[72, 68, 90]`, since index 1 selects the second inner list.
- B. `sales_arr[2][0]` returns `40`, the first value found in the third row of the sales matrix, at column index 0.
- C. `sales_arr[0][1]` returns `45`, found by selecting row index 0 and then column index 1 within that row.
- D. `type(sales_arr)` confirms a 2D NumPy array, built using the same `np.array()` syntax as a 1D list.
- **Answer:** `A, D` — sales_arr[1] selects the second row [72, 68, 90] and type(sales_arr) confirms an ndarray; sales_arr[2][0] is 30 and sales_arr[0][1] is 60.

**Q3 (mcq):** A product manager needs an array of order-processing checkpoint days, starting at day 3 and stepping every 3 days, generated with a single NumPy call:
np.arange(3, 15, 3)
What does this call produce?
- A. `[3, 6, 9, 12, 15]` — includes 15 because it is reachable by the step size from the start value.
- B. `[3, 6, 9, 12, 15, 18]` — continues one step past 15 to stay symmetric with the range.
- C. `[0, 3, 6, 9, 12]` — starts counting from 0 instead of the given start value of 3.
- D. `[3, 6, 9, 12]` — stops before reaching 15, since the stop value is always excluded.
- **Answer:** `D` — np.arange(3, 15, 3) excludes the stop value 15, producing [3, 6, 9, 12].

**Q4 (multi):** A data engineer needs to generate two report sequences and must pick the right NumPy function for each task.
Which of the following statements about np.arange() and np.linspace() are correct?
- A. `np.arange()` always includes the stop value in its output, the same way `np.linspace()` does.
- B. `np.linspace(0, 20, 5)` produces `[0, 5, 10, 15, 20]`, five equally spaced values including both endpoints.
- C. The third argument of `np.linspace()` specifies a step size, exactly like `np.arange()`'s third argument.
- D. `np.arange(1, 10, 2)` produces `[1, 3, 5, 7, 9]`, stopping before the given stop value is reached.
- **Answer:** `B, D` — np.linspace(0, 20, 5) produces 5 evenly spaced points including endpoints [0, 5, 10, 15, 20], and np.arange(1, 10, 2) excludes 10 to give [1, 3, 5, 7, 9].

**Q5 (mcq):** A college administrator adjusts exam marks in two steps and wants to know which array holds which values afterward:
npm = np.array([55, 68, 72, 40, 90])
a = npm + 8
npm += 12
print(a)
print(npm)
What does this code print?
- A. `a = [63 76 80 48 98]`, `npm = [67 80 84 52 102]` — `a` keeps its own values, unaffected by the later change to `npm`.
- B. `a = [67 80 84 52 102]`, `npm = [67 80 84 52 102]` — treats `a` as if it always mirrors `npm`'s current values.
- C. `a = [75 88 92 60 110]`, `npm = [75 88 92 60 110]` — assumes both steps add cumulatively to the same array.
- D. `a = [55 68 72 40 90]`, `npm = [67 80 84 52 102]` — assumes `a` stores the unmodified original values, before either step ran.
- **Answer:** `A` — a = npm + 8 creates a separate array [63, 76, 80, 48, 98], and npm += 12 updates npm in-place to [67, 80, 84, 52, 102].

**Q6 (mcq):** A senior data analyst runs the following code while exploring how NumPy handles mixed data:
arr = np.array([3, 5, 'A'])
print(arr)
What does this code print?
- A. `[3 5 'A']` — every element keeps its own original data type, with no conversion applied to any of the values.
- B. A `TypeError` is raised because `np.array()` cannot combine numbers and strings in one array.
- C. `['3' '5' 'A']` — every element becomes a string, the one type that can represent all three values.
- D. `[3.0 5.0 nan]` — the numbers are converted to floats and the string becomes `NaN`.
- **Answer:** `C` — NumPy arrays are homogeneous, so mixing ints and a string upcasts all elements to strings: ['3' '5' 'A'].

**Q7 (mcq):** A DevOps engineer tracks weekly deployment counts: deployments = [12, 19, 7, 25, 14, 30, 9] (7 values, one per day). The engineer wants the last value, 9, without first counting how many elements the list holds.
Which expression correctly retrieves the last value using negative indexing?
- A. `deployments[len(deployments)]` — uses the list length directly as the index, one step past the end.
- B. `deployments[-1]` — counts one position from the right end of the list, without needing its length.
- C. `deployments[7]` — uses the total number of elements as a positive index into the list.
- D. `deployments[-0]` — uses negative zero as the index, which Python treats as equal to positive zero.
- **Answer:** `B` — Negative index -1 accesses the last element of a Python list directly.

**Q8 (mcq):** A backend engineer is starting a new numeric-computation module and wants to follow the standard convention so any teammate reading the code immediately recognizes the library being used.
Which import statement should the engineer write?
- A. `import numpy as np`
- B. `import numpy as npy`
- C. `from numpy import *`
- D. `import Numpy as NP`
- **Answer:** `A` — import numpy as np is the standard community alias convention for NumPy.

**Q9 (multi):** An inventory analyst tracks two products' weekly stock counts as NumPy arrays: p = np.array([10, 20, 30]) for product P and q = np.array([2, 4, 5]) for product Q.
Which statements about these operations are correct?
- A. `p + q` returns `[12, 24, 35]`, adding each pair of elements position by position.
- B. `p - q` returns `[12, 16, 25]`, subtracting each pair of elements position by position.
- C. `p * q` returns `[20, 80, 150]`, multiplying each pair of elements position by position.
- D. `p + q` concatenates the arrays into `[10, 20, 30, 2, 4, 5]`, the same way `+` joins two Python lists.
- **Answer:** `A, C` — NumPy arithmetic is element-wise: p + q = [12, 24, 35] and p * q = [20, 80, 150]; p - q is [8, 16, 25], not [12, 16, 25].

**Q10 (multi):** A quality assurance analyst cleans a small transaction dataset and separately recomputes prices after a bulk discount:
transaction_data = [101, 102.5, 'invalid']
tx_arr = np.array(transaction_data)
prices = np.array([200, 350, 500])
updated_prices = prices / 10
Which of these statements are correct?
- A. `type(tx_arr)` is `list`, since `np.array()` only changes how elements print, not the container type.
- B. `tx_arr` converts every element to a string, since numbers can always become strings but `'invalid'` cannot become a number.
- C. `updated_prices` returns `[20.0, 35.0, 50.0]`, since NumPy division always returns floats, even for evenly divisible values.
- D. Because every value divides evenly, NumPy returns integers `[20, 35, 50]` instead of floats for `updated_prices`.
- **Answer:** `B, C` — tx_arr upcasts all elements to strings due to 'invalid', and division prices / 10 produces floats [20.0, 35.0, 50.0].

### Introduction to NumPy - Arrays and Operations - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a NumPy program that adds 18% GST to every price in a product price list.

You are a backend engineer building a billing feature for an online store. Prices are currently stored as a plain Python list. The finance team wants a fast way to compute GST-inclusive prices for every product at once, without writing a loop.

2. Approach:

Convert the given Python list of prices into a NumPy array.

Compute each GST-inclusive price in a single element-wise expression that adds 18% of each price to itself.

Store the result in a new array so the original price list stays unchanged.

Print the resulting array of GST-inclusive prices.

3. Expected Output:

Sample input:

prices = [200, 450, 1000, 75, 320]

Expected output for that input:

[236.  531. 1180.   88.5 377.6]

4. Starter Code:

import numpy as np

prices = [200, 450, 1000, 75, 320]

# TODO: convert prices into a NumPy array
price_arr = ...

# TODO: compute GST-inclusive prices in a single element-wise expression (18% GST)
gst_prices = ...

print(gst_prices)

Bonus (Optional):

Also compute and print, as a separate array, just the GST amount added to each price (18% of each price, without adding it back to the original). Not graded.

Submission Format:

Paste your complete answer (including code) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #9 (Part 1) — Masterclass 1 : Introduction to Autonomous Vehicles (`2026-09-20`)

### Masterclass 1 : Introduction to Autonomous Vehicles (`objective`)

**Q1 (mcq):** A sensor-integration trainee needs to pick the sensor responsible for traffic sign recognition, lane departure warnings, and giving the vehicle a surround view. It is usually mounted at the front, back, left, and right of the car.
Which sensor is being described?
- A. Camera — detects traffic signs, lane departure, park assistance, and surround views
- B. Radar — identifies the velocity, distance, and height of objects
- C. LiDAR — provides 360-degree coverage and is usually mounted on the roof
- D. Ultrasonic sensor — detects very short-range obstacle distance
- **Answer:** `A` — Cameras mounted around the vehicle handle visual recognition tasks like traffic sign reading, lane departure warnings, and surround views.

**Q2 (multi):** Which of the following statements about computer vision tasks are correct?
- A. Object detection identifies what is in an image and where it is, by drawing a bounding box around it
- B. Semantic segmentation classifies every pixel by class, masking two touching objects of the same class with one shared color
- C. Instance segmentation always merges two objects of the same class into a single shared mask, even if they are two separate cars
- D. Classification assigns a single label describing the overall content of an image, without locating any object in it
- **Answer:** `A, B, D` — Object detection uses bounding boxes, semantic segmentation gives one shared mask per class, and classification assigns one whole-image label; instance segmentation separates individual objects rather than merging them.

**Q3 (mcq):** A car can steer and control its speed by itself on the highway, but the driver must keep watching the road and stay ready to take back control at any moment.
Which SAE automation level does this describe?
- A. L0 — No automation, the driver does everything and monitors the vehicle at all times
- B. L2 — Partial automation, the system controls steering and speed while the driver still monitors the vehicle
- C. L4 — High automation, the system handles driving with little to no human involvement
- D. L5 — Full automation, the vehicle drives itself everywhere, in all conditions
- **Answer:** `B` — SAE Level 2 (Partial Automation) controls both steering and speed while requiring the human driver to continuously monitor the road and stay ready to take over.

**Q4 (multi):** Which of the following statements about how autonomous vehicles sense and understand their surroundings are correct?
- A. The complete autonomous driving stack has four stages: perception, sensor fusion, decision, and action
- B. Sensor fusion combines the outputs of different sensors, like camera and radar, into one time-aligned picture of the surroundings
- C. Once sensors are combined through sensor fusion, no further calibration or synchronization between them is needed
- D. Camera images need lens-distortion correction before being used for tasks like lane detection or sign recognition
- **Answer:** `A, B, D` — The AV stack comprises perception, sensor fusion, decision, and action, combining time-aligned sensor outputs and correcting camera lens distortion; ongoing calibration and synchronization remain necessary.

**Q5 (multi):** Which of the following statements about ADAS features are correct?
- A. Adaptive Cruise Control (ACC) automatically adjusts the vehicle's speed to keep a safe distance from the vehicle ahead
- B. Blind Spot Detection (BSD) warns the driver when something enters a zone around the vehicle that is hard to see directly
- C. Automatic Emergency Braking (AEB) only works above highway speeds and cannot help in city traffic
- D. A Driver Monitoring System can detect driver drowsiness and, especially in trucks, help bring the vehicle to a safe stop
- **Answer:** `A, B, D` — ACC maintains following distance, BSD monitors blind spots, and DMS detects drowsiness; AEB also functions at low city speeds rather than only on highways.

**Q6 (mcq):** A car is approaching the vehicle ahead too quickly. Even before the driver reacts, the car automatically applies the brakes to avoid or reduce the impact of a collision.
Which ADAS feature is being described?
- A. Automatic Emergency Braking (AEB) — automatically brakes the vehicle to avoid or reduce a collision
- B. Adaptive Cruise Control (ACC) — maintains a set speed while automatically keeping a safe following distance
- C. Blind Spot Detection (BSD) — alerts the driver when something enters a zone around the vehicle they can't easily see
- D. Lane Keep Assist — helps keep the vehicle positioned within its lane
- **Answer:** `A` — Automatic Emergency Braking (AEB) detects imminent forward collisions and automatically applies the brakes to avoid or reduce impact.

**Q7 (mcq):** A model looks at a photo and outputs a single label describing the whole image: "the image contains a car." It does not say where in the image the car is.
Which computer vision task is this?
- A. Classification — assigns a single label to the whole image
- B. Object detection — identifies what is in the image and where it is, drawing a bounding box around it
- C. Semantic segmentation — classifies every pixel in the image by class
- D. Instance segmentation — separates each individual object with its own distinct mask
- **Answer:** `A` — Image classification predicts a single label describing the overall image without locating where any object appears.

**Q8 (mcq):** A robotics trainee is studying how a self-driving car processes information. The car's roof-mounted sensor detects an object ahead. Before the car can decide whether to brake or continue, another step has to figure out that the detected object is specifically a pedestrian, not a traffic sign or another vehicle.
Which stage of the autonomous vehicle pipeline does this describe?
- A. Understand — AI and machine learning techniques interpret the sensor's data to identify what the object actually is
- B. Perceive — a sensor sends signals around the vehicle and captures any objects or signs in range
- C. Decide — based on traffic rules and lane position, the system decides what action to take
- D. Act — the decided action, such as braking, is carried out
- **Answer:** `A` — The Understand stage applies AI/ML techniques to interpret raw perceived sensor data and identify what the detected object actually is.

**Q9 (multi):** Which of the following statements about autonomous vehicle sensors are correct?
- A. LiDAR provides 360-degree coverage around the vehicle and is usually mounted on the roof
- B. Radar can identify the velocity, distance, and height of objects
- C. Ultrasonic sensors are typically used for very long-range detection, such as spotting a vehicle several hundred meters away
- D. GNSS combined with an IMU supplies motion information about the vehicle
- **Answer:** `A, B, D` — Roof-mounted LiDAR gives 360-degree coverage, radar measures velocity, distance, and height, and GNSS with IMU supplies motion data; ultrasonic sensors are strictly short-range.

**Q10 (mcq):** On a day with heavy rain and poor visibility, even a human driver finds it harder to drive safely.
Why is this specifically difficult for a self-driving car's perception system?
- A. Changing weather and illumination reduce how clearly the sensors and cameras can perceive the road
- B. Imperfect road markings and maps make lane detection unreliable
- C. Construction and manual traffic control require interpreting a human directing traffic instead of signals
- D. Rare events are poorly represented in training data, so the model has not learned them
- **Answer:** `A` — Heavy rain and poor visibility directly reduce how clearly cameras and sensors can perceive the road environment.

### Masterclass 1 : Introduction to Autonomous Vehicles - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a short, plain-language explanation (no code) of how a self-driving car reacts when a pedestrian suddenly steps onto the road.

You are a content writer preparing a simple explainer for new drivers about self-driving technology. Use the four-stage pipeline covered in this session — Perceive, Understand, Decide, Act — to explain what the car does when a pedestrian suddenly steps onto the road ahead of it.

2. Approach:

Briefly set up the scenario in one sentence (a pedestrian steps onto the road as the car approaches).

For each of the four pipeline stages — Perceive, Understand, Decide, Act — write one to two plain-language sentences describing what the car is doing at that stage, specific to this scenario.

Name one ADAS feature that would most directly help stop the car safely in this situation, and explain in one sentence why it applies here.

Write for a reader with no technical background — avoid jargon, and do not include any code.

3. Expected Output:

A short written explanation (roughly 120-180 words) covering all four pipeline stages in order, plus one correctly-identified and justified ADAS feature.

4. Starter Code:

Use this structure for your answer (no code required, only text):

Scenario: ...

Perceive: ...
Understand: ...
Decide: ...
Act: ...

ADAS feature involved: ...
Why it applies here: ...

Submission Format:

Paste your complete written answer into the text box on the platform, following the structure shown above.


## Diary #10 (Part 1) — Academic Session 9 - NumPy for Data Manipulation (`2026-09-26`)

### NumPy for Data Manipulation - Objective (`objective`)

**Q1 (mcq):** A retail analyst is manipulating a sales array of shape (6, 3). Each row is a month and the columns are Product A, Product B and Product C, in that order. The analyst wants Product C sales for every month and writes sales[2], but gets March's figures for all three products instead.
Which expression fixes the bug?
- A. `sales[2, :]`
- B. `sales[:, 2]`
- C. `sales[2][:]`
- D. `sales[:2, 2]`
- **Answer:** `B` — sales[:, 2] selects all rows (every month) from column index 2 (Product C), whereas sales[2] selects row index 2 (March).

**Q2 (mcq):** An operations analyst manipulates weekly scores for three teams stored in a 2D NumPy array. Each row is a team and each column is a week.
m = np.array([
    [54, 67, 71],
    [49, 83, 58],
    [62, 77, 45],
])
Which expression returns the value 83?
- A. `m[1, 1]`
- B. `m[2, 2]`
- C. `m[1, 2]`
- D. `m[-1, 1]`
- **Answer:** `A` — Using 0-based indexing, 83 lies in the second row (index 1) and second column (index 1), accessed via m[1, 1].

**Q3 (mcq):** A QA engineer records readings from 6 machines over 4 days. Each machine's readings form one inner list, so the Python list of lists has 6 inner lists of 4 values each. The engineer passes this list of lists to np.array and prints the result's shape.
Which shape tuple is printed?
- A. `(4, 6)`
- B. `(24,)`
- C. `(6, 4)`
- D. `(1, 24)`
- **Answer:** `C` — Passing 6 inner lists of 4 values each to np.array creates a 2D array with 6 rows and 4 columns, giving shape (6, 4).

**Q4 (multi):** A backend engineer holds five exam marks in a 1D array and stores its length in n.
marks = np.array([67, 74, 91, 58, 88])
n = len(marks)   # 5
The engineer needs the last element, 88.
Which two expressions return 88?
- A. `marks[-1]`
- B. `marks[n]`
- C. `marks[4]`
- D. `marks[-n]`
- **Answer:** `A, C` — In a 5-element 1D array, the last element (88) is accessed with index 4 or -1; marks[n] is out of bounds and marks[-n] returns the first element.

**Q5 (mcq):** A facilities engineer logs six daily temperature readings and prints a slice of them.
temps = np.array([21, 24, 19, 30, 27, 25])
print(temps[1:4])
What does the print statement output?
- A. `[21 24 19]`
- B. `[24 19 30 27]`
- C. `[19 30 27]`
- D. `[24 19 30]`
- **Answer:** `D` — Slicing temps[1:4] returns elements at indices 1, 2, and 3 (end-exclusive), outputting [24 19 30].

**Q6 (multi):** A learning-platform data scientist manipulates results for six students. The columns are student ID, Maths, Python and SQL, in that order.
marks = np.array([
    [101, 78, 84, 66],
    [102, 91, 70, 88],
    [103, 64, 95, 72],
    [104, 85, 77, 90],
    [105, 70, 88, 81],
    [106, 82, 78, 69],
])
Which two statements hold for this array?
- A. `np.mean(marks[:, 2])` gives 82.0, the average Python mark.
- B. `marks[:, [1, 3]]` gives the Maths and Python marks of every student.
- C. `np.min(marks[:, 1])` gives 64, the lowest Maths mark of the six students.
- D. `marks[-1, -1]` gives 106, the ID of the last student in the array.
- **Answer:** `A, C` — The mean of column 2 (Python) is 492/6 = 82.0 and the minimum of column 1 (Maths) is 64; [1, 3] selects Maths and SQL, and marks[-1, -1] is 69.

**Q7 (multi):** A supply-chain analyst manipulates five months of sales stored in a NumPy array. Each row is a month (January to May) and the columns are Product A, Product B and Product C.
sales = np.array([
    [120, 340, 210],   # Jan
    [150, 310, 260],   # Feb
    [135, 355, 240],   # Mar
    [160, 330, 275],   # Apr
    [145, 360, 290],   # May
])
Which statements about this array are correct?
- A. `sales[:, 0]` gives `[120 150 135 160 145]`, Product A for every month.
- B. `sales[-2:, -2:]` gives Products B and C for April and May only.
- C. `sales[:3]` gives the first three products' figures for all five months.
- D. `np.median(sales[:, 2])` gives 260, the middle Product C figure.
- **Answer:** `A, B, D` — sales[:, 0] extracts Product A across all months, sales[-2:, -2:] selects Products B and C for Apr-May, and the median of Product C [210, 240, 260, 275, 290] is 260.

**Q8 (mcq):** A junior data analyst starts a report on four exam scores and runs this code:
import numpy as np
scores = np.array([70, 85, 91, 66])
print(type(scores))
print(scores.ndim)
print(scores.shape)
Which set of three printed results will the analyst see, in order?
- A. `<class 'list'>`, then `1`, then `(4,)`
- B. `<class 'numpy.ndarray'>`, then `1`, then `(4,)`
- C. `<class 'numpy.ndarray'>`, then `4`, then `(1, 4)`
- D. `<class 'numpy.ndarray'>`, then `2`, then `(1, 4)`
- **Answer:** `B` — A 1D NumPy array of 4 values has type <class 'numpy.ndarray'>, ndim equal to 1, and shape (4,).

**Q9 (mcq):** A data engineer keeps a 1D array named daily that holds 5 order counts today. A new value is appended every day, so the array keeps growing. A dashboard must always show the three most recent values, whatever the array's length.
Which expression should the engineer use?
- A. `daily[2:]`
- B. `daily[-3]`
- C. `daily[-3:]`
- D. `daily[:3]`
- **Answer:** `C` — Negative slicing daily[-3:] always returns the last three elements regardless of how long the 1D array grows.

**Q10 (multi):** An HR analytics engineer is manipulating a students array with 5 rows, one per student, where the first student is at index 0. The columns are student ID, Python mark and SQL mark. The engineer needs the full rows of the second and fourth students only.
Which expressions return exactly those two rows?
- A. `students[1:4]`
- B. `students[1:4:2]`
- C. `students[2:5:2]`
- D. `students[[1, 3]]`
- **Answer:** `B, D` — The second and fourth students sit at 0-based indices 1 and 3, returned by both slice students[1:4:2] and integer-list indexing students[[1, 3]].

### NumPy for Data Manipulation - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function using NumPy that prints a sales summary for one product column of a monthly sales array.

You are a data analyst at a retail chain doing daily data manipulation on sales figures. Each row of the array is a month and each column is a product. The report must keep working as new months are added, so it cannot depend on the array's current length.

2. Approach:

Extract the chosen product's column for all months in one step, with no loop.

Take the three most recent months from that column so the code works for any number of months.

Compute the total, average, lowest and highest value of the column with NumPy aggregation functions.

Print the five lines exactly as shown in the Expected Output.

Use NumPy only. Do not use loops.

3. Expected Output:

Sample input (6 months, columns are Product A, Product B, Product C):

sales = np.array([
    [210, 150, 320],
    [190, 165, 300],
    [230, 170, 310],
    [205, 180, 335],
    [240, 175, 345],
    [220, 180, 330],
])
product_summary(sales, 1)

Expected output for that input:

Product B last 3 months: [180 175 180]
Total: 1020
Average: 170.0
Lowest: 150
Highest: 180

4. Starter Code:

import numpy as np

# Sample input - already filled in for you.
sales = np.array([
    [210, 150, 320],
    [190, 165, 300],
    [230, 170, 310],
    [205, 180, 335],
    [240, 175, 345],
    [220, 180, 330],
])
PRODUCT_NAMES = ["Product A", "Product B", "Product C"]

def product_summary(sales, col):
    # TODO: extract the column for product `col` (all months)
    # TODO: take the three most recent months from that column
    # TODO: print the five summary lines using NumPy aggregation functions
    pass

if __name__ == "__main__":
    product_summary(sales, 1)

Bonus (Optional):

Extend the function so it also prints Products B and C side by side for the last three months, using one expression that combines negative slicing on rows and columns. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #11 (Part 1) — Academic Session 10 - Introduction to Pandas - Data Frames and Series (`2026-09-27`)

### Introduction to Pandas - Data Frames and Series - Objective (`objective`)

**Q1 (multi):** A training coordinator stores six trainees in a DataFrame named trainees. There are no missing values.
name	age	score	attendance
Trainee A	22	74	91
Trainee B	25	81	85
Trainee C	23	66	78
Trainee D	24	90	95
Trainee E	26	58	70
Trainee F	22	87	88
The coordinator runs trainees.describe().
Which statements about the output are correct?
- A. The count row shows 6 for each of age, score and attendance
- B. The std row shows the gap between each column's min and max
- C. The 50% row shows the average value of each numeric column
- D. The name column is left out, as mean suits only numeric data
- **Answer:** `A, D` — describe() reports count=6 for the three numeric columns and omits the text name column; std is standard deviation (not range) and 50% is the median (not mean).

**Q2 (mcq):** A junior data analyst at an ed-tech company has a table of student records. Each row holds an integer roll number, a text name, a text branch and a decimal attendance figure. The analyst wants one Python structure that keeps every column in its own data type.
Which structure fits this table, and why?
- A. A NumPy array, because it stores rows and columns of mixed types natively
- B. A DataFrame, because a NumPy array forces every element into one data type
- C. A Series, because it holds several columns of different types side by side
- D. A plain Python list of lists, because Pandas tables cannot hold text columns
- **Answer:** `B` — A Pandas DataFrame lets each column retain its own data type (int, str, float), unlike a NumPy array which forces a single shared dtype.

**Q3 (multi):** A customer-success analyst loads a file into a DataFrame named users and runs users.info(). Part of the output reads:
RangeIndex: 12 entries, 0 to 11
Data columns (total 4 columns):
 #   Column    Non-Null Count  Dtype
---  ------    --------------  -----
 0   user_id   12 non-null     int64
 1   email     9 non-null      object
 2   plan      12 non-null     object
 3   spend     12 non-null     float64
Which two statements are correct for this DataFrame?
- A. `users.shape()` called with brackets returns `(12, 4)`
- B. The email column is missing 3 of its 12 values
- C. `users.head()` with no argument shows the first five rows
- D. `users.tail()` with no argument shows the last ten rows
- **Answer:** `B, C` — email has 9 non-null entries out of 12 (missing 3), and head() defaults to 5 rows; shape is an attribute (not callable) and tail() also defaults to 5 rows.

**Q4 (multi):** A data engineer writes a small CSV file from Python and loads it back.
import pandas as pd
data = """order_id,city,amount,is_paid
501,Pune,1200.5,True
502,Delhi,860.0,False
503,Goa,450.25,True
504,Agra,999.0,True
"""
with open("orders.csv", "w") as file:
    file.write(data)
orders = pd.read_csv("orders.csv")
Which statements about this code and the orders DataFrame are true?
- A. `orders.shape` returns `(5, 4)`, since the header line counts as a row
- B. `file.close()` must follow the with block, or the file stays open
- C. `orders.dtypes` lists city as object and is_paid as bool
- D. `orders.columns.tolist()` gives the four column names as a Python list
- **Answer:** `C, D` — orders.dtypes lists city as object and is_paid as bool, and orders.columns.tolist() returns the four column names; shape is (4, 4) and the with block closes the file automatically.

**Q5 (mcq):** A marketing data analyst has a DataFrame named leads with 8 rows and the default row labels 0 to 7. To see the two most recent leads, the analyst writes leads.loc[-2:], just as with NumPy negative indexing.
What outcome should the analyst expect?
- A. The last two rows, because loc accepts negative positions exactly like NumPy
- B. Not the last two rows, because loc reads -2 as a label and no row has it
- C. An error, because loc accepts only single labels and never slices of labels
- D. The last two columns, because a slice inside loc always targets columns
- **Answer:** `B` — loc performs label-based lookup rather than NumPy-style negative positional indexing, so it interprets -2 as a row label that does not exist.

**Q6 (multi):** A senior data analyst at a coaching institute builds a DataFrame named scores with a text column candidate and a numeric column score. The five scores are 61, 72, 80, 93 and 99, with no missing values. The analyst compares single-column aggregations with the output of scores.describe().
Which statements hold for this data?
- A. `scores["score"].mean()` returns 81.0, since 405 / 5 = 81.0
- B. `scores["score"].median()` returns 80.0, matching the 50% row
- C. The 25% row gives the value above which 25% of the scores lie
- D. The count row of `scores.describe()` shows 5 for score
- **Answer:** `A, B, D` — For [61, 72, 80, 93, 99], the mean is 405/5 = 81.0, the median (50%) is 80.0, and count is 5; the 25% percentile is the value at or below which 25% of scores fall.

**Q7 (mcq):** A backend engineer builds a DataFrame from a dictionary to test a report.
import pandas as pd
data = {
    "ticket_id": [1, 2, 3, 4, 5, 6],
    "team": ["Ops", "Dev", "Ops", "QA", "Dev", "QA"],
    "priority": ["High", "Low", "Low", "High", "Low", "High"],
    "hours": [4.5, 2.0, 1.5, 6.0, 3.0, 2.5]
}
tickets = pd.DataFrame(data)
print(tickets.shape)
What does the last line print?
- A. `(4, 6)`
- B. `(7, 4)`
- C. `(6, 5)`
- D. `(6, 4)`
- **Answer:** `D` — The dictionary defines 4 columns each with 6 entries, producing a DataFrame with shape (6, 4).

**Q8 (mcq):** A pricing analyst has a DataFrame named sales with default row labels and the columns product, region, price and units. The analyst wants every row, but only the product and price columns, using label-based selection.
Which expression should the analyst choose?
- A. `sales.loc[["product", "price"]]`
- B. `sales[:, ["product", "price"]]`
- C. `sales.loc[:, ["product", "price"]]`
- D. `sales.loc[1:, ["product", "price"]]`
- **Answer:** `C` — sales.loc[:, ["product", "price"]] uses label-based indexing to select all rows (:) and the two requested columns.

**Q9 (mcq):** A product analyst has a DataFrame named orders with the columns order_id, city and amount. The analyst runs orders["amount"] to look at just the amounts.
What kind of object does this single-column selection return?
- A. A DataFrame with one column, since every selection keeps two dimensions
- B. A NumPy array, since Pandas converts a column into one data type
- C. A Series, the one-dimensional structure that DataFrames are built from
- D. A Python list of the values, like the result of calling tolist() on it
- **Answer:** `C` — Single-column bracket indexing orders["amount"] returns a 1D Pandas Series.

**Q10 (mcq):** An HR data analyst has a DataFrame named students with the columns name, age, marks and attendance. The analyst needs one DataFrame that shows only name and attendance, in that order.
Which expression should the analyst write?
- A. `students[["name", "attendance"]]`
- B. `students["name", "attendance"]`
- C. `students[:, ["name", "attendance"]]`
- D. `students.loc["name", "attendance"]`
- **Answer:** `A` — Passing a list of column names in double brackets, students[["name", "attendance"]], returns a DataFrame with those two columns in that order.

### Introduction to Pandas - Data Frames and Series - Subjective (`subjective`)

1. Problem Statement:

Your task: Write one Python function, build_store_report, that saves store sales text to a CSV file and prints a short exploration report.

You are a retail data analyst. Each month, the regional team sends store figures as comma-separated text. Your manager wants a quick first look at the data before any deeper analysis.

2. Approach:

Write the CSV text to a file named stores.csv, opened in write mode with the with open(...) syntax.

Load stores.csv into a DataFrame with pd.read_csv.

Print the dimensions of the DataFrame, then print its column names as a plain Python list.

Print the mean of the monthly_sales column, then print its median.

Use loc to print the city and monthly_sales columns for the rows labelled 1 and 3.

Use only Pandas and plain Python, and return the DataFrame at the end.

3. Expected Output:

Sample input (CSV text, with columns store_id text, city text, region text, monthly_sales decimal, returns integer):

store_id,city,region,monthly_sales,returns
S1,Pune,West,420.5,12
S2,Delhi,North,610.0,20
S3,Chennai,South,385.0,9
S4,Mumbai,West,712.5,25
S5,Kolkata,East,498.0,14

Expected output for that input:

(5, 5)
['store_id', 'city', 'region', 'monthly_sales', 'returns']
525.2
498.0
     city  monthly_sales
1   Delhi          610.0
3  Mumbai          712.5

4. Starter Code:

import pandas as pd

CSV_TEXT = """store_id,city,region,monthly_sales,returns
S1,Pune,West,420.5,12
S2,Delhi,North,610.0,20
S3,Chennai,South,385.0,9
S4,Mumbai,West,712.5,25
S5,Kolkata,East,498.0,14
"""

def build_store_report(csv_text):
    # TODO: write csv_text to "stores.csv" in write mode
    # TODO: load "stores.csv" into a DataFrame named stores
    # TODO: print the dimensions, then the column names as a list
    # TODO: print the mean, then the median, of monthly_sales
    # TODO: print city and monthly_sales for row labels 1 and 3
    pass

if __name__ == "__main__":
    build_store_report(CSV_TEXT)

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #12 (Part 1) — Masterclass 2: Sensors and Activation (`2026-10-03`)

### Masterclass 2: Sensors and Activation - Objective (`objective`)

**Q1 (mcq):** An autonomous-vehicle engineer is listing the sensors on a test car. Radar sends out radio waves and measures distance and speed, even in rain, fog or at night. The engineer must tag each sensor as active or passive in the design sheet.
Which tag and reason are correct for the radar?
- A. Passive, because it only receives the radio energy that bounces back
- B. Active, because it emits energy and then measures the returning echo
- C. Passive, because it reports distance and speed rather than full images
- D. Active, because it turns the voltage into numbers with an ADC
- **Answer:** `B` — Radar is an active sensor because it emits radio-wave energy and measures the echo reflected back from objects.

**Q2 (mcq):** A facilities data analyst compares a new humidity sensor against a trusted reference over four hours, starting right after power-on.
Hour	Reference value (%)	Sensor reported (%)
0	40.0	40.1
1	40.0	40.3
2	40.0	40.5
3	40.0	40.7
Which sensor data problem does this pattern show?
- A. Noise: small random wiggles around the true value
- B. Outlier: a sudden wrong reading from a loose wire
- C. Drift: a slow shift of the baseline over time
- D. Aliasing: a fast signal showing up as a slow one
- **Answer:** `C` — A steady, gradual shift away from the constant 40.0% reference over time (40.1 to 40.7) is sensor drift.

**Q3 (mcq):** A biomedical engineer is testing an ECG (electrocardiogram) wearable. On the trace, the distance between two tall R peaks, the R-R interval, is 0.6 seconds.
What heart rate should the engineer report?
- A. 100 beats per minute
- B. 60 beats per minute
- C. 36 beats per minute
- D. 167 beats per minute
- **Answer:** `A` — Heart rate in beats per minute equals 60 divided by the R-R interval in seconds: 60 / 0.6 = 100 bpm.

**Q4 (mcq):** An ML engineer traces one hidden neuron of a machine-health model. Its inputs are temperature x1 = 2, humidity x2 = 1 and vibration x3 = 4. The weights are w1 = 0.5, w2 = −3 and w3 = 0.25, and the bias is b = −1. The neuron computes z = w1·x1 + w2·x2 + w3·x3 + b and then applies ReLU, one of the most common activation functions.
Which line gives the correct z and neuron output?
- A. z = −2, so the output is −2
- B. z = 4, so the output is 4
- C. z = −1, so the output is 0
- D. z = −2, so the output is 0
- **Answer:** `D` — z = 0.5(2) + (-3)(1) + 0.25(4) - 1 = 1 - 3 + 1 - 1 = -2, and applying ReLU gives max(0, -2) = 0.

**Q5 (mcq):** A predictive-maintenance engineer is cleaning a motor temperature stream. The signal has gentle noise plus a few big spikes caused by a loose wire. The engineer wants a smoothing filter that is not pulled up by the spikes and keeps sharp edges in the real signal.
Which filter should the engineer choose?
- A. A moving average over 15 samples, since it averages out every spike evenly
- B. An exponential moving average, since recent samples count more than old ones
- C. A rolling median filter, since it ignores spikes and keeps the sharp edges
- D. Forward fill, since it repeats the last good value whenever a spike appears
- **Answer:** `C` — A rolling median filter ignores isolated outlier spikes without being pulled upward and preserves sharp edges in the underlying signal.

**Q6 (mcq):** A junior data scientist reports excellent test accuracy on a sensor fault model. A reviewing ML lead finds this scaling code:
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_all_scaled = scaler.fit_transform(X_all)   # all 1000 rows
X_train, X_test = X_all_scaled[:800], X_all_scaled[800:]
Which fix should the ML lead ask for?
- A. Fit the scaler on the training rows only, then reuse it to transform the test rows
- B. Switch to min-max scaling, since z-score scaling cannot be used on sensor data
- C. Fit one scaler on the training rows and a separate new scaler on the test rows
- D. Remove scaling entirely, because neural networks train equally well on raw values
- **Answer:** `A` — Fitting the scaler on X_all leaks test-set statistics into training; the scaler must be fit on X_train only and then used to transform X_test.

**Q7 (multi):** An ML engineer is preparing a short internal guide on activation functions for a team building sensor models. A reviewer must approve only the accurate lines.
Which two lines in the draft are accurate?
- A. Tanh is zero-centred, and its outputs lie between −1 and +1.
- B. Stacking ten Sigmoid layers keeps gradients strong, as each slope is near 1.
- C. ReLU saturates for large positive inputs, which slows training.
- D. Sigmoid fits the output layer of a binary fault-or-no-fault model.
- **Answer:** `A, D` — Tanh is zero-centred in (-1, 1) and Sigmoid suits binary classification outputs; stacked Sigmoids suffer vanishing gradients and ReLU does not saturate for positive inputs.

**Q8 (multi):** A product team is building four separate sensor models. For each one, an ML lead proposes one of the output-layer activation functions. Hidden layers will use ReLU in all four.
Which pairings should the team keep?
- A. Next-hour temperature forecast (a real value): Softmax output layer
- B. Steering command bounded from −1 to +1: Tanh output layer
- C. Several diseases flagged at once: one Sigmoid per output
- D. Walking, sitting or running (one class only): single Sigmoid output
- **Answer:** `B, C` — Tanh bounds outputs to [-1, 1] for steering, and one Sigmoid per output handles multi-label classification; regression needs linear output and 3-class single-label needs Softmax.

**Q9 (multi):** An embedded systems engineer is designing the data path for a wearable that recognises gestures. The setup is:
Setting	Value
Sampling rate	40 Hz
Highest useful frequency in the motion signal	15 Hz
Window length	3 seconds
Window overlap	50 %
Channels	3-axis accelerometer (x, y, z)
ADC	12-bit, measuring 0 to 4.096 V
Which conclusions hold for this setup?
- A. Each window holds 120 samples, so the input shape is (number of windows, 120, 3).
- B. With 50 % overlap, window W2 covers 1.5 s to 4.5 s of the recording.
- C. The 40 Hz rate breaks the Nyquist rule here, since 15 Hz needs at least 45 Hz.
- D. The 12-bit ADC over 0 to 4.096 V has a quantization step of about 1 mV.
- **Answer:** `A, B, D` — 40 Hz * 3 s = 120 samples per window giving shape (N, 120, 3), 50% overlap places W2 at 1.5-4.5 s, and 4.096 V / 4096 = 1 mV; 40 Hz satisfies Nyquist (2 * 15 = 30 Hz).

**Q10 (multi):** A data quality analyst checks indoor temperature readings for outliers. Error codes have already been removed. The summary statistics are:
Statistic	Value (°C)
Mean (μ)	22.0
Standard deviation (σ)	0.5
First quartile (Q1)	21.6
Third quartile (Q3)	22.4
The analyst uses two rules: flag |z| > 3, where z = (x − μ) / σ, and flag values outside Q1 − 1.5 × IQR and Q3 + 1.5 × IQR.
Which readings does the analyst's check support?
- A. A reading of 23.0 has z = 2.0, so the |z| > 3 rule flags it as an outlier.
- B. A reading of 20.6 falls below the IQR lower fence, so the IQR rule flags it.
- C. A reading of 23.8 sits above the IQR upper fence of 23.6, so it is flagged.
- D. A reading of 23.8 has z = 3.6, so the |z| > 3 rule flags it as an outlier.
- **Answer:** `C, D` — IQR is 0.8 giving fences [20.4, 23.6], so 23.8 exceeds 23.6 and has z = (23.8 - 22.0)/0.5 = 3.6 > 3; 23.0 has z = 2.0 and 20.6 is inside the fences.

### Masterclass 2: Sensors and Activation - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function that fills gaps in a sensor stream and returns the mean and range of each overlapping window.

You are an embedded ML engineer building a smart activity tracker. The wearable streams accelerometer magnitude at 2 Hz, and wireless packet loss leaves gaps. Your model needs fixed-length windows with simple time-domain features.

2. Approach:

Load the readings into a Pandas Series and fill each gap with interpolation, a straight line between neighbours.

Cut the filled series into windows of 4 samples (2 seconds) that start every 2 samples, giving 50 % overlap.

For each window, compute the mean and the range (maximum minus minimum).

Work out each window's start and end time in seconds by dividing sample positions by the sampling rate.

Return one result per window in time order, so the harness prints the format shown below.

Use only Pandas and plain Python.

3. Expected Output:

Sample input (one reading every 0.5 seconds, None marks a lost packet):

sampling rate: 2 Hz
readings: [1.0, 1.2, None, 1.6, 2.0, None, 1.0, 0.8]

Expected output for that input:

W1 0.0-2.0s mean=1.300 range=0.600
W2 1.0-3.0s mean=1.625 range=0.600
W3 2.0-4.0s mean=1.325 range=1.200

4. Starter Code:

import pandas as pd

FS = 2        # samples per second
WINDOW = 4    # samples per window (2 seconds)
STEP = 2      # start a new window every 2 samples (50 % overlap)

readings = [1.0, 1.2, None, 1.6, 2.0, None, 1.0, 0.8]

def window_features(values, fs, window, step):
    """Return a list of dicts with keys start_s, end_s, mean, range."""
    rows = []
    # TODO: fill the gaps in values with interpolation
    # TODO: loop over window start positions, compute mean and range,
    #       and append one dict per window to rows
    return rows

if __name__ == "__main__":
    for i, row in enumerate(window_features(readings, FS, WINDOW, STEP), start=1):
        print(f"W{i} {row['start_s']:.1f}-{row['end_s']:.1f}s "
              f"mean={row['mean']:.3f} range={row['range']:.3f}")

Bonus (Optional):

Add the RMS (overall energy) and the dominant frequency of each window using the FFT. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #13 (Part 1) — Academic Session 11 - Data Cleaning with Pandas (`2026-10-04`)

### Data Cleaning with Pandas - Objective (`objective`)

**Q1 (mcq):** A junior data analyst keeps mixing up students.loc[...] and students.iloc[...] while pulling rows from a students DataFrame. A senior data analyst offers a memory trick based on the extra "i" in iloc.
What does the extra "i" in iloc tell the analyst about how it selects data?
- A. It selects rows by their index labels and includes the end label
- B. It selects by integer position and has nothing to do with labels
- C. It selects by label and then resets the index to start again at 0
- D. It selects columns only, while loc is kept for selecting rows
- **Answer:** `B` — The extra "i" in iloc stands for integer position-based selection rather than label-based selection.

**Q2 (mcq):** A data engineer finds that 30 lakh customer records contain gaps where customers skipped form fields. A junior colleague proposes deleting every row that has even one missing value. A senior data engineer calls this the "ostrich mentality".
What problem with this plan is the senior engineer pointing at?
- A. Dropping is risky because it fills each gap with an incorrect zero value
- B. Dropping replaces each gap with the column mean before removing the row
- C. Dropping hides the gaps without treating them and loses valid data too
- D. Dropping can only run when every column in the table holds numbers
- **Answer:** `C` — Deleting every row with a missing value ignores why the gaps occurred and discards valid data in the remaining columns.

**Q3 (mcq):** A product analyst at an ed-tech company has a students DataFrame with a Branch column. The head of admissions wants the number of students in each branch, with the most common branch listed first.
Which single call gives the analyst this result?
- A. students['Branch'].value_counts()
- B. students['Branch'].count()
- C. students['Branch'].nunique()
- D. students['Branch'].unique()
- **Answer:** `A` — students['Branch'].value_counts() counts occurrences of each branch and returns them sorted from most to least common.

**Q4 (mcq):** A backend engineer is checking a report built from this students DataFrame, which has the default index on the left:
Student_ID	Branch	Marks
0	S101	CSE	72
1	S102	ECE	64
2	S103	ME	81
3	S104	CSE	90
4	S105	ECE	55
The report runs students.iloc[1:3].
Which Student_ID values appear in the output?
- A. S102, S103 and S104
- B. S101, S102 and S103
- C. S103 and S104 only
- D. S102 and S103 only
- **Answer:** `D` — iloc slicing is end-exclusive, so students.iloc[1:3] selects rows at positions 1 and 2 only (S102 and S103).

**Q5 (mcq):** A data analyst works with a students DataFrame that has the default index 0 to 9 and the columns Student_ID, Name, Branch and Marks. The analyst needs only the rows labelled 2, 3 and 4, and only the Name and Marks columns.
Which line should the analyst write?
- A. students.iloc[2:4, ['Name', 'Marks']]
- B. students.loc[2:5, ['Name', 'Marks']]
- C. students.loc[2:4, ['Name', 'Marks']]
- D. students[['Name', 'Marks']].iloc[2:4]
- **Answer:** `C` — loc slicing is end-inclusive, so students.loc[2:4, ['Name', 'Marks']] selects rows labelled 2, 3, and 4 with the Name and Marks columns.

**Q6 (mcq):** A data engineer is cleaning a students DataFrame whose columns are Student_ID, Branch, Marks and Attendance. Pandas is already imported as pd. The engineer runs this line to fill the missing marks:
students['Marks'] = students['marks'].fillna(50)
The line stops with a KeyError.
What is the cause of the error?
- A. fillna() accepts only the column mean, never a fixed number like 50
- B. The column is named Marks, so the lookup of marks raises the error
- C. fillna() must run on the whole DataFrame, never on a single column
- D. isnull() has to run first, or fillna() cannot locate the gaps
- **Answer:** `B` — Pandas column names are case-sensitive, so referencing 'marks' instead of 'Marks' raises a KeyError.

**Q7 (multi):** A senior data analyst is reviewing selection code written by a new team member. The code works on a students DataFrame with the default index and the columns Name, Branch and Marks, and on an employees DataFrame with the columns Employee_ID, Department and Salary.
Which statements about these selections are correct?
- A. students.loc[1:3] returns the rows labelled 1, 2 and 3
- B. students.iloc[1:3] returns the rows at positions 1, 2 and 3
- C. employees[['Employee_ID', 'Salary']] returns a two-column DataFrame
- D. students.loc[:, 1:3] picks the second and third columns by position
- **Answer:** `A, C` — loc[1:3] includes label 3 and double brackets return a two-column DataFrame; iloc[1:3] excludes position 3 and loc cannot slice string column labels with 1:3.

**Q8 (multi):** A data engineer receives a students DataFrame where some fields were never collected. Pandas shows the gaps as NaN:
Student_ID	Marks	Attendance	Study_Hours
0	S1	72	NaN	3
1	S2	NaN	80	NaN
2	S3	65	90	4
3	S4	NaN	85	2
Which readings of the missing-value checks on this table are accurate?
- A. students.isnull().sum() returns one total of 4 for the whole table
- B. students.isnull().sum().sum() returns 4 for the whole table
- C. students[students.isnull().any(axis=1)] keeps only 2 rows
- D. students.isnull().sum(axis=1) gives 2 for the row labelled 1
- **Answer:** `B, D` — isnull().sum().sum() totals all 4 NaNs across the table, and row 1 has 2 NaNs (Marks and Study_Hours); isnull().sum() gives per-column sums and 3 rows contain NaNs.

**Q9 (multi):** An operations analyst at a training institute must compute the class average attendance. Two students have no attendance recorded:
Student_ID	Attendance
S1	70
S2	NaN
S3	90
S4	80
S5	NaN
The analyst plans to run:
average_attendance = students['Attendance'].mean()
students['Attendance'] = students['Attendance'].fillna(average_attendance)
Which conclusions about this column and these choices hold?
- A. The mean of the three recorded values is 80, so both gaps become 80
- B. Filling both gaps with 100 instead would leave the class average at 80
- C. Dropping the rows that have gaps keeps 4 of the 5 students in the table
- D. Filling both gaps with 60 instead would pull the class average down to 72
- **Answer:** `A, D` — The mean of [70, 90, 80] is 80, and replacing both gaps with 60 gives (70+60+90+80+60)/5 = 72; filling with 100 yields 88 and dropping gaps leaves 3 rows.

**Q10 (multi):** A data engineer is preparing a branch report from this students DataFrame:
Student_ID	Branch	Marks
S1	CSE	70
S2	ECE	82
S3	NaN	64
S4	CSE	91
S5	ME	58
S6	CSE	77
S7	NaN	85
The engineer then fills the gaps with a new category:
students['Branch'] = students['Branch'].fillna('Unknown')
Which of these results would the engineer actually see?
- A. Before the fill, students['Branch'].count() returns 7, one per row
- B. After the fill, value_counts() on Branch lists CSE first with a count of 3
- C. After the fill, nunique() on Branch returns 4, since Unknown is now a value
- D. sort_values('Branch') reorders the Branch column but leaves Marks in place
- **Answer:** `B, C` — After filling NaNs with 'Unknown', CSE leads value_counts() with 3 and nunique() returns 4; pre-fill count() ignores NaNs (returning 5) and sort_values reorders full rows.

### Data Cleaning with Pandas - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Pandas script that fills every missing value in a students table and prints the branch counts.

You are a data analyst at a coaching institute. The weekly progress report breaks whenever marks, attendance or branch are missing. Missing values in Pandas show up as NaN (Not a Number) or None, and both mean the same thing.

2. Approach:

Count the total missing values in the whole table and print that number.

Fill the missing Marks with the mean of the marks that are present.

Fill the missing Attendance with the mean of the attendance values that are present.

Fill the missing Branch values with a new category called "Unknown".

Print the total missing count again to confirm it is now 0.

Print the number of students in each branch, from most frequent to least frequent.

3. Expected Output:

Sample input (the students table, with missing cells shown as None):

Student_ID  Branch  Marks  Attendance
S01         CSE     78     90
S02         ECE     None   85
S03         None    64     70
S04         CSE     88     None
S05         ME      59     75
S06         CSE     None   95
S07         ECE     71     80
S08         None    90     65
S09         CSE     82     85
S10         ECE     68     75

Expected output for that input:

Missing before: 5
Marks filled with: 75.0
Attendance filled with: 80.0
Missing after: 0
Branch
CSE        4
ECE        3
Unknown    2
ME         1
Name: count, dtype: int64

4. Starter Code:

import pandas as pd

# The sample table is already filled in for you.
students = pd.DataFrame({
    'Student_ID': ['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09', 'S10'],
    'Branch': ['CSE', 'ECE', None, 'CSE', 'ME', 'CSE', 'ECE', None, 'CSE', 'ECE'],
    'Marks': [78, None, 64, 88, 59, None, 71, 90, 82, 68],
    'Attendance': [90, 85, 70, None, 75, 95, 80, 65, 85, 75],
})

# TODO: count all missing values in the table
missing_before = None
print("Missing before:", missing_before)

# TODO: compute the mean marks and fill the missing Marks
average_marks = None

# TODO: compute the mean attendance and fill the missing Attendance
average_attendance = None

# TODO: fill the missing Branch values with 'Unknown'

print("Marks filled with:", average_marks)
print("Attendance filled with:", average_attendance)

# TODO: count all missing values again
missing_after = None
print("Missing after:", missing_after)

# TODO: print the number of students in each branch

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #14 (Part 1) — Academic Session 12 - Data Exploration with Pandas (`2026-10-10`)

### Data Exploration with Pandas - Objective (`objective`)

**Q1 (mcq):** A junior data analyst has just loaded a students DataFrame in pandas. Before filtering any rows, the analyst wants to confirm how many rows and how many columns the data has, in a single (rows, columns) pair.
Which check should the analyst run?
- A. students.head(), which shows the first five rows
- B. students.shape, which returns a (rows, columns) pair
- C. students.columns, which lists every column name
- D. students["Marks"] > 80, which returns a Boolean mask per row
- **Answer:** `B` — The .shape attribute returns a (rows, columns) tuple showing the DataFrame dimensions.

**Q2 (mcq):** A reporting engineer writes students["Marks"] > 80 on its own line, before passing it into students[...]. A teammate asks what that comparison actually produces.
What does the comparison students["Marks"] > 80 produce?
- A. A new DataFrame holding only rows with Marks above 80
- B. A single True or False value for the entire Marks column
- C. A list of the column names whose values exceed 80
- D. One True or False value per row, which acts as a mask
- **Answer:** `D` — Comparing a Series to a scalar produces a Boolean Series with one True or False value per row, acting as a filter mask.

**Q3 (mcq):** A placement coordinator needs every student who scored more than 70 marks and also has attendance above 90. The DataFrame is called students and has Marks and Attendance columns.
Which expression returns exactly those students?
- A. students[(students["Marks"] > 70) & (students["Attendance"] > 90)]
- B. students[(students["Marks"] > 70) and (students["Attendance"] > 90)]
- C. students[(students["Marks"] > 70) | (students["Attendance"] > 90)]
- D. students[students["Marks"] > 70 & students["Attendance"] > 90]
- **Answer:** `A` — Combining multiple Pandas conditions requires the bitwise & operator with each condition wrapped in parentheses.

**Q4 (mcq):** A teaching assistant has a scores DataFrame with these rows:
ID	Marks
S1	74
S2	75
S3	82
S4	90
S5	91
The assistant runs scores[scores["Marks"].between(75, 90)].
Which rows does this filter return?
- A. 1 row: only Marks of 82
- B. 2 rows: Marks 82 and 90
- C. 3 rows: Marks 75, 82 and 90
- D. 4 rows: Marks 75, 82, 90, 91
- **Answer:** `C` — Series.between(75, 90) is inclusive of both bounds by default, returning the 3 rows with Marks 75, 82, and 90.

**Q5 (mcq):** A warehouse analyst has an orders DataFrame with a Quantity column. The analyst must keep only the orders whose quantity is exactly 2, 3 or 6. Orders with quantity 4 or 5 must not appear. The analyst wants to avoid writing a long chain of repeated OR conditions.
Which expression should the analyst use?
- A. orders[orders["Quantity"].between(2, 6)]
- B. orders[orders["Quantity"].isin([2, 3, 6])]
- C. orders[orders["Quantity"] == [2, 3, 6]]
- D. orders[orders["Quantity"].between(2, 3)]
- **Answer:** `B` — .isin([2, 3, 6]) filters for exact membership in the list [2, 3, 6] while excluding quantities 4 and 5.

**Q6 (mcq):** A frontend engineer is building a live search box over a products DataFrame. The Product column holds names such as "Wireless Mouse", "Wireless Keyboard" and "Laptop Stand". The engineer runs products[products["Product"].str.contains("wireless")] and gets an empty result.
Which change makes the search return the wireless products?
- A. Switch to products["Product"] == "wireless" for a name match
- B. Drop str and call .contains("wireless") on the column itself
- C. Add na=False so that missing product names get skipped
- D. Add case=False, since str.contains() is case sensitive
- **Answer:** `D` — str.contains() is case-sensitive by default, so adding case=False matches "Wireless" regardless of letter case.

**Q7 (multi):** A data engineer works with a students DataFrame whose Branch column contains only three values: CSE, IT and ECE. The task is to list every student except those from ECE.
Which two expressions return exactly the non-ECE students?
- A. students[students["Branch"] != "ECE"]
- B. students[students["Branch"] == "ECE"]
- C. students[students["Branch"].isin(["CSE", "IT"])]
- D. students[students["Branch"].isin(["CSE", "ECE"])]
- **Answer:** `A, C` — With only CSE, IT, and ECE present, != "ECE" and .isin(["CSE", "IT"]) both return every non-ECE student.

**Q8 (multi):** A senior data analyst is writing a code-review checklist for teammates who filter pandas DataFrames with several conditions before selecting columns.
Which statements belong on the checklist as correct rules?
- A. Python's and keyword can join two conditions in the brackets if each one is in parentheses.
- B. Each individual condition must be wrapped in its own parentheses when joined by & or |.
- C. The | symbol keeps a row only when both of the joined conditions are True for it.
- D. loc takes a row filter first and a column list second, with a comma in between.
- **Answer:** `B, D` — Each condition must be wrapped in parentheses around & or |, and loc takes a row filter before a comma and column list; Python's 'and' fails on Series and | means OR.

**Q9 (multi):** An HR analyst has a staff DataFrame with these rows:
ID	Dept	Score	Hours
E1	Sales	68	6
E2	Ops	72	3
E3	Sales	85	8
E4	Tech	90	5
E5	Ops	59	7
E6	Tech	77	2
The analyst writes four predictions about what different filters return.
Which predictions are correct for this table?
- A. staff[staff["Score"].between(72, 85)] returns 3 rows: E2, E3 and E6
- B. staff[(staff["Dept"] == "Ops") & (staff["Hours"] > 5)] returns E2 and E5
- C. staff[staff["Hours"].isin([2, 5, 8])] returns 3 rows: E3, E4 and E6
- D. staff.loc[staff["Score"] > 80, ["ID", "Dept"]] returns 2 rows and 2 columns
- **Answer:** `A, C, D` — Score.between(72, 85) returns E2, E3, E6; Hours.isin([2, 5, 8]) returns E3, E4, E6; and Score > 80 returns 2 rows (E3, E4) with 2 columns; E2 has Hours=3 so it fails Hours > 5.

**Q10 (multi):** An e-commerce product manager reviews search logic on this products DataFrame:
Product	Price
Desk Lamp	1200
LED Lamp Pro	2500
lamp shade	800
Floor Lamp	3100
Table Fan	1800
Which two claims about these filters hold?
- A. products[products["Product"].str.contains("Lamp")] returns 4 rows, lamp shade included
- B. products[products["Product"].str.contains("lamp", case=False)] returns 4 rows
- C. products.loc[products["Price"].between(1200, 2500), ["Product"]] returns 3 rows
- D. products[products["Product"] == "Lamp"] returns the 3 rows that contain Lamp
- **Answer:** `B, C` — str.contains("lamp", case=False) matches all 4 lamp items, and Price.between(1200, 2500) matches 3 rows (1200, 2500, 1800).

### Data Exploration with Pandas - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function search_catalog() that returns the name and price of products matching a keyword within a price range.

You are a backend engineer building the search box for an electronics store. Shoppers type a word in any letter case. Some catalog rows have no product name. Shoppers also set a minimum and a maximum price, and both limits count as matches.

2. Approach:

Build a text mask on the Product column with str.contains() that ignores letter case and skips missing names.

Build a price mask on the Price column with between(), using the low and high limits.

Combine the two masks with &, keeping each condition in its own parentheses.

Use loc to apply the combined mask and keep only the Product and Price columns.

Return the result, then print it for the sample call shown below.

Use pandas only, with no other libraries.

3. Expected Output:

Sample input (a products DataFrame with columns Product as text and Price as a whole number):

   Product          Price
0  Laptop Pro       85000
1  laptop sleeve     1500
2  Wireless Mouse     900
3  (missing name)    1200
4  Gaming Laptop    62000
5  Laptop Stand      2500

Sample call: search_catalog(products, "LAPTOP", 1000, 70000)

Expected output for that input:

         Product  Price
1  laptop sleeve   1500
4  Gaming Laptop  62000
5   Laptop Stand   2500

4. Starter Code:

import pandas as pd

products = pd.DataFrame({
    "Product": ["Laptop Pro", "laptop sleeve", "Wireless Mouse", None, "Gaming Laptop", "Laptop Stand"],
    "Price": [85000, 1500, 900, 1200, 62000, 2500],
})

def search_catalog(products, keyword, low, high):
    # TODO: build the text mask on "Product" (ignore case, skip missing names)
    # TODO: build the price mask on "Price" (low and high are both included)
    # TODO: combine the masks and return only the "Product" and "Price" columns
    pass

if __name__ == "__main__":
    print(search_catalog(products, "LAPTOP", 1000, 70000))

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.

Resources (Optional Practice)

The required portion of this question is fully completable from the inlined sample
data above. The resources below are provided for ambitious learners who want to
practice against a realistic-scale dataset locally.

resources:
  - filename: products.csv
    type: csv
    rows: 2000
    seed: 17
    schema:
      - {name: Product, type: str, faker: product}
      - {name: Price, type: int, range: [500, 90000]}

Download links:

products.csv — https://s13n-curr-images-bucket.s3.ap-south-1.amazonaws.com/q11-resources/171870/products.csv


## Diary #15 (Part 1) — Academic Session 13 - Data Visualisation with Matplotlib (`2026-10-11`)

### Data Visualisation with Matplotlib - Objective (`objective`)

**Q1 (mcq):** A school operations analyst keeps a daily attendance table for a coaching centre.
Day	Students present
Monday	28
Tuesday	31
Wednesday	27
Thursday	36
Friday	40
The centre head asks whether attendance is generally rising or falling across the week. The analyst plans to use data visualisation and turn the table into a Matplotlib chart.
Which statement best explains why a chart helps with this question?
- A. A table is better for trends because every exact value stays visible for side-by-side checks.
- B. A chart shows the pattern at a glance, while a table needs value-by-value comparisons.
- C. A chart is only needed when the table has more than a few hundred rows of attendance data.
- D. A table and a chart reveal trends equally well, so the choice is purely a matter of taste.
- **Answer:** `B` — A chart reveals the overall upward or downward pattern visually at a glance, whereas a table requires comparing numbers row by row.

**Q2 (mcq):** A QA engineer reviews a weekly defects chart built with this call.
plt.plot(weeks, defects, marker="D")
What shape marks each actual data point on this line?
- A. Each data point is drawn as a small circle.
- B. Each data point is drawn as a small square.
- C. Each data point is drawn as a small triangle.
- D. Each data point is drawn as a small diamond.
- **Answer:** `D` — In Matplotlib, marker="D" draws each data point as a small diamond.

**Q3 (mcq):** A support team lead is building a data visualisation of resolved tickets per team with plt.bar(teams, tickets). Managers keep guessing bar heights, so the lead wants the exact count printed on top of every bar.
Which code adds the value labels correctly?
- A. bars = plt.bar(teams, tickets) then plt.bar_label(bars)
- B. plt.bar(teams, tickets) then plt.bar_label(teams)
- C. bars = plt.bar(teams, tickets) then plt.bar_label(tickets)
- D. plt.bar(teams, tickets) then plt.bar_label() alone
- **Answer:** `A` — plt.bar_label() takes the BarContainer returned by plt.bar(), so capturing bars = plt.bar(...) and calling plt.bar_label(bars) labels each bar.

**Q4 (mcq):** A logistics analyst runs this script to compare orders by region.
import matplotlib.pyplot as plt
regions = ["North", "South", "East"]
orders = [120, 90, 150]
plt.barh(regions, orders)
plt.xlabel("Number of Orders")
plt.ylabel("Region")
plt.show()
Which description matches the chart this script draws?
- A. Three vertical bars, regions along the x-axis and order counts on the y-axis.
- B. Three points joined by straight lines, showing an order trend from North to East.
- C. Three horizontal bars, regions along the y-axis and order counts on the x-axis.
- D. Three scattered points, with regions on the y-axis and no bars drawn at all.
- **Answer:** `C` — plt.barh(regions, orders) creates horizontal bars with the categories (regions) on the y-axis and the counts (orders) along the x-axis.

**Q5 (mcq):** A growth product manager has two numeric lists for ten marketing campaigns: ad_spend and leads. The manager wants to see how leads change as ad spend increases, with each campaign shown on its own.
Which call should the manager use?
- A. plt.bar(ad_spend, leads) to compare each campaign as a category
- B. plt.barh(leads, ad_spend) to list campaigns as sideways bars
- C. plt.plot(leads, ad_spend) to join the campaigns into one trend line
- D. plt.scatter(ad_spend, leads) to place each campaign as one point
- **Answer:** `D` — plt.scatter(ad_spend, leads) plots each campaign as an independent point to show the relationship between two numeric variables.

**Q6 (mcq):** A business analyst wrote this script to compare two stores. Reviewers say they cannot tell which line belongs to which store.
plt.plot(months, store_a, marker="o", label="Store A")
plt.plot(months, store_b, marker="s", label="Store B")
plt.title("Monthly Sales: Store A vs Store B")
plt.xlabel("Month")
plt.ylabel("Sales (in Cr)")
plt.grid(True)
plt.show()
Which single change fixes the problem?
- A. Add marker="o" to both calls so each line gets a distinct shape
- B. Add plt.legend() before plt.show() so labels map to colours
- C. Add plt.grid(True) a second time so the lines are easier to tell
- D. Replace label= with color= so each line shows its store name
- **Answer:** `B` — Labels passed to plt.plot() are only displayed on the chart after calling plt.legend() before plt.show().

**Q7 (multi):** A weather data analyst plots daily temperatures with this call.
plt.plot(days, temps, marker="s", color="green", linestyle="--")
plt.show()
Which statements about the resulting chart are correct?
- A. Each actual data point is highlighted with a square marker.
- B. The line is drawn solid because markers override linestyle.
- C. The line between points is dashed and coloured green.
- D. Grid lines appear, since adding a marker turns them on.
- **Answer:** `A, C` — marker="s" draws square markers, color="green" colors the line green, and linestyle="--" draws a dashed line; markers do not override linestyle or turn on grid lines.

**Q8 (multi):** A UX researcher is charting how many survey respondents picked each of five design tools. The researcher uses plt.bar() and is now polishing the chart.
Which two statements about this bar chart are correct?
- A. Lines joining the bars would show a meaningful trend across these categories.
- B. Passing one value such as color="red" gives every bar the same colour.
- C. plt.bar_label() can take the list of category names to print the values.
- D. After switching to plt.barh(), the x and y axis labels should be exchanged.
- **Answer:** `B, D` — Passing a single color string colors every bar uniformly, and switching from plt.bar() to plt.barh() swaps the axes so the x and y axis labels must be exchanged.

**Q9 (multi):** A growth analyst records ad spend and sign-ups for six campaigns.
Campaign	ad_spend	signups
C1	2	18
C2	4	25
C3	5	31
C4	7	38
C5	9	47
C6	10	52
The analyst wants to see how sign-ups change as ad spend increases.
Which statements about charting this data are correct?
- A. plt.scatter(ad_spend, signups) puts spend on the x-axis and sign-ups on the y-axis.
- B. The points rise from lower left to upper right, so the two variables are positively related.
- C. A categorical channel column can be shown by colour, using one labelled scatter call per channel plus a legend.
- D. Since both columns are numeric, a line plot joining the campaigns is the better tool for this relationship question.
- **Answer:** `A, B, C` — plt.scatter(ad_spend, signups) maps spend to x and sign-ups to y, shows a positive upward trend, and supports per-channel colored scatter calls with a legend.

**Q10 (multi):** A customer-support manager tracks resolved tickets per month for two teams.
Month	Team X	Team Y
Jul	42	30
Aug	38	36
Sep	45	33
Oct	51	40
Nov	49	47
Dec	56	52
The manager wants one chart that compares how both teams trend over these months.
Which of these statements hold for this data and a Matplotlib chart of it?
- A. plt.bar() is the right chart here, because a bar plot is the standard choice for showing a trend over time.
- B. Team X's resolved tickets rise every single month from July to December with no dip along the way.
- C. Two plt.plot() calls, each with its own label, followed by plt.legend(), show both trends on one chart.
- D. Team Y ends December above its July value and rises in four of its five month-to-month steps.
- **Answer:** `C, D` — Two labelled plt.plot() calls with plt.legend() compare both time trends, and Team Y ends above July (52 vs 30) while rising in 4 of 5 steps; Team X dips in Aug and Nov.

### Data Visualisation with Matplotlib - Subjective (`subjective`)

1. Problem Statement:

Your task: Write one Matplotlib script that draws a labelled line chart comparing monthly app sign-ups for the North and South regions.

You are a data analyst at a mobile app company. The marketing head wants a data visualisation of both regional trends on a single chart. Anyone reading the chart must be able to tell the two regions apart without asking you.

2. Approach:

Import the pyplot module from Matplotlib with its standard alias.

Draw the North series as a line with circle markers and a label of "North".

Draw the South series as a dashed line with square markers and a label of "South".

Add the title "Monthly Sign-ups: North vs South", the x-axis label "Month" and the y-axis label "Sign-ups".

Show the legend and turn on the grid lines.

Display the finished figure as the last step.

3. Expected Output:

Sample input (monthly sign-ups):

months = Jan, Feb, Mar, Apr, May, Jun
north  = 120, 135, 128, 150, 162, 170
south  = 100, 118, 125, 122, 140, 158

Expected output for that input (one chart window showing):

- Title: Monthly Sign-ups: North vs South
- X-axis labelled "Month", showing Jan to Jun
- Y-axis labelled "Sign-ups"
- North: solid line with circle markers at each month
- South: dashed line with square markers at each month
- A legend naming North and South
- Grid lines visible behind both lines

4. Starter Code:

import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
north = [120, 135, 128, 150, 162, 170]
south = [100, 118, 125, 122, 140, 158]

# TODO: draw the North line with circle markers and a label

# TODO: draw the South line as a dashed line with square markers and a label

# TODO: add the title and both axis labels

# TODO: show the legend and turn on the grid

plt.show()

Bonus (Optional):

Below the line chart, draw a second chart. Show June sign-ups for both regions as horizontal bars, print each value on its bar, and swap the axis labels to suit horizontal bars. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #16 (Part 1) — Academic Session 14 - Exploring a Real Dataset End-to-End (`2026-10-17`)

### Exploring a Real Dataset End-to-End - Objective (`objective`)

**Q1 (mcq):** A junior data analyst ran df.sample(3) on a student DataFrame and shared the result with higher management. When the analyst reran the same notebook the next day, a different set of three rows came back, so the result could not be regenerated.
Which change makes the random pick repeatable on every rerun?
- A. Sort the sampled rows with a sort call before showing the result
- B. Pass a fixed number to the random_state parameter of df.sample()
- C. Store the df.sample(3) result in a variable and reuse that variable
- D. Call df.info() before sampling so that the row order stays fixed
- **Answer:** `B` — Passing a fixed integer to random_state seeds the random number generator so df.sample() picks the exact same rows on every rerun.

**Q2 (mcq):** A QA engineer is checking a small DataFrame of student records before cleaning it:
index	Student	Marks
0	S21	70
1	S22	64
2	S23	81
3	S21	70
4	S24	64
Which boolean Series does df.duplicated() return for these five rows?
- A. True, False, False, True, False
- B. False, False, False, True, True
- C. True, False, False, False, False
- D. False, False, False, True, False
- **Answer:** `D` — By default df.duplicated() uses keep='first', marking only row 3 (a repeat of row 0: S21, 70) as True and all others as False.

**Q3 (mcq):** A data engineer has already imputed every numeric column of df with its median. One cell in the text column Student is still empty, and the fix must be permanent.
Which line correctly fills the missing student name?
- A. df["Student"] = df["Student"].fillna("Unknown")
- B. df["Student"] == df["Student"].fillna("Unknown")
- C. df["Student"] = df["Student"].fillna(df["Student"].median())
- D. df["Student"] = df["Student"].fillany("Unknown")
- **Answer:** `A` — Assigning df["Student"].fillna("Unknown") back to df["Student"] permanently fills missing text entries with "Unknown".

**Q4 (mcq):** A business analyst is testing an age filter on a small Series before applying it to the full DataFrame:
ages = pd.Series([16, 25, 100, 101, 15])
ages.between(16, 100)
What boolean values does this code return, in order?
- A. False, True, False, False, False
- B. True, True, False, False, False
- C. True, True, True, False, False
- D. True, True, True, True, False
- **Answer:** `C` — pd.Series.between(16, 100) is inclusive on both ends by default, returning True for 16, 25, and 100, and False for 101 and 15.

**Q5 (mcq):** A backend engineer runs df.drop_duplicates() in a notebook. The output shows no repeated rows, yet checking df afterwards still shows the duplicate row. The engineer needs to keep the de-duplicated data and leave the original df unchanged.
Which approach should the engineer choose?
- A. Rerun it as df.drop_duplicates(inplace=False) so the change is saved
- B. Store the result with df1 = df.drop_duplicates() and use df1 from then on
- C. Write df2 = df, then call df2.drop_duplicates(inplace=True) on it
- D. Wrap it as print(df.drop_duplicates()) so the de-duplicated rows show
- **Answer:** `B` — Assigning df1 = df.drop_duplicates() saves the de-duplicated DataFrame to df1 while leaving the original df unmodified.

**Q6 (nat):** A data quality analyst loads a DataFrame df with 6 rows and 4 columns. Running df.isnull().sum() prints:
Student       1
Age           2
Marks         1
Attendance    1
dtype: int64
The analyst then runs df.isnull().values.mean() * 100 to report what share of the complete dataset is missing.
Rounded to 2 decimal places, what value does this expression return?
- **Answer:** `20.83` — There are 1 + 2 + 1 + 1 = 5 missing cells out of 6 * 4 = 24 total cells, and (5 / 24) * 100 rounds to 20.83.

**Q7 (multi):** A data analyst is writing a short checklist for a new teammate on how to detect missing values before any cleaning starts.
Which two statements belong in the checklist?
- A. df.isnull() returns a DataFrame of booleans in which True marks a missing value
- B. df.isnull().sum() returns one total count of missing values for the whole DataFrame
- C. df.isnull().values.any() returns True if at least one value is missing anywhere
- D. df.info() lists the number of missing values in each column under a null count
- **Answer:** `A, C` — df.isnull() returns a boolean DataFrame where True marks missing cells, and df.isnull().values.any() returns True if any value is missing; df.isnull().sum() gives per-column counts and df.info() shows Non-Null counts.

**Q8 (multi):** A product analyst is standardizing a text-heavy student DataFrame. The Course column has values like "  data science  " with extra spaces, and the Branch column has codes like "cse" and "Ece", where every letter of a branch code has a meaning.
Which statements about this cleanup are correct?
- A. .str.title() also removes the leading and trailing spaces around each value
- B. .str.strip().str.title() turns "  data science  " into "Data Science"
- C. Branch codes such as "cse" should be converted with .str.title() like names
- D. A value stored with a stray trailing space can fail an exact-match search
- **Answer:** `B, D` — Chaining .str.strip().str.title() removes extra spaces before title-casing into "Data Science", and stray trailing spaces cause exact-match searches to fail.

**Q9 (multi):** A senior data analyst receives this messy DataFrame df:
index	Student	Age	Marks	Attendance
0	S01	19	72	88
1	S02	22	NaN	91
2	S03	150	64	79
3	S01	19	72	88
4	NaN	21	105	95
5	S05	NaN	58	120
The analyst cleans it in this order:
Remove duplicates with drop_duplicates().
Fill each missing numeric value with the median of its own column.
Fill the missing Student value with "Unknown".
Keep only rows where Age is between 16 and 100, and Marks and Attendance are each between 0 and 100, using a criteria mask to build cleaned_df.
Which of these outcomes are correct?
- A. df.duplicated().sum() on the original DataFrame returns 1
- B. The missing Age in row 5 is filled with 21.5 after de-duplication
- C. The missing Marks in row 1 is filled with 72 after de-duplication
- D. cleaned_df keeps exactly 2 rows once the criteria mask is applied
- **Answer:** `A, B, D` — The original df has 1 duplicate (row 3), leaving 5 rows whose Age median is 21.5 and Marks median is 68.0 (not 72); after filtering Age [16,100], Marks [0,100], and Attendance [0,100], only rows 0 and 1 remain.

**Q10 (multi):** A lead data engineer is reviewing a teammate's cleaning script and writes four review comments about how Pandas behaves.
Which review comments are accurate?
- A. After df3 = df2.copy(), filling df3's columns leaves df2 exactly as it was
- B. df3 = df2.dropna(inplace=True) stores the row-dropped DataFrame in df3
- C. For a boolean Series [True, False, True, True], .mean() returns 0.75
- D. Joining two .between() masks with the keyword and is the right way to combine them
- **Answer:** `A, C` — df2.copy() creates an independent DataFrame so edits to df3 do not affect df2, and .mean() on a boolean Series treats True as 1 and False as 0 (3/4 = 0.75); inplace=True returns None and Series masks must use & rather than and.

### Exploring a Real Dataset End-to-End - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function clean_students(df) that returns a fully cleaned copy of a messy student DataFrame.

You are a data analyst at a college. The academic office exports student records every week. The export has repeated rows, empty cells, mixed-case branch codes and impossible values. Your function must fix all of these without changing the original DataFrame.

2. Approach:

Remove duplicate rows and work on a copy, so the original df is never changed.

Fill missing Age, Marks and Attendance values with the median of that same column.

Fill the missing Student value with "Unknown".

Convert every Branch code to upper case, because each code is an acronym.

Keep only rows where Age is 16 to 100, and Marks and Attendance are each 0 to 100.

Use Pandas methods only and assign every change back so it sticks.

3. Expected Output:

Sample input (7 rows; columns Student text, Branch text, Age number, Marks number, Attendance number):

index,Student,Branch,Age,Marks,Attendance
0,S11,cse,20,81,92
1,S12,ECE,NaN,67,85
2,S13,me,23,NaN,78
3,S11,cse,20,81,92
4,NaN,Cse,19,74,NaN
5,S15,ece,210,59,88
6,S16,ME,22,112,90

Expected output for that input:

   Student Branch   Age  Marks  Attendance
0      S11    CSE  20.0   81.0        92.0
1      S12    ECE  22.0   67.0        85.0
2      S13     ME  23.0   74.0        78.0
4  Unknown    CSE  19.0   74.0        88.0
Original rows: 7

4. Starter Code:

import numpy as np
import pandas as pd

data = {
    "Student": ["S11", "S12", "S13", "S11", np.nan, "S15", "S16"],
    "Branch": ["cse", "ECE", "me", "cse", "Cse", "ece", "ME"],
    "Age": [20, np.nan, 23, 20, 19, 210, 22],
    "Marks": [81, 67, np.nan, 81, 74, 59, 112],
    "Attendance": [92, 85, 78, 92, np.nan, 88, 90],
}
df = pd.DataFrame(data)

def clean_students(df):
    # TODO: remove duplicates and work on a copy
    # TODO: fill Age, Marks and Attendance with each column's own median
    # TODO: fill the missing Student value with "Unknown"
    # TODO: convert Branch to upper case
    # TODO: build a criteria mask and return only the valid rows
    pass

cleaned_df = clean_students(df)
print(cleaned_df)
print("Original rows:", len(df))

Bonus (Optional):

Also print the percentage of missing cells in the original df, rounded to 2 decimal places, using the boolean mean trick. For the sample input it should be 11.43. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #17 (Part 1) — Academic Session 15 - What is Machine Learning? Supervised vs Unsupervised Learning (`2026-10-18`)

### What is Machine Learning? Supervised vs Unsupervised Learning - Objective (`objective`)

**Q1 (mcq):** A product manager is writing a pitch for a photo-search feature. The engineering lead explains that the system was trained on data so it can identify patterns in new photos, the way a person learns from experience. The lead adds one detail: the model is built with neural networks.
Which description of this system is correct?
- A. Deep learning, which sits outside machine learning entirely
- B. Deep learning, which is also machine learning and also AI
- C. Machine learning, but not a part of artificial intelligence
- D. Artificial intelligence, but not machine learning itself
- **Answer:** `B` — Models built with neural networks are deep learning, which is a subset of machine learning and artificial intelligence.

**Q2 (mcq):** A data analyst at a real-estate portal is building a model. The inputs are locality, size or area, number of BHK, car parking and amenities. The model must output the selling price of each house in rupees.
Which type of machine learning problem is this?
- A. Binary classification, since the output is one of two classes
- B. Multi-class classification, since there are many localities
- C. Clustering, since similar houses are grouped into buckets
- D. Regression, since the output is a numerical price value
- **Answer:** `D` — Predicting a continuous numerical value such as house selling price in rupees is a regression problem.

**Q3 (mcq):** A QA engineer is testing a review tagger. Its rule is: if the word "good" appears in a review, label it positive, otherwise label it negative. The review "This was not a good purchase at all" is truly negative, but the tagger labels it positive.
Which term describes this error?
- A. A false positive: actually negative, but labelled positive
- B. A false negative: actually negative, but labelled positive
- C. A false negative: actually positive, but labelled negative
- D. A correct label, since the word "good" really is present
- **Answer:** `A` — Labelling an actually negative review as positive is a false positive.

**Q4 (mcq):** A support engineer runs this early keyword-based spam check on one incoming message:
message = "Claim your lotery reward now"
message = message.lower()
if "win" in message or "prize" in message or "lottery" in message:
    print("Possible spam")
else:
    print("Probably not spam")
What does the code print?
- A. Possible spam, since "lotery" is close enough to lottery
- B. Possible spam, since "claim" matches a listed spam word
- C. Probably not spam, since no listed word appears in it
- D. An error, since capital letters break the in check
- **Answer:** `C` — Because "lotery" is misspelled and neither "win", "prize", nor "lottery" appears in the lowercased message, the else branch prints "Probably not spam".

**Q5 (mcq):** An ML engineer has 1,500 labelled rows for a pass-or-fail model. The engineer wants a fair measure of how the model performs on unseen data, using the standard 80/20 train-test split.
Which procedure should the engineer follow?
- A. Train on all 1,500 rows, then test on 300 of those same rows
- B. Split into 1,200 and 300 rows first, train on 1,200, test on 300
- C. Train on 1,200 rows, then test on 300 rows taken from the 1,200
- D. Train on all 1,500 rows and report the training result as a score
- **Answer:** `B` — Splitting the 1,500 rows into 1,200 training and 300 unseen testing rows before training ensures an unbiased evaluation on unseen data.

**Q6 (nat):** A data engineer collects 2,350 rows for a churn model. During cleaning and pre-processing, 150 duplicate rows are removed. The cleaned data is then split with the standard 80/20 train-test split.
As a whole number, how many rows go into the testing data?
- **Answer:** `440` — Removing 150 duplicates from 2,350 rows leaves 2,200 rows, and 20% of 2,200 for the test split is 440 rows.

**Q7 (multi):** A platform team is sorting its upcoming ML projects into supervised and unsupervised learning. Supervised learning needs training data that has both the records and their labels. Unsupervised learning works on unlabelled data and returns a group or a pattern.
Which of these projects are supervised learning problems?
- A. A spam filter trained on emails each tagged spam or not spam
- B. Grouping app users into buckets when no user carries a label
- C. An oil price model trained on past rows that include the price
- D. Flagging unusual card transactions in data with no fraud tag
- **Answer:** `A, C` — Training a spam filter on labelled emails and training an oil price model on rows with known prices are supervised learning, whereas grouping or flagging unlabelled data is unsupervised.

**Q8 (multi):** A growth analyst at a subscription app is setting up a customer churn model. Churn means an existing customer leaving the platform. A sample of the training data looks like this:
days_since_last_login	tickets_raised	money_spent	churned
3	0	5400	No
41	4	900	Yes
12	1	2600	No
58	6	300	Yes
Which two statements about this setup are correct?
- A. It is regression, because money spent is a numerical column
- B. The churned column is the target, also called the label
- C. tickets_raised is the target, since it shows dissatisfaction
- D. It is binary classification, since the outcome is yes or no
- **Answer:** `B, D` — The churned column (Yes/No) is the target label, making this a binary classification task.

**Q9 (multi):** A product analyst tests a rule-based review tagger. The rule lowercases each review, labels it positive if "good" appears, and labels it negative otherwise. Six reviews with their actual labels:
#	Review	Actual label
1	Good battery life	Positive
2	Not a good fit for me	Negative
3	Excellent build quality	Positive
4	Screen cracked in a week	Negative
5	Amazing camera	Positive
6	Delivery was slow	Negative
Which statements about the rule's results hold true?
- A. The rule produces exactly 2 false negatives, reviews 3 and 5
- B. Review 2 is a false positive, labelled positive by mistake
- C. The rule gives 4 of the 6 reviews their actual label overall
- D. A model trained on labelled reviews learns patterns, not one word
- **Answer:** `A, B, D` — Reviews 3 and 5 are false negatives, review 2 is a false positive, and only 3 of 6 (reviews 1, 4, 6) are labelled accurately by the keyword rule, whereas a trained ML model learns broader patterns.

**Q10 (multi):** A food-delivery company is planning two features. One uses unsupervised learning to send different notifications to different user types. The other replaces a fixed checkout discount rule. The team lead lists four claims about these two features in the planning document.
Which claims should the team lead accept as correct?
- A. A rule "discount if the amount is above 3000" counts as ML
- B. A trained model is guaranteed to match fixed rules like marks >= 40
- C. Grouping users as new, high-paying or low-paying is clustering
- D. Understanding the problem statement comes before data collection
- **Answer:** `C, D` — Grouping unlabelled users into behavioural segments is clustering, and problem definition precedes data collection; fixed hardcoded rules are not ML and ML models are not guaranteed to match exact threshold rules.

### What is Machine Learning? Supervised vs Unsupervised Learning - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function that applies a keyword rule to labelled reviews and counts its false positives and false negatives.

You are a QA engineer at an online electronics store. The store tags reviews with a rule: if "good" appears, the review is positive, otherwise negative. Before the team replaces this rule with an ML model, you must measure how often the rule is wrong.

2. Approach:

Write a helper that lowercases a review and returns "positive" if "good" appears in it, otherwise "negative".

Loop over every review and its actual label in the sample list.

Count a false positive when the actual label is negative but the rule says positive.

Count a false negative when the actual label is positive but the rule says negative.

Return both counts, then print them in the exact format shown below.

Use plain Python only, with no external libraries.

3. Expected Output:

Sample input (each item is a review and its actual label):

REVIEWS = [
    ("Good value for the price", "positive"),
    ("Fabulous sound quality", "positive"),
    ("Not good, it stopped working", "negative"),
    ("The strap broke in two days", "negative"),
    ("Really good packaging", "positive"),
    ("Loved it, works perfectly", "positive"),
    ("Arrived late and damaged", "negative"),
    ("Battery drains too fast", "negative"),
]

Expected output for that input:

False positives: 1
False negatives: 2

4. Starter Code:

REVIEWS = [
    ("Good value for the price", "positive"),
    ("Fabulous sound quality", "positive"),
    ("Not good, it stopped working", "negative"),
    ("The strap broke in two days", "negative"),
    ("Really good packaging", "positive"),
    ("Loved it, works perfectly", "positive"),
    ("Arrived late and damaged", "negative"),
    ("Battery drains too fast", "negative"),
]

def predict_label(review):
    # TODO: apply the "good" keyword rule and return "positive" or "negative"
    pass

def count_errors(reviews):
    # TODO: compare each prediction with the actual label
    # and return (false_positives, false_negatives)
    false_positives = 0
    false_negatives = 0
    return false_positives, false_negatives

fp, fn = count_errors(REVIEWS)
print("False positives:", fp)
print("False negatives:", fn)

Bonus (Optional):

Add "fabulous" and "loved" to the rule's positive words and re-run the count. Report how the false negatives change, and name one review a spammer-style rewording (such as a dropped letter) could still slip past.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #18 (Part 2) — Academic Session 16 - Data Preprocessing and Feature Preparation (`2026-10-24`)

### Academic Session 16 - Data Preprocessing and Feature Preparation - Objective (`objective`)

**Q1 (mcq):** A junior data analyst trains a model on a raw table full of empty cells and inconsistent formats. The predictions come out poor. During feature preparation, a senior analyst explains why data preprocessing comes first: the model can only be as good as the data it was given.
Which principle is the senior analyst describing?
- A. Rescaling rule: larger values always carry more weight
- B. Garbage in, garbage out: input quality decides output quality
- C. Imputation rule: every row with a missing value must be dropped first
- D. Tuple rule: the shape must be unpacked before any training
- **Answer:** `B` — The principle that poor or messy input data leads to poor model predictions is "garbage in, garbage out".

**Q2 (mcq):** An ML engineer is preparing features to predict whether a student passes an exam. The first two rows look like this:
student	attendance	study_hours	result
P	94	3	Pass
Q	88	2	Fail
The engineer notices that the model will unknowingly treat attendance as more important than study hours, even though nobody intended that.
Which data preprocessing problem, found during feature preparation, causes this behaviour?
- A. Missing values in the attendance and study hours columns
- B. Text categories in the result column that the model cannot read
- C. Numerical columns that sit on very different ranges of values
- D. Duplicate student records that repeat the same attendance value
- **Answer:** `C` — Numerical features on vastly different scales (e.g., 88-94 vs 2-3) cause unscaled models to give disproportionate weight to larger-magnitude columns.

**Q3 (mcq):** A product analyst has a DataFrame df of subscribers with a plan column holding values such as Basic, Pro and Premium. The analyst wants the number of subscribers in every plan in one call, instead of writing a separate count for each plan.
Which line should the analyst use?
- A. df['plan'].value_counts()
- B. (df['plan'] == 'Basic').sum()
- C. df['plan'].isnull().sum()
- D. df['plan'].duplicated().sum()
- **Answer:** `A` — Calling value_counts() on df['plan'] returns the frequency count of every unique category in a single call.

**Q4 (mcq):** A data engineer loads a DataFrame df that has 9 rows and 5 columns, then runs:
rows, cols = df.shape
print(cols)
What does this code print?
- A. 9, the row count in rows
- B. (9, 5), the full tuple from shape
- C. 45, the total number of cells
- D. 5, the column count in cols
- **Answer:** `D` — Unpacking df.shape (9, 5) into rows, cols assigns 9 to rows and 5 to cols, so print(cols) outputs 5.

**Q5 (mcq):** A data engineer has an orders DataFrame with some missing values. The engineer wants a backup version with the incomplete rows deleted, while orders itself must keep every row untouched.
Which code achieves this?
- A. orders_bak = orders then orders_bak.dropna(inplace=True)
- B. orders_bak = orders.copy() then orders_bak.dropna(inplace=True)
- C. orders.dropna(inplace=True) then orders_bak = orders
- D. orders_bak = orders.dropna() then orders.dropna(inplace=True)
- **Answer:** `B` — Using orders.copy() creates a separate DataFrame so calling dropna(inplace=True) on orders_bak leaves orders untouched.

**Q6 (nat):** An HR analyst inspects an employees DataFrame with 8 rows. The bonus column has 3 missing values, and the analyst measures missing data with:
(df.isnull().sum() / len(df) * 100).round(2)
Rounded to 2 decimal places, what percentage of the bonus column is missing?
- **Answer:** `37.5` — 3 missing values out of 8 rows equals (3 / 8) * 100 = 37.5%.

**Q7 (multi):** A backend engineer finds repeated rows in a DataFrame df and wants the duplicates removed so that df itself no longer contains them.
Which lines make the change permanent on df?
- A. df.drop_duplicates(inplace=True)
- B. df.drop_duplicates() on its own
- C. df = df.drop_duplicates()
- D. print(df.duplicated().sum())
- **Answer:** `A, C` — Either passing inplace=True or reassigning df = df.drop_duplicates() permanently updates df without duplicates.

**Q8 (multi):** A machine learning lead is reviewing a raw dataset with a junior team as part of data preprocessing and feature preparation. The team must agree on why each data problem needs fixing.
Which two statements about raw-data problems are correct?
- A. Text labels like "Pass" and "Fail" must always be deleted before training
- B. Some algorithms cannot work with missing data, so gaps must be handled
- C. A model learns from column names that attendance matters more than hours
- D. A numeric column storing the text "missing" has an incorrect data type
- **Answer:** `B, D` — Many ML algorithms fail on NaN values so gaps must be handled, and a stray string like "missing" forces a numeric column into an object/text dtype.

**Q9 (multi):** A senior data analyst has a DataFrame df with one score column and 5 rows:
row	score
0	72
1	NaN
2	58
3	84
4	NaN
As a data preprocessing step, the analyst plans to replace the two missing scores with the column mean.
Which statements about this mean imputation are correct?
- A. df['score'].mean() gives about 71.33, the value used for both gaps
- B. The mean divides 214 by the 3 present values, not by all 5 rows
- C. df.fillna(df.mean()) with no inplace permanently updates df
- D. After filling, the column may show long decimals such as 71.333333
- **Answer:** `A, B, D` — The mean divides the sum 214 by the 3 non-missing values to give 71.333333... (about 71.33), while df.fillna(df.mean()) without inplace or assignment does not mutate df.

**Q10 (multi):** A data scientist is doing feature preparation on a customer table, the last data preprocessing step before training. The tier column holds 8 values: Gold appears 5 times and Silver 3 times. The numeric columns are filled with a mean imputer:
imputer = SimpleImputer(strategy='mean')
filled_array = imputer.fit_transform(train_df)
The scientist also runs (df['tier'].value_counts(normalize=True) * 100).round(2).
Which of these claims hold for this workflow?
- A. fit_transform returns a DataFrame that keeps the original column names
- B. value_counts lists the Gold and Silver categories in a random order
- C. The share line shows Gold at 62.5 on top, with Silver at 37.5 below
- D. The fitted imputer can later fill new data with imputer.transform(...)
- **Answer:** `C, D` — value_counts(normalize=True)*100 sorts descending with Gold at 62.5 and Silver at 37.5, and a fitted SimpleImputer can later transform new data; fit_transform returns a NumPy array rather than a DataFrame.

### Data Preprocessing and Feature Preparation - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function clean_students(raw) that returns a cleaned copy of a raw student DataFrame.

You are an ML engineer building a model that predicts whether a student passes an exam. The raw table needs data preprocessing and feature preparation: it has missing values and a duplicate row. The original DataFrame must stay unchanged as a backup.

2. Approach:

Make an independent copy of raw with .copy(), so the original is never changed.

Print the percentage of missing values in each column, rounded to 2 decimal places.

Remove duplicate rows from the copy and keep the result.

Create a SimpleImputer with the mean strategy for the three numeric columns.

Fill the numeric columns with the imputer and return the cleaned copy.

Use only pandas, NumPy and scikit-learn's SimpleImputer.

3. Expected Output:

Sample input (the raw DataFrame):

  student  attendance  study_hours  prev_marks result
0       A        85.0          4.0        72.0   Pass
1       B        60.0          NaN        55.0   Fail
2       C         NaN          6.0        80.0   Pass
3       D        92.0          5.0         NaN   Pass
4       B        60.0          NaN        55.0   Fail
5       E        70.0          2.0        48.0   Fail

Expected output for that input:

student         0.00
attendance     16.67
study_hours    33.33
prev_marks     16.67
result          0.00
dtype: float64
  student  attendance  study_hours  prev_marks result
0       A       85.00         4.00       72.00   Pass
1       B       60.00         4.25       55.00   Fail
2       C       76.75         6.00       80.00   Pass
3       D       92.00         5.00       63.75   Pass
5       E       70.00         2.00       48.00   Fail
(6, 5) (5, 5)

The last line shows that raw still has 6 rows while the cleaned copy has 5.

4. Starter Code:

import pandas as pd
import numpy as np
from sklearn.impute import SimpleImputer

raw = pd.DataFrame({
    "student": ["A", "B", "C", "D", "B", "E"],
    "attendance": [85, 60, np.nan, 92, 60, 70],
    "study_hours": [4, np.nan, 6, 5, np.nan, 2],
    "prev_marks": [72, 55, 80, np.nan, 55, 48],
    "result": ["Pass", "Fail", "Pass", "Pass", "Fail", "Fail"],
})

NUM_COLS = ["attendance", "study_hours", "prev_marks"]

def clean_students(raw):
    # TODO: make an independent copy of raw
    # TODO: print the missing-value percentage per column
    # TODO: drop duplicate rows from the copy
    # TODO: fill NUM_COLS with a mean SimpleImputer
    return raw.copy()  # TODO: return your cleaned copy instead

if __name__ == "__main__":
    result = clean_students(raw)
    print(result)
    print(raw.shape, result.shape)

Bonus (Optional):

Reuse the fitted imputer on a second batch of two new students with one missing attendance value. Use imputer.transform(...) so the gap is filled with the mean learned from the first table.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #19 (Part 2) — Academic Session 17 - Linear Regression - Concepts and Hands-On (`2026-10-25`)

### Linear Regression - Concepts and Hands-On - Objective (`objective`)

**Q1 (mcq):** A junior data scientist writes the straight line equation y = mx + c on a whiteboard while explaining linear regression concepts to a product manager. The product manager points at the c term and asks what it is called.
Which description of c should the data scientist give?
- A. The slope, also called the coefficient of the input
- B. The dependent variable whose value is being predicted
- C. The bias, also called the intercept of the line
- D. The independent variable that acts as the input feature
- **Answer:** `C` — In y = mx + c, c represents the intercept (also called the bias term) of the regression line.

**Q2 (mcq):** An analytics lead at a food delivery company is sorting four proposed machine learning projects. Each one uses labeled data. The lead wants to start with a problem that is regression rather than classification.
Which project is a regression problem?
- A. Deciding whether an incoming email is spam or not spam
- B. Assigning each support ticket to one of four categories
- C. Predicting the delivery time in minutes for a food order
- D. Labelling a product review as positive, neutral or negative
- **Answer:** `C` — Predicting delivery time in minutes outputs a continuous numerical value, making it a regression problem.

**Q3 (mcq):** A tutoring startup's data analyst has already found the relationship y = 15x + 10, where x is study hours and y is exam marks. A parent asks what score to expect for a student who studies for 3 hours.
What marks does the equation predict for 3 study hours?
- A. 55 marks
- B. 45 marks
- C. 75 marks
- D. 165 marks
- **Answer:** `A` — Substituting x = 3 into y = 15x + 10 yields 15(3) + 10 = 55 marks.

**Q4 (mcq):** A machine learning intern loads a house dataset into a pandas DataFrame df and runs this code before training a model:
X = df[["sqft_area"]]
y = df["price"]
print(type(X))
print(type(y))
What types do the two print statements report?
- A. X is a Series and y is a Series
- B. X is a DataFrame and y is a DataFrame
- C. X is a Series and y is a DataFrame
- D. X is a DataFrame and y is a Series
- **Answer:** `D` — Double brackets df[["sqft_area"]] return a 2D DataFrame, whereas single brackets df["price"] return a 1D Series.

**Q5 (mcq):** A data engineer at a property portal wants to predict house price from square-foot area with scikit-learn. The training code below runs into problems at the fit step.
X = df["sqft_area"]
y = df["price"]
model = LinearRegression()
model.fit(X, y)
Which change should the engineer make?
- A. Change y to df[["price"]] so both inputs are 2D
- B. Change X to df[["sqft_area"]] so it is a 2D DataFrame
- C. Call model.predict(X, y) instead of model.fit(X, y)
- D. Pass only X to fit, since the target is learned later
- **Answer:** `B` — scikit-learn's LinearRegression.fit(X, y) expects X to be 2D, which is fixed by using df[["sqft_area"]].

**Q6 (nat):** A data scientist at an exam-prep company is checking how well one candidate line fits four students. The actual marks and the line's predicted marks are:
Student	Actual marks	Predicted marks
1	70	66
2	55	58
3	82	80
4	64	69
As a whole number, what is the sum of squared errors (SSE) for this line?
- **Answer:** `54` — The errors are 4, -3, 2, and -5, so the sum of squared errors is 16 + 9 + 4 + 25 = 54.

**Q7 (multi):** A business analyst runs df.describe() on a study-hours and marks DataFrame. The analyst then writes four notes about what the output rows mean. A senior data analyst reviews the notes before they go into a team wiki.
Which of these notes are correct?
- A. count reports the number of non-missing values per column
- B. std reports the gap between the max and min of each column
- C. The 50% row holds the median, with half of the data below it
- D. A 97 percentile means 97% of candidates scored above you
- **Answer:** `A, C` — In df.describe(), count shows non-missing values and 50% shows the median; std is standard deviation (not max minus min) and the 97th percentile means 97% scored at or below that value.

**Q8 (multi):** An energy analytics engineer plans to predict a household's electricity consumption. The inputs are temperature, square-unit area, the number of lights and the number of fans. The engineer will train a scikit-learn LinearRegression model on labeled history.
Which statements about this setup hold true?
- A. Temperature is the target and electricity use is a feature
- B. The equation needs one variable, with its own coefficient, per feature
- C. Skip the scatter plot, since a linear model suits any data
- D. After training, model.coef_ holds four values, one per feature
- **Answer:** `B, D` — Multiple linear regression assigns one coefficient per input feature, so model.coef_ contains four values after training on the four features.

**Q9 (multi):** A senior data scientist at an edtech firm compares two candidate lines on three students. Study hours are x and marks are y.
Study hours (x)	Actual marks (y)
1	40
2	52
3	61
Line P: y = 10x + 30
Line Q: y = 12x + 27
The best fit line is judged by the sum of squared errors (SSE), where each residual is actual minus predicted.
Which conclusions does the arithmetic support?
- A. Line P's sum of squared errors across the three students is 5
- B. Line P is the better fit line because its SSE is the lower one
- C. Line Q is the better fit line because its residuals add up to 0
- D. Line Q's residual of −2 at x = 3 adds the same 4 to SSE as +2 would
- **Answer:** `A, B, D` — Line P has residuals [0, 2, 1] giving SSE = 5, while Line Q has residuals [1, 1, -2] giving SSE = 6 (where (-2)^2 = 4), so Line P is the better fit due to lower SSE.

**Q10 (multi):** An ML engineer at a coaching institute trains a model with model.fit(X, y), where X holds one feature, study hours, and y holds marks. The engineer then prints the learned values:
model.coef_      -> [6.4]
model.intercept_ -> 21.2
Which statements about this trained model are correct?
- A. It predicts 53.2 marks for a new student who studied 5 hours
- B. It predicts 32.0 for 5 hours, since predict uses only the slope
- C. coef_ is an array with one value per feature, so coef_[0] is m
- D. Calling fit with X alone would have learned this same line
- **Answer:** `A, C` — For 5 hours the model predicts 6.4 * 5 + 21.2 = 53.2 marks, and coef_ stores one slope per feature so coef_[0] is m.

### Linear Regression - Concepts and Hands-On - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python program that finds which candidate line has the lowest sum of squared errors (SSE) on delivery data.

You are a data analyst at a food delivery company doing hands-on work on delivery time prediction. A teammate proposed three straight lines of the form y = mx + c. Here x is distance in km and y is delivery time in minutes. Your program must score each line and pick the best fit line.

2. Approach:

Store distance and delivery time as NumPy arrays, using the sample input below.

Write a function that computes the predicted values m * x + c for one candidate line.

Subtract predicted from actual, square each error, and add the squares to get SSE.

Compute SSE for every candidate and keep the line with the lowest SSE as the best fit.

Use the best line's m and c to predict the delivery time for a 6 km order.

Use only NumPy and plain Python. Do not use scikit-learn for this task.

3. Expected Output:

Sample input (distance in km and actual delivery time in minutes for six orders):

distance_km	delivery_min
2	18
4	27
5	30
7	39
8	44
10	52

Candidate lines as (m, c) pairs:

(4.0, 10.0)
(5.0, 3.0)
(3.5, 16.0)

Expected output for that input:

Line y = 4.0x + 10.0 -> SSE = 10.0
Line y = 5.0x + 3.0 -> SSE = 48.0
Line y = 3.5x + 16.0 -> SSE = 49.5
Best fit line: y = 4.0x + 10.0 (SSE = 10.0)
Predicted delivery time for 6 km: 34.0 minutes

4. Starter Code:

import numpy as np

# Sample input, already filled in for you.
distance_km = np.array([2, 4, 5, 7, 8, 10])
delivery_min = np.array([18, 27, 30, 39, 44, 52])
candidates = [(4.0, 10.0), (5.0, 3.0), (3.5, 16.0)]

def compute_sse(x, y, m, c):
    # TODO: predict with m * x + c, find the errors, square them, and return their sum as a float.
    return 0.0

def best_line(x, y, lines):
    # TODO: return (m, c, sse) for the line with the lowest SSE.
    return lines[0][0], lines[0][1], 0.0

if __name__ == "__main__":
    for m, c in candidates:
        print(f"Line y = {m}x + {c} -> SSE = {compute_sse(distance_km, delivery_min, m, c)}")
    m, c, sse = best_line(distance_km, delivery_min, candidates)
    print(f"Best fit line: y = {m}x + {c} (SSE = {sse})")
    print(f"Predicted delivery time for 6 km: {m * 6 + c} minutes")

Bonus (Optional):

Train a scikit-learn LinearRegression model on the same six orders, with X as a two-dimensional DataFrame. Print coef_[0] and intercept_, compute that line's SSE with your function, and compare it with the best candidate. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #20 (Part 2) — Academic Session 18 - Evaluating Regression Models (`2026-10-31`)

### Evaluating Regression Models - Objective (`objective`)

**Q1 (mcq):** A product manager is sorting a backlog of machine learning ideas. Only the ideas that are regression problems go to the regression team. Regression is supervised learning, where every row has a target, and that target is a continuous number.
Which idea should go to the regression team?
- A. Deciding if a loan is approved from credit score data
- B. Estimating a student's marks from attendance and study hours
- C. Flagging each incoming email as spam or not spam
- D. Grouping past orders from rows that carry no target label
- **Answer:** `B` — Estimating a student's marks predicts a continuous numerical target from labelled history, which is regression.

**Q2 (mcq):** A data analyst at a food delivery company is checking a model that predicts delivery time in minutes. For one order, the actual delivery time was 30 minutes and the model predicted 34 minutes. Error is computed as actual minus predicted.
What is the error for this order, and how is the case named?
- A. Error of 4, an under-prediction
- B. Error of 4, an over-prediction
- C. Error of -4, an over-prediction
- D. Error of -4, an under-prediction
- **Answer:** `C` — Error = actual - predicted = 30 - 34 = -4, and predicting 34 when actual is 30 is an over-prediction.

**Q3 (mcq):** A junior ML engineer has two Python lists, actual = [12, 18, 25] and predicted = [10, 20, 21]. The engineer wants a one-line list comprehension that returns the absolute errors [2, 2, 4].
Which line produces [2, 2, 4]?
- A. [abs(a - p) for a, p in zip(actual, predicted)]
- B. [abs(a - p) for a, p in (actual, predicted)]
- C. [abs(actual - predicted) for a, p in zip(actual, predicted)]
- D. [abs(a) - abs(p) for a, p in zip(actual, predicted)]
- **Answer:** `A` — zip(actual, predicted) pairs corresponding elements a and p so [abs(a - p) for a, p in zip(actual, predicted)] computes [2, 2, 4].

**Q4 (mcq):** A data scientist runs this NumPy snippet while evaluating a small pricing model.
import numpy as np
actual = [20, 30, 40, 50]
predicted = [22, 27, 40, 55]
absolute_errors = np.abs(np.array(actual) - np.array(predicted))
print(np.mean(absolute_errors))
What does the snippet print?
- A. 10.0
- B. -1.0
- C. 9.5
- D. 2.5
- **Answer:** `D` — The absolute errors are [2, 3, 0, 5], whose mean is (2 + 3 + 0 + 5) / 4 = 2.5.

**Q5 (mcq):** A data engineer receives actual and predicted values as two plain Python lists. The engineer writes actual - predicted to get the errors before computing MAE. Python stops with an unsupported operand type error.
Which fix makes the subtraction work as a vectorised operation?
- A. Wrap the subtraction in abs() so the sign is dropped first
- B. Convert both lists to NumPy arrays with np.array() first
- C. Typecast both inputs with list() before subtracting them
- D. Pass both lists to zip() and subtract the two zip objects
- **Answer:** `B` — Converting Python lists to NumPy arrays with np.array() enables element-wise vectorised subtraction.

**Q6 (nat):** A retail analyst is testing a model that forecasts daily units sold. Over four days the results are:
Day	Actual units	Predicted units
1	10	12
2	20	17
3	30	30
4	40	44
Rounded to 2 decimal places, what is the MSE (mean squared error) of this model?
- **Answer:** `7.25` — The errors are [-2, 3, 0, -4] and squared errors are [4, 9, 0, 16], giving MSE = 29 / 4 = 7.25.

**Q7 (multi):** An ML engineer is reviewing a teammate's notes on mean absolute error (MAE) before a model review. The notes contain four statements.
Which two statements about MAE are correct?
- A. MAE is one value for the whole dataset, so it is not stored as a DataFrame column
- B. A higher MAE signals a better model, because it explains more variation in the target
- C. mean_absolute_error from sklearn.metrics returns the same MAE and is the preferred option
- D. MAE averages the signed errors, so over- and under-predictions cancel each other out
- **Answer:** `A, C` — MAE summarizes model error as a single scalar for the dataset and matches sklearn.metrics.mean_absolute_error; lower MAE is better and it averages absolute (not signed) errors.

**Q8 (multi):** A senior data analyst evaluates two models on the same target with r2_score. Model 1 scores an R² of 0.9. Model 2 scores an R² of -0.3. R² is computed as 1 - (SS_res / SS_total).
Which statements about these two R² results hold true?
- A. An R² of -0.3 is impossible, so the second evaluation must contain a coding bug
- B. An R² of 0.9 means the first model explains 90% of the variation in the target
- C. A lower R² is better, so the second model should be chosen over the first one
- D. A negative R² means SS_res is larger than SS_total for the second model
- **Answer:** `B, D` — An R² of 0.9 means 90% of target variance is explained, while a negative R² occurs legitimately when SS_res exceeds SS_total (worse than a mean baseline).

**Q9 (multi):** A pricing team compares two regression models on four products. All other conditions are equal.
Product	Actual	Model 1	Model 2
P1	100	104	90
P2	120	118	130
P3	140	141	150
P4	160	155	150
Which conclusions follow from these predictions?
- A. Model 1 has an MAE of 3.0, while model 2 has an MAE of 10.0
- B. The absolute difference between the two models' MAE values is 7.0
- C. Model 1 has the higher R², so it explains more of the target's variation
- D. Model 2's MSE equals 10.0, the same as its MAE, since every error is 10
- **Answer:** `A, B, C` — Model 1 has MAE 3.0 and R² 0.977, whereas Model 2 has MAE 10.0, R² 0.8, and MSE 100.0 (not 10.0), making the MAE difference 7.0.

**Q10 (multi):** A backend engineer adds an evaluation step to a service and runs this code.
actual = [15, 25, 35]
predicted = [18, 22, 35]
pairs = zip(actual, predicted)
print(pairs)
signed = [a - p for a, p in zip(actual, predicted)]
squared = [(a - p) ** 2 for a, p in zip(actual, predicted)]
print(signed, sum(squared) / len(squared))
Which statements about this code and its output are correct?
- A. print(pairs) shows the list of pairs [(15, 18), (25, 22), (35, 35)]
- B. The first row is an under-prediction, since its signed error is -3
- C. The second print shows an MSE of 6.0, the mean of squared errors 9, 9, 0
- D. The second row's error of 3 is an under-prediction, as it predicted below actual
- **Answer:** `C, D` — The MSE is (9 + 9 + 0) / 3 = 6.0 and row 2's error of 25 - 22 = 3 is an under-prediction; print(pairs) prints a zip object rather than a list and row 1 (-3) is an over-prediction.

### Evaluating Regression Models - Subjective (`subjective`)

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


## Diary #21 (Part 2) — Academic Session 19 - Logistic Regression for Classification (`2026-11-01`)

### Logistic Regression for Classification - Objective (`objective`)

**Q1 (mcq):** A senior data analyst is comparing two regression models that predict delivery cost. Model X reports an MAE of 3.2 and an R² of 0.71. Model Y reports an MAE of 4.1 and an R² of 0.64. Before picking a winner, the analyst needs to be sure which direction counts as "better" for each metric.
Which reading of the two metrics is correct?
- A. Both MAE and R² are error metrics, so a lower value is better for each
- B. MAE is an error where lower is better, and R² is a score where higher is better
- C. MAE is a score where higher is better, and R² is an error where lower is better
- D. Both MAE and R² are score metrics, so a higher value is better for each one
- **Answer:** `B` — MAE is an error metric where lower is better, whereas R² is a goodness-of-fit score where higher is better.

**Q2 (mcq):** A product manager at a payments company is reviewing four modelling ideas from the analytics team. The manager wants to fund only the idea that is a classification problem, because the team has just set up a classification toolkit.
Which idea is a classification problem?
- A. Predicting tomorrow's temperature for a delivery city
- B. Predicting a customer's monthly spend in rupees next month
- C. Predicting an employee's salary from years of experience
- D. Predicting whether a card transaction is fraudulent or not
- **Answer:** `D` — Predicting whether a transaction is fraudulent or not assigns rows to discrete categories, making it a classification problem.

**Q3 (mcq):** An ML engineer at an agritech startup is building a model that looks at a photo's extracted features and predicts the fruit. The possible outcomes are banana, strawberry, orange and mango, and no other restriction is given.
What kind of problem is the engineer solving?
- A. Multi-class classification, because there are four outcome classes
- B. Binary classification, since each fruit is either present or absent
- C. Regression, because each fruit can be encoded as a number from 0 to 3
- D. One-class classification, as every row describes only a single fruit
- **Answer:** `A` — Because there are four mutually exclusive fruit categories, this is a multi-class classification problem.

**Q4 (mcq):** A junior data scientist writes the sigmoid function in NumPy and tests it on a single value before using it on arrays.
import numpy as np
def sigmoid(x):
    return 1 / (1 + np.exp(-x))
print(sigmoid(0))
What does this code print, and why?
- A. It prints 0.0, because e raised to the power 0 is zero
- B. It prints 1.0, as the sigmoid output peaks at exactly x = 0
- C. It prints 0.5, because 1 divided by (1 + 1) gives one half
- D. It prints 2.718, as e raised to the power 0 is Euler's number
- **Answer:** `C` — At x = 0, np.exp(0) equals 1, so sigmoid(0) = 1 / (1 + 1) = 0.5.

**Q5 (mcq):** A backend engineer is preparing a pandas DataFrame df with two columns, study hours and result, for a scikit-learn LogisticRegression model. The engineer needs the feature matrix X in the form scikit-learn expects.
Which line should the engineer write for X?
- A. X = df["study hours"], because single brackets return a DataFrame
- B. X = df[["study hours"]], because double brackets return a DataFrame
- C. X = df[["study hours"]], because double brackets return a Series
- D. X = df["study hours"], because scikit-learn expects a Series for X
- **Answer:** `B` — Double brackets df[["study hours"]] return a 2D DataFrame as required for X by scikit-learn estimators.

**Q6 (nat):** A data analyst is checking a regression model before moving the team to classification work. The model made four predictions:
Row	Actual	Predicted
1	6	5
2	8	11
3	4	4
4	10	7
Error is actual minus predicted, and mean squared error (MSE) is the mean of the squared errors.
Rounded to 2 decimal places, what is the MSE of these predictions?
- **Answer:** `4.75` — The errors are [1, -3, 0, 3] and squared errors are [1, 9, 0, 9], yielding MSE = 19 / 4 = 4.75.

**Q7 (multi):** A data scientist plots the sigmoid function, σ(x) = 1 / (1 + e^(−x)), over inputs from −10 to 10 and presents the curve to a product team that will use its outputs as probabilities.
Which statements about the sigmoid function are correct?
- A. Its output is always greater than 0 and less than 1, for any input x
- B. A negative input such as x = −4 returns a negative output value
- C. The curve is symmetric about x = 0, where the output equals 0.5
- D. A very large positive input can push the output above 1, e.g. 1.05
- **Answer:** `A, C` — The sigmoid function strictly maps all real inputs into (0, 1) and is symmetric around (0, 0.5).

**Q8 (multi):** An ML engineer has a DataFrame whose df.shape is (40, 2). After separating X and y, the engineer runs:
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=7
)
Which statements correctly describe this split?
- A. The training set holds 8 rows and the test set holds 32 rows
- B. The test set holds 8 rows and the training set holds 32 rows
- C. Each rerun of the script yields a different random split of rows
- D. Fixing random_state lets the same split be regenerated every run
- **Answer:** `B, D` — With 40 rows and test_size=0.2, 8 rows go to the test set and 32 to training, and setting random_state=7 makes the split reproducible across runs.

**Q9 (multi):** A lead data scientist at a lending company lists four modelling tasks with the values each target can take:
Task	Target values
Churn	stays, leaves
Ticket priority	low, medium, high
Delivery time (minutes)	12.5, 30.0, 47.25, …
Loan status	approved, rejected
Which conclusions about these tasks are correct?
- A. Churn is binary classification, since its target has two classes
- B. Loan status is binary classification, with two possible outcomes
- C. Ticket priority becomes binary once it is encoded as 0, 1 and 2
- D. Delivery time is regression, since its target is a continuous value
- **Answer:** `A, B, D` — Churn and loan status have two classes (binary classification) and delivery time is continuous (regression), whereas ticket priority has three classes (multi-class) even after integer encoding.

**Q10 (multi):** A fraud analytics manager compares two models on the same three transactions. One is linear regression and one is logistic regression, and both were trained on a target encoded as fraud = 1 and not fraud = 0.
Transaction	Linear regression output	Logistic regression output
T1	−0.4	0.12
T2	0.62	0.62
T3	1.35	0.91
Which statements does this comparison support?
- A. The linear outputs −0.4 and 1.35 are valid probabilities of fraud
- B. The logistic output 0.91 for T3 means a 9% probability of fraud
- C. The linear outputs −0.4 and 1.35 show why it is unfit for this task
- D. The logistic output 0.62 for T2 means a 62% probability of fraud
- **Answer:** `C, D` — Linear regression outputs outside [0, 1] (-0.4 and 1.35) show it is unsuitable for probability estimation, while logistic regression's 0.62 for T2 indicates a 62% probability of fraud.

### Logistic Regression for Classification - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python script that trains a logistic regression model on study hours and predicts pass or fail for the test rows.

You are a data scientist at an online tutoring company. Advisers want to flag students likely to fail, using only their weekly study hours. The result column is already encoded as fail = 0 and pass = 1.

2. Approach:

Load the sample data into a pandas DataFrame and print its shape.

Put study hours in X as a DataFrame and result in y as a Series.

Split the data with 25% as the test set and random_state=42.

Create a LogisticRegression model and train it on the training data.

Predict a class for every test row.

Print the training and test row counts, the test features and the predictions.

3. Expected Output:

Sample input (12 students):

data = {
    "study hours": [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5],
    "result":      [0,   0,   0,   0,   0,   1,   0,   1,   1,   1,   1,   1],
}

Expected output for that input:

(12, 2)
Training rows: 9 | Test rows: 3
    study hours
10          6.0
9           5.5
0           1.0
[1 1 0]

4. Starter Code:

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression

data = {
    "study hours": [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0, 5.5, 6.0, 6.5],
    "result":      [0,   0,   0,   0,   0,   1,   0,   1,   1,   1,   1,   1],
}

df = pd.DataFrame(data)
print(df.shape)

# TODO: separate the feature X and the target y

# TODO: split into X_train, X_test, y_train, y_test (25% test, random_state=42)

# TODO: create the LogisticRegression model and fit it on the training data

# TODO: predict the class of every test row and store it in predictions

# print("Training rows:", len(X_train), "| Test rows:", len(X_test))
# print(X_test)
# print(predictions)

Bonus (Optional):

Write a sigmoid function with NumPy and print its value for inputs -2, 0 and 2, rounded to 3 decimal places. Check that every value lies between 0 and 1 and that the middle one is 0.5. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #22 (Part 2) — Revisiting: Introduction to Autonomous Vehicles (`2026-11-06`)

### Revisiting: Introduction to Autonomous Vehicles - Objective (`objective`)

**Q1 (multi):** A perception engineer who works on autonomous vehicles is checking a test log from a warehouse robot. Take pi as 3.14.
Source	Logged values
LIDAR	pulse return time = 40 nanoseconds, c = 3 x 10^8 m/s
Stereo depth camera	f = 4 mm, B = 100 mm, d = 0.2 mm
Wheel encoder	r = 10 cm, 2000 counts per revolution, 5000 ticks counted
Which conclusions hold up when the numbers are worked out?
- A. The LIDAR reading places the obstacle 6 m away, inside a typical 12 m range
- B. The stereo reading places the pallet 2 m away, using focal length and baseline
- C. If disparity doubles to 0.4 mm, the computed distance doubles to 4 m as well
- D. The 5000 ticks show that the robot's wheel has travelled about 1.57 m so far
- **Answer:** `A, B, D` — LIDAR distance is (3e8 * 40e-9)/2 = 6 m, stereo depth is (4 * 100)/0.2 = 2000 mm = 2 m (halving to 1 m if disparity doubles), and wheel travel is (5000/2000) * 2 * 3.14 * 0.1 = 1.57 m.

**Q2 (mcq):** An operations lead at a factory watches a robot travel along a fixed line on the floor. A worker leaves a pallet on that line, and the robot collides with it because it cannot decide to pass around it.
How should the operations lead classify this robot's movement?
- A. Programmed movement, since it follows a path set in advance
- B. Semi-autonomous movement, since a human is driving it here
- C. Intelligent movement, since it senses the pallet in its way
- D. Autonomous movement, since no joystick is guiding the robot
- **Answer:** `A` — Following a fixed floor line without sensing or deciding around obstacles is programmed movement.

**Q3 (multi):** A navigation engineer is bringing a mobile robot into an unmapped warehouse. The robot carries a 2D LIDAR and wheel encoders, and the team is settling how its mapping will work.
Which two mapping claims should the team accept?
- A. The LIDAR alone can build the map, since its scans show everything beyond the robot
- B. Once a map exists, the robot localizes by fitting its current view onto the map
- C. An occupancy grid records only the robot's own path and leaves the walls unmarked
- D. The 2D SLAM map from this setup holds only the obstacles at the LIDAR's height
- **Answer:** `B, D` — A 2D SLAM map captures obstacles only in the LIDAR's horizontal scan plane, and once mapped the robot localizes by matching current scans to that map (while odometry is also needed alongside LIDAR).

**Q4 (nat):** A QA engineer is testing the close-range safety ring on a delivery robot. An ultrasonic sensor sends a burst of sound at 343 m/s, and the echo from a nearby trolley returns after 20 milliseconds.
Rounded to 2 decimal places, what is the distance to the trolley in meters?
- **Answer:** `3.43` — Round-trip time is 0.020 s at 343 m/s, so one-way distance is (343 * 0.020) / 2 = 3.43 m.

**Q5 (mcq):** A robotics engineer is checking a differential drive robot. The controller sends these velocity commands: left wheel 0.4 m/s and right wheel 0.7 m/s.
Which way will the robot move?
- A. Straight ahead, because both wheels are still moving forward
- B. To the right, because the right wheel is the faster of the two
- C. Backward, because unequal wheel speeds reverse the direction
- D. To the left, because the right wheel is faster than the left
- **Answer:** `D` — When the right wheel moves faster (0.7 m/s) than the left wheel (0.4 m/s), a differential-drive robot curves to the left.

**Q6 (mcq):** A product manager is writing an introduction to autonomous robots and vehicles for new hires. The glossary needs the most precise definition of a robot, one that also holds for a car with no driver or a ball-shaped machine with no arms or legs.
Which definition should the product manager use?
- A. A programmable machine that performs its given tasks automatically
- B. A machine with two arms and two legs that can act on its own
- C. A machine that can sense, compute and act on the physical world
- D. An AI model that can see, speak and reason about any question
- **Answer:** `C` — The standard general definition of a robot across all form factors is a machine that can sense, compute, and act on the physical world.

**Q7 (multi):** A startup founder is reviewing a design note for a cafe delivery robot before the first version is built. The note contains four statements from the team.
Which statements reflect sound robot design thinking?
- A. Motion should be predictable, smooth and intentional, so people feel comfortable near it
- B. A robot that wanders randomly and finally reaches the table has made an intelligent decision
- C. An under-actuated design does the same work as a fully actuated one with fewer resources
- D. A robot with motors, a battery and a controller is autonomous once it can reach the table
- **Answer:** `A, C` — Human-friendly robots should move smoothly and intentionally, and under-actuated designs accomplish the task using fewer actuators/resources than fully actuated ones.

**Q8 (mcq):** A hardware engineer at a maker of autonomous vehicles reviews a small test robot with a 2D LIDAR mounted 40 cm above the floor and a front depth camera angled upward to detect people. Test runs show that it misses low objects such as a shoe. A teammate proposes a second, downward-facing depth camera costing 60,000 rupees.
What should the engineer do instead?
- A. Move the 2D LIDAR down to the floor, below the robot's chassis
- B. Add a rear depth camera so low objects are seen during reverse
- C. Add cheap ultrasonic sensors to detect what falls below both
- D. Add a 9-axis IMU at the center to sense low objects by itself
- **Answer:** `C` — Inexpensive ultrasonic sensors mounted low cover the blind spot below the 40 cm LIDAR and upward-angled camera without an expensive extra depth camera.

**Q9 (mcq):** A junior robotics developer is building a virtual robot in a browser-based simulation lab, one component at a time. So far the robot has a chassis, wheels, drive motors, a 24-volt battery, a controller and a 2D LIDAR. It has no wheel encoders.
Which statement about this build is accurate?
- A. The SLAM map builds fully, because a LIDAR alone can produce a full map
- B. The SLAM map stays locked, as the robot cannot tell how far it moves
- C. The SLAM map builds in 3D, because the sensor view now shows every wall
- D. The Go to Goal command charts a path at once, with no map being needed
- **Answer:** `B` — Without wheel encoders to measure how far the robot has moved (odometry), SLAM cannot track pose updates and the map stays locked.

**Q10 (multi):** A field service engineer who supports autonomous vehicles is reviewing incident logs from a robot that uses a 2D LIDAR, a stereo depth camera, side ultrasonic sensors and a 9-axis IMU.
Incident	Location	Log observation
1	Mirror-clad corridor	LIDAR gets no proper return from a mirror panel
2	Plain white wall	Stereo depth readings are unreliable
3	Aisle of steel racks	IMU magnetometer readings are disturbed
4	Narrow aisle	An ultrasonic sensor reports a wall that does not exist
Which diagnoses of these incidents are correct?
- A. Incident 1 is expected, since a mirror reflects LIDAR light away from the detector
- B. Incident 2 is best fixed with a rear depth camera, which adds the missing disparity
- C. Incident 3 is expected, since steel disturbs a magnetometer, so keep the unit away
- D. Incident 4 is fixed by using twenty ultrasonic sensors alone, which can map the site
- **Answer:** `A, C` — Mirrors specularly reflect LIDAR beams away from the receiver, and steel racks distort an IMU magnetometer's magnetic readings.

### Revisiting: Introduction to Autonomous Vehicles - Subjective (`subjective`)

1. Problem Statement:

Your task: Draft a version-one sensor plan for a hotel delivery robot that stays within a 45,000-rupee sensor budget.

You are a systems engineer at a hospitality robotics startup. The robot must carry orders from the kitchen to guest rooms with no human driving it. Your plan decides what to buy, where to mount it and how the robot will navigate.

2. Approach:

Read each site risk in the brief and note which sensor can handle it.

Choose items from the supplier quote and keep the total at or under 45,000 rupees.

Give each chosen item a mount position and one clear job.

Name two items you are leaving out, with one reason for each.

Pick a pre-built map or an on-the-fly map, and name the one parameter the robot should minimize.

Write one line explaining why the robot needs sensor fusion instead of one best sensor.

3. Expected Output:

Site brief:

Glass doors stand at the lobby entrance.

Guests walk through the corridors unpredictably.

Shoes are sometimes left on the floor outside room doors.

Steel luggage racks line the service corridor.

The service corridor is dim at night.

The onboard computer is modest, and the floor layout rarely changes.

Staff can drive the robot around each floor once before launch.

The battery must last a full shift.

Supplier quote:

Item	Price in rupees
2D LIDAR	10,000
3D LIDAR	80,000
Depth camera	30,000
Ultrasonic sensor	50 each
6-axis IMU	1,500
9-axis IMU	2,000
Wheel motors with encoders	3,000

Expected output for that input: a plan in plain lines and bullets, with one labelled entry per chosen item. One entry looks like this:

2D LIDAR
- Mount: on top of the robot, for a clear 360-degree view
- Job: detect walls and obstacles at its own height, and feed SLAM
- Cost: 10,000 rupees

4. Starter Code:

Use this structure for your answer:

Budget: 45,000 rupees


## Diary #23 (Part 2) — Academic Session 20 - Decision Trees - How They Work and When to Use Them (`2026-11-07`)

### Decision Trees - How They Work and When to Use Them - Objective (`objective`)

**Q1 (mcq):** A machine learning engineer receives four supervised learning requests from different teams. Three of them need a decision tree classifier, which predicts a category. Only one needs a decision tree regressor, which predicts a number.
Which request needs a decision tree regressor?
- A. Predict whether an email is spam or not spam
- B. Predict whether a patient's fever is high or low
- C. Predict the monthly sales figure for each store
- D. Predict pass or fail for each student in a class
- **Answer:** `C` — Predicting monthly sales figures produces a continuous numeric output, which requires a decision tree regressor rather than a classifier.

**Q2 (mcq):** A junior ML engineer has split the placement data with train_test_split and trained a model with model.fit(X_train, y_train). The next step is to generate predictions on the held-out rows so they can be compared with the true labels later.
Which line should the engineer write to generate those predictions?
- A. `y_pred = model.predict(X_test, y_test)`
- B. `y_pred = model.predict(X_test)`
- C. `y_pred = model.predict(y_test)`
- D. `y_pred = model.fit(X_test, y_test)`
- **Answer:** `B` — In scikit-learn, predictions on held-out features are generated by passing only X_test to model.predict(X_test).

**Q3 (multi):** A data science lead reviews a set of claims that junior analysts wrote about how decision trees choose splits. The lead wants to keep only the claims that describe how trees really work.
Which claims should the lead accept?
- A. Information gain is parent entropy minus weighted child entropy
- B. A binary target can always be separated fully with one split
- C. For study hours, a tree tests thresholds like ≤ 2.5 and ≤ 3.5
- D. A good question leaves the number of possible outcomes the same
- **Answer:** `A, C` — Information gain equals parent entropy minus weighted child entropy, and decision trees evaluate numeric features like study hours at midpoint thresholds such as <= 2.5 and <= 3.5.

**Q4 (mcq):** A data scientist inspects one node of a placement tree. The node holds 6 students, and all 6 were placed. No student in the node was left unplaced. The Gini impurity formula is Gini = 1 - Σ (p_i)^2, where p_i is the proportion of the group in class i.
What is the Gini impurity of this node, and why?
- A. 0, because every sample in the node is one class
- B. 1, because the placed proportion equals exactly 1
- C. 0.5, because the target column has two classes
- D. 0.75, because 1 minus 0.5 squared gives 0.75
- **Answer:** `A` — All 6 students belong to a single class (p=1), so Gini = 1 - 1^2 = 0 (pure node).

**Q5 (multi):** A retention analyst has 12 customers labelled churned (yes) or stayed (no): 7 yes and 5 no. The tree compares two candidate thresholds on monthly visits.
Split	Left group	Right group
S1: visits ≤ 2.5	4 customers: 4 no, 0 yes	8 customers: 1 no, 7 yes
S2: visits ≤ 4.5	6 customers: 5 no, 1 yes	6 customers: 0 no, 6 yes
Use Gini = 1 - Σ (p_i)^2 and Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R.
Which conclusions follow from these numbers?
- A. S1 is the better split, since its left group has a Gini of 0
- B. S2 has the lower weighted Gini, so the tree should choose S2
- C. The right group of S2, with 6 yes and 0 no, has a Gini of 0
- D. The right group of S1 has a Gini impurity of about 0.22
- **Answer:** `B, C, D` — S1 right Gini is 1 - (1/8)^2 - (7/8)^2 = 0.21875 (~0.22) with weighted Gini 0.1458, whereas S2 has right Gini 0 (6 yes, 0 no) and a lower weighted Gini of 0.1389.

**Q6 (mcq):** A credit-risk analyst sketches a decision tree for loan approval on a whiteboard. Every node in the sketch is a question, and the junior analysts keep mixing up the node names. One of them points at a node at the very bottom of a path that has no children and stops the decision process there.
Which description fits the node the junior analyst is pointing at?
- A. The top node, where the data is first divided
- B. A node with no children that ends in a conclusion
- C. An internal node that sits below the root question
- D. A possible outcome of the question asked at a node
- **Answer:** `B` — A bottom node with no children that terminates a decision path in a conclusion is a leaf node.

**Q7 (mcq):** A biology-app developer builds a small tree that sorts animals into exactly three classes: fish, bird or mammal. The tree only needs to tell apart the classes present in its data. It works like this:
1. Does it live primarily in water?  Yes -> fish
2. If no: does it have feathers?     Yes -> bird, No -> mammal
A new animal arrives. It does not live primarily in water, and it has no feathers.
What class does the tree output for this animal?
- A. Fish, since the first question decides the class
- B. Bird, since the second question was then asked
- C. No class, since a third question is still needed
- D. Mammal, since both questions were answered no
- **Answer:** `D` — Answering No to living primarily in water goes to the feather check, and answering No to feathers outputs Mammal.

**Q8 (nat):** A credit-risk analyst tests one candidate split on 10 loan applications. The split sends 4 applications to the left group and 6 to the right group.
Group	Applications	Approved	Rejected
Left	4	0	4
Right	6	4	2
The analyst uses Gini = 1 - Σ (p_i)^2 for each group and Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R for the whole split.
Rounded to 2 decimal places, what is the weighted Gini of this split?
- **Answer:** `0.27` — Gini_L = 0 and Gini_R = 1 - (4/6)^2 - (2/6)^2 = 4/9, giving weighted Gini (4/10)*0 + (6/10)*(4/9) = 4/15 = 0.2667, which rounds to 0.27.

**Q9 (multi):** A data analyst at a sports club builds a tree to decide whether to play badminton outdoors. The tree looks like this:
Weather
├── Sunny  -> Humidity
│            ├── High   -> No
│            └── Normal -> Yes
├── Cloudy -> Yes
└── Rainy  -> Wind
             ├── Strong -> No
             └── Weak   -> Yes
Which statements about this tree are correct?
- A. Weather is a decision node, because it is internal
- B. Humidity and Wind are both decision nodes in the tree
- C. Sunny, Cloudy and Rainy are all leaf nodes of the tree
- D. The Cloudy path reaches a leaf after a single question
- **Answer:** `B, D` — Weather is the root node while Humidity and Wind are internal decision nodes below it, and the Cloudy branch leads directly to a leaf (Yes) after one question.

**Q10 (multi):** A senior ML engineer reviews a teammate's placement model. The DataFrame df has a placement target column.
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
X = df.drop('placement', axis=1)
y = df['placement']
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=7)
model = DecisionTreeClassifier(criterion='gini', max_depth=2, random_state=7)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
Which statements about this code hold true?
- A. `criterion='gini'` scores each candidate split by Gini impurity
- B. `max_depth=2` allows up to 4 decisions from the root to a leaf
- C. `random_state=7` is a bug, since only 42 gives reproducible runs
- D. `X` keeps every column except `placement`, which becomes `y`
- **Answer:** `A, D` — criterion='gini' evaluates splits using Gini impurity, and X = df.drop('placement', axis=1) keeps all feature columns while y stores placement.

### Decision Trees - How They Work and When to Use Them - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python program that finds the best study-hours threshold for a decision tree split using weighted Gini.

You are a junior ML engineer at a placement-training company. Your lead wants you to check by hand how a tree picks its first split. The tree should pick the threshold whose two groups are cleanest, meaning the lowest weighted Gini.

2. Approach:

Write gini(labels): count each class, turn the counts into proportions, and return 1 minus the sum of squared proportions.

Return 0 for an empty group, so a split with nothing on one side does not crash.

Write gini_split: put a label in the left group when its hours are at most the threshold, otherwise in the right group.

Weight each group's Gini by its share of all samples, then add the two weighted values.

In best_threshold, print each threshold's weighted Gini to 3 decimal places, in the format shown below.

Return the threshold with the lowest weighted Gini. Use plain Python only, with no external libraries.

3. Expected Output:

Sample input (10 students, already filled in the Starter Code):

Student	Hours studied	Placed
1	1	no
2	2	no
3	2	no
4	3	yes
5	4	no
6	5	yes
7	5	yes
8	6	yes
9	7	yes
10	8	yes

Candidate thresholds: 1.5, 2.5, 3.5, 4.5 and 5.5.

Formulas to use:

Gini       = 1 - Σ (p_i)^2
Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R

Expected output for that input:

hours <= 1.5 -> weighted Gini 0.400
hours <= 2.5 -> weighted Gini 0.171
hours <= 3.5 -> weighted Gini 0.317
hours <= 4.5 -> weighted Gini 0.160
hours <= 5.5 -> weighted Gini 0.343
Best split: hours <= 4.5

4. Starter Code:

HOURS = [1, 2, 2, 3, 4, 5, 5, 6, 7, 8]
PLACED = ["no", "no", "no", "yes", "no", "yes", "yes", "yes", "yes", "yes"]
THRESHOLDS = [1.5, 2.5, 3.5, 4.5, 5.5]

def gini(labels):
    # TODO: return 1 minus the sum of squared class proportions (0 for an empty list)
    pass

def gini_split(hours, labels, threshold):
    # TODO: build the left group (hours <= threshold) and the right group,
    # then return the size-weighted Gini of the two groups
    pass

def best_threshold(hours, labels, thresholds):
    # TODO: print one line per threshold, then return the threshold
    # with the lowest weighted Gini
    pass

if __name__ == "__main__":
    best = best_threshold(HOURS, PLACED, THRESHOLDS)
    print(f"Best split: hours <= {best}")

Bonus (Optional):

Instead of a fixed list, build the candidate thresholds yourself as the midpoints between each pair of neighbouring distinct hour values after sorting. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #24 (Part 2) — Revisiting Masterclass: Sensors and Activation (`2026-11-13`)

### Revisiting Masterclass: Sensors and Activation - Objective (`objective`)

**Q1 (mcq):** A robotics hardware engineer is designing a gripper hand for an autonomous mobile robot. A hand with full human dexterity would need 27 motors. The engineer instead uses only three motors and moves the remaining joints through tendons and pulleys.
Which kind of design has the engineer chosen?
- A. A fully actuated design
- B. An under-actuated design
- C. An open-loop control design
- D. A differential drive design
- **Answer:** `B` — Using only 3 motors to actuate 27 degrees of freedom via tendons and pulleys is an under-actuated design.

**Q2 (mcq):** A firmware engineer is reading the three Hall sensors (H1, H2, H3) of a three-phase BLDC motor. Each bit of the signal (H1 H2 H3) reads 1 when the rotor is over or next to that sensor. Over H1 only gives 100, and between H1 and H2 gives 110. The engineer now reads the signal 011.
Where is the rotor at this moment?
- A. The rotor is over Hall sensor H1 only
- B. The rotor sits between sensors H1 and H2
- C. The rotor is over Hall sensor H3 only
- D. The rotor sits between sensors H2 and H3
- **Answer:** `D` — In (H1 H2 H3), 011 indicates Hall sensors H2 and H3 are active, meaning the rotor is between H2 and H3.

**Q3 (mcq):** A warehouse robotics engineer has a robot with a depth camera. The team needs a map that includes the third dimension, such as shelf edges above and below a 2D LiDAR's scan height. The engineer wants an existing SLAM algorithm imported into ROS rather than one coded by hand.
Which algorithm should the engineer pick?
- A. RTAB-Map, which outputs a 3D point cloud
- B. SLAM Toolbox, which uses a 2D LiDAR
- C. Cartographer, which outputs a 2D grid
- D. Nav2, which publishes command velocity
- **Answer:** `A` — RTAB-Map uses depth cameras in ROS to build 3D point cloud maps rather than 2D-only LiDAR grids.

**Q4 (mcq):** A robotics software engineer is watching an autonomous Nav2 robot whose velocity smoother is active. The robot is moving at 12 cm/s, and the controller now asks for 16 cm/s.
How does the velocity change as the robot speeds up?
- A. It jumps from 12 cm/s straight to 16 cm/s
- B. It rises 12, 20, then settles at 16 cm/s
- C. It steps through 13, 14 and 15 to 16 cm/s
- D. It drops to 0 cm/s, then starts at 16 cm/s
- **Answer:** `C` — A velocity smoother ramps speed incrementally (13, 14, 15, 16 cm/s) instead of applying abrupt jumps or overshoot.

**Q5 (mcq):** A product engineer is choosing drive motors for a small indoor restaurant robot. The chassis is tight and must leave room for batteries. Indoor floors rarely damage tires, and the team wants the most hassle-free build with motion feedback included.
Which motor option should the engineer choose?
- A. Stepper motors with tires attached to each
- B. Hub motors with built-in Hall sensors
- C. BLDC motors with optical encoders and tires
- D. Brushed DC motors driven by an L293D IC
- **Answer:** `B` — Hub motors with built-in Hall sensors integrate the motor into the wheel to save chassis space for batteries and provide motion feedback with minimal assembly.

**Q6 (nat):** A firmware engineer is checking odometry on a delivery robot. The wheel encoder gives 12 counts per revolution. During one test run it records 84 counts. The wheel radius is 0.08 m. Use π = 3.14159.
Rounded to 2 decimal places, how far did the wheel travel in meters?
- **Answer:** `3.52` — The wheel completed 84/12 = 7 revolutions, travelling 7 * 2 * 3.14159 * 0.08 = 3.5186 m, which rounds to 3.52 m.

**Q7 (multi):** A junior electronics engineer is wiring the drive system of an autonomous mobile robot. A microcontroller sends speed commands, a motor controller sits in between, and the robot uses BLDC and hub motors.
Which two statements about this motor control setup are correct?
- A. PWM sends the DC signal as pulses whose width sets motor speed
- B. A microcontroller can drive the motor directly, as both use 5 V
- C. A 15:1 gearbox reduces the BLDC motor's output speed 15 times
- D. A hub motor can add a gearbox to raise its fixed torque further
- **Answer:** `A, C` — PWM controls average DC voltage/motor speed via pulse width, and a 15:1 gearbox reduces BLDC output speed by a factor of 15 (requiring a motor controller rather than direct microcontroller drive).

**Q8 (multi):** A field robotics engineer tests a robot in open-loop mode. It carries a 40 kg load and is commanded to move 200 cm. Under the load, the wheel actually covers only 70 cm. The engineer plans to add an encoder.
Which statements about this situation are correct?
- A. The open-loop driver notices the shortfall and resends the command
- B. An encoder report lets the controller command the remaining 130 cm
- C. Widening the PWM pulses alone guarantees the full 200 cm is covered
- D. Odometry, measuring how far the robot moved, needs this feedback
- **Answer:** `B, D` — An encoder provides odometry feedback on actual distance travelled so the controller detects the 70 cm vs 200 cm shortfall and can command the remaining 130 cm.

**Q9 (multi):** A robotics integration engineer is reviewing a SLAM setup in ROS for an autonomous robot in a hotel hall about 25 m across. The robot's 2D LiDAR has a maximum range of 12 m. Two support pillars sit 15 cm from the LiDAR. A teammate proposes these values:
File	Parameter	Proposed value
slam_mapping.yaml	Resolution	0.1
slam_mapping.yaml	Maximum laser range	12 m
slam_mapping.yaml	Minimum laser range	20 cm
slam_toolbox.yaml (navigation)	Loop closing	true
Which statements about this proposal are correct?
- A. A resolution of 0.1 means each map cell covers 10 cm
- B. A 20 cm minimum range makes the 15 cm pillars show up as walls
- C. Loop closing should stay true in the navigation file as well
- D. A 12 m maximum range uses the LiDAR's full reach for the big hall
- **Answer:** `A, C, D` — A 0.1 resolution corresponds to 10 cm cells, a 12 m max range leverages the LiDAR's full reach in a 25 m hall, and loop closing stays true in slam_toolbox.yaml for navigation (while 20 cm min range ignores, rather than maps, 15 cm pillars).

**Q10 (multi):** A navigation engineer is tuning the MPPI controller and Nav2 stack of an autonomous restaurant robot with two driven wheels, each with its own motor. Staff report three problems. The robot reverses back to the kitchen, its shortest path looks zigzag and jerky, and it stops without facing the table.
Which two changes address these problems correctly?
- A. Lower the prefer forward critic weight so the robot stops reversing
- B. Rely on the smoother server to turn the zigzag path into a soft curve
- C. Raise the goal angle critic weight, for example to 10, to face the table
- D. Switch the motion model to rear drive, since each driven wheel has a motor
- **Answer:** `B, C` — The Nav2 smoother server smooths zigzag paths into curves, and raising the GoalAngleCritic weight makes the robot align with the goal orientation at the table (while PreferForwardCritic would need to be raised, not lowered, and two driven wheels use DiffDrive).

### Revisiting Masterclass: Sensors and Activation - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a SLAM and navigation tuning sheet that sets ten parameter values for a hotel delivery robot, with one reason each.

You are a robotics integration engineer preparing a new autonomous robot for a hotel banquet hall. SLAM (simultaneous localization and mapping) builds the map while the robot locates itself in it. Your sheet covers the mapping file, the navigation file and the MPPI controller in Nav2.

2. Approach:

Read the robot and site facts in Expected Output.

Set the six mapping-file values: mode, resolution, maximum laser range, minimum laser range, minimum travel distance and loop closing.

Set loop closing for the navigation file, thinking about what SLAM still does during navigation.

Choose the motion model that matches how the robot's wheels are driven.

Choose high or low weights for the prefer forward critic and the goal angle critic.

Give one short reason for every value, tied to a fact from the list.

3. Expected Output:

Robot and site facts (given):

Fact	Value
LiDAR type	2D LiDAR, maximum range 12 m
Site	Hotel banquet hall, about 25 m across
Nearest robot part to the LiDAR	Support pillars, 15 cm away
Map detail wanted	Each map cell 5 cm
Map density wanted	Add to the map every 10 cm of travel
Drive	Two driven wheels, each with its own hub motor
Guest request 1	The robot should not drive in reverse
Guest request 2	The robot must face the table exactly on arrival
Run plan	One mapping run first, then daily navigation

Example of one filled entry in the expected shape:

Resolution (slam_mapping.yaml)
- Value: 0.05
- Reason: each map cell is 5 cm, which is the detail the team asked for.

4. Starter Code:

Use this structure for your answer:

Mapping file (slam_mapping.yaml)

Mode
- Value: [value]
- Reason: [one line]

Resolution
- Value: [value]
- Reason: [one line]

Maximum laser range
- Value: [value]
- Reason: [one line]

Minimum laser range
- Value: [value]
- Reason: [one line]

Minimum travel distance
- Value: [value]
- Reason: [one line]

Loop closing
- Value: [true or false]
- Reason: [one line]

Navigation file (slam_toolbox.yaml)

Loop closing
- Value: [true or false]
- Reason: [one line]

MPPI controller

Motion model
- Value: [value]
- Reason: [one line]

Prefer forward critic weight
- Value: [high or low, with a number if you wish]
- Reason: [one line]

Goal angle critic weight
- Value: [high or low, with a number if you wish]
- Reason: [one line]

Bonus (Optional):

Add one line naming the Nav2 component that applies a safety distance before the command velocity reaches the motors, and say why a hotel hall with guests needs it. Not graded.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #25 (Part 2) — Academic Session 21 - Random Forests - Stronger Predictions Using Many Trees (`2026-11-14`)

### Random Forests - Stronger Predictions Using Many Trees - Objective (`objective`)

**Q1 (mcq):** A machine learning engineer is explaining to a product manager why the team's random forest is described as an example of bagging. The product manager wants to know what the word itself stands for.
Which statement correctly describes where the name bagging comes from?
- A. Bagging stands for bootstrap plus averaging, used only for regression forests
- B. Bagging stands for bootstrap plus aggregating the predictions of many models
- C. Bagging stands for balancing plus aggregating the counts of the two classes
- D. Bagging stands for bootstrap plus Gini impurity checks made at every split
- **Answer:** `B` — Bagging is a portmanteau of Bootstrap Aggregating—training multiple models on bootstrap samples and combining their predictions.

**Q2 (mcq):** A healthcare data scientist is reviewing a model that predicts whether a patient has a disease, with "has the disease" as the positive class. For one patient, the patient actually has the disease, but the model predicted "no disease".
Which term describes this prediction?
- A. True negative, because the model's prediction is negative
- B. False positive, because actual and predicted values differ
- C. True positive, because the patient really has the disease
- D. False negative, because the negative prediction was wrong
- **Answer:** `D` — Predicting negative ('no disease') when the actual label is positive ('has the disease') is a false negative.

**Q3 (mcq):** A credit risk analyst runs a classification random forest with five trees on one loan application. The five trees vote as follows: Approve, Reject, Approve, Approve, Reject.
What final prediction does the forest return?
- A. Approve, since three of the five trees voted for it
- B. Reject, because the last tree to vote said Reject
- C. Reject, because any dissenting tree vetoes approval
- D. No result, because all five trees must agree first
- **Answer:** `A` — A classification random forest uses majority voting across trees, so 3 Approve votes out of 5 yield Approve.

**Q4 (mcq):** A risk analyst at a payments company has 2,000 transactions, of which 40 are fraudulent. A baseline "model" predicts every single transaction as genuine without looking at any data.
What does this baseline achieve?
- A. 2% accuracy, and it catches all 40 of the frauds
- B. 98% accuracy, and it catches 39 of the 40 frauds
- C. 98% accuracy, and it misses all 40 of the frauds
- D. 40% accuracy, and it misses all 40 of the frauds
- **Answer:** `C` — Predicting genuine for all 2,000 cases correctly classifies the 1,960 genuine ones (98% accuracy) while missing all 40 frauds.

**Q5 (mcq):** An email security team runs a spam classifier, with "spam" as the positive class. Customers complain that genuine emails keep landing in the spam folder. The team wants to cut down these false positives.
Which metric should the team prioritise?
- A. Recall, because false positives sit in its denominator
- B. Precision, because false positives sit in its denominator
- C. Accuracy, since it already counts every kind of error
- D. Recall, because it covers all of the actual positive cases
- **Answer:** `B` — Precision = TP / (TP + FP) directly penalizes false positives in its denominator, making it the priority when minimizing genuine emails flagged as spam.

**Q6 (nat):** A fraud analytics lead evaluates a classifier on 100 transactions, with fraud as the positive class. The confusion matrix gives these counts: TP = 24, FP = 8, FN = 6, TN = 62. The lead reports the F1 score, the harmonic mean of precision and recall.
Rounded to 2 decimal places, what is the model's F1 score?
- **Answer:** `0.77` — Precision = 24/(24+8) = 0.75 and Recall = 24/(24+6) = 0.80, so F1 = 2*0.75*0.80/(0.75+0.80) = 0.7742, which rounds to 0.77.

**Q7 (multi):** A data scientist is preparing training data for a three-tree random forest from a 1,000-row dataset. Each tree will be trained on its own bootstrap sample.
Which two statements about these bootstrap samples are correct?
- A. Each picked row is removed first, so no row can repeat inside one sample
- B. A single row may be picked several times and repeat within one sample
- C. Tree 1, tree 2 and tree 3 each get their own separate random sample
- D. All three trees train on one shared sample so that their votes line up well
- **Answer:** `B, C` — Bootstrapping samples with replacement independently for each tree, so rows can repeat within a sample and each tree receives its own distinct random sample.

**Q8 (multi):** A product manager is choosing between a single decision tree and a random forest for a price-prediction (regression) model. The data science lead lists four claims about the two options.
Which statements are correct?
- A. The random forest is less sensitive to the training data and more stable
- B. The random forest trains faster, since it spreads the work over many trees
- C. A regression forest combines its trees' outputs by taking a majority vote
- D. The single decision tree is faster to train because it is the simpler model
- **Answer:** `A, D` — Random forests reduce variance and are more stable across training data perturbations, whereas a single decision tree is simpler and faster to train.

**Q9 (multi):** A senior data analyst evaluates a customer churn model on 200 customers, with "churn" as the positive class. Actual classes are the rows and predicted classes are the columns.
Predicted churn	Predicted stay
Actual churn	36	12
Actual stay	9	143
Which of the following readings of this matrix are correct?
- A. Accuracy is 89.5%, since 179 of the 200 predictions are correct
- B. Precision is 0.75, found by dividing 36 by the 48 actual churners
- C. Recall is 0.75, since 36 of the 48 actual churners were caught
- D. The 12 churners predicted to stay are false positives of the model
- **Answer:** `A, C` — Accuracy is (36+143)/200 = 89.5%, and Recall for churn is 36/(36+12) = 0.75 (while Precision is 36/45 = 0.80 and the 12 missed churners are false negatives).

**Q10 (multi):** An ML engineer is reviewing a random forest trained on a dataset with eight features, F1 to F8. At their first split, the three trees considered these features:
Tree	Features considered at the first split
Tree 1	F1, F4, F7
Tree 2	F2, F3, F8
Tree 3	F5, F6, F7
Which statements about this setup are correct?
- A. A traditional decision tree on this data would also try three features per split
- B. Since each tree sees different features, the trees can grow different nodes
- C. Random feature selection runs after aggregation, as a separate final step
- D. Had all trees used F1 to F8 on the same sample, they would add no extra value
- **Answer:** `B, D` — Random feature subsampling at each split diversifies the nodes across trees; without random sampling and feature subsampling, identical trees would provide no ensemble benefit.

### Random Forests - Stronger Predictions Using Many Trees - Subjective (`subjective`)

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


## Diary #26 (Part 2) — Academic Session 22 - Classification Metrics and Model Comparison (`2026-11-15`)

### Classification Metrics and Model Comparison - Objective (`objective`)

**Q1 (mcq):** A data analyst has just loaded a placement dataset into a pandas DataFrame named df. Before any modelling, the analyst wants one call that reports the number of rows, the number of columns, the column names, the count of missing values per column and the data type of each column.
Which call should the analyst run?
- A. df.head()
- B. df.info()
- C. df.shape
- D. len(df)
- **Answer:** `B` — df.info() outputs row/column counts, column names, non-null counts (showing missing values), and data types in a single call.

**Q2 (mcq):** A junior data scientist at a subscription company is given a table with four columns: the row index, monthly_spend, tenure_months and churned. The churned column holds Yes or No for each customer, and the goal is to predict it.
Which framing of this problem is correct?
- A. Regression, with the index, monthly_spend and tenure_months as features
- B. Classification, with the index, monthly_spend and tenure_months as features
- C. Classification, with only monthly_spend and tenure_months as features
- D. Regression, with only monthly_spend and tenure_months as features
- **Answer:** `C` — Predicting Yes/No churn is a binary classification problem, and the row index should be excluded so only monthly_spend and tenure_months serve as features.

**Q3 (mcq):** A machine learning engineer has 20 rows with 12 No and 8 Yes labels in the target y. The engineer needs a 25% test set that keeps the same No to Yes proportion as the full data. The split must also give the same rows on every run.
Which call meets both needs?
- A. train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)
- B. train_test_split(X, y, test_size=0.25, random_state=42)
- C. train_test_split(X, y, test_size=0.25, stratify=y)
- D. train_test_split(X, y, test_size=0.25, random_state=y)
- **Answer:** `A` — test_size=0.25 creates a 25% test split, stratify=y preserves class proportions, and random_state=42 guarantees reproducibility.

**Q4 (mcq):** A data engineer builds X as a DataFrame with 3 feature columns and y as a single-column Series. Both have 24 rows. The engineer runs train_test_split(X, y, test_size=0.25, random_state=42) and then prints X_test.shape and y_test.shape.
What do the two shape calls print?
- A. (18, 3) and (18,)
- B. (6, 3) and (6, 1)
- C. (6, 3) and (6, 3)
- D. (6, 3) and (6,)
- **Answer:** `D` — A 25% test split of 24 rows gives 6 test rows, so the 3-column DataFrame X_test has shape (6, 3) and the Series y_test has shape (6,).

**Q5 (mcq):** A data scientist trains the scikit-learn model DecisionTreeClassifier(random_state=42) with no other settings. Training accuracy reaches 1.0, but test accuracy is much lower. Many final groups in the tree hold only one or two rows, which suggests the tree memorised the data.
Which change best addresses this problem?
- A. Change random_state from 42 to 7 so the tree picks a different set of splits
- B. Set max_depth=4 so the tree cannot grow beyond four levels of splits
- C. Add stratify=y to the split so the training rows carry more varied patterns
- D. Leave depth unset and let fit() learn the best depth from the training data
- **Answer:** `B` — Perfect training accuracy with poor test accuracy and tiny leaves indicates overfitting, which limiting tree depth via max_depth=4 mitigates.

**Q6 (nat):** A risk analyst computes classification metrics for a fraud detection model on 100 test transactions, with Fraud as the positive class. The outcome counts are:
Outcome	Count
True positive (TP)	21
False positive (FP)	9
False negative (FN)	7
True negative (TN)	63
Rounded to 2 decimal places, what is the F1 score for the Fraud class, written as a decimal between 0 and 1?
- **Answer:** `0.72` — Precision = 21/30 = 0.70 and Recall = 21/28 = 0.75, yielding F1 = 2*0.70*0.75/(0.70+0.75) = 0.7241, which rounds to 0.72.

**Q7 (multi):** A business analyst prepares churn data with 20 customers, of whom 15 are labelled No and 5 are labelled Yes. The analyst runs this code:
X = df[['Tenure', 'Monthly_Bill']]
y = df['Churned']
y.value_counts(normalize=True)
Which two statements about this code are correct?
- A. y.value_counts(normalize=True) returns 0.75 for No and 0.25 for Yes
- B. y.value_counts(normalize=True) returns 75 for No and 25 for Yes as percentages
- C. X is the dependent variable, because y goes as input into computing X
- D. type(X) shows a DataFrame and type(y) shows a Series, as X holds two columns
- **Answer:** `A, D` — normalize=True returns proportions (15/20 = 0.75 and 5/20 = 0.25), and selecting two columns gives a DataFrame for X while selecting one gives a Series for y.

**Q8 (multi):** A junior ML engineer writes four notes while building a decision tree workflow in scikit-learn and asks a reviewer to check them.
Which notes should the reviewer mark as correct?
- A. random_state=42 keeps the class ratio the same in the training and test sets
- B. stratify=y keeps the class label proportions the same in both sets
- C. fit() receives X_train and y_train, while predict() receives only X_test
- D. predict() is called before fit() so the model can first see the test labels
- **Answer:** `B, C` — stratify=y maintains class ratios across splits, and fit() takes (X_train, y_train) while predict() takes only X_test.

**Q9 (multi):** A placement-cell data analyst checks a model on 8 test students, with Yes (placed) as the positive class.
Student	Actual	Predicted
1	Yes	Yes
2	No	Yes
3	Yes	No
4	Yes	Yes
5	No	No
6	No	No
7	Yes	No
8	No	No
Which of the following metric readings are correct?
- A. Accuracy is 0.625, because 5 of the 8 predictions match the actual labels
- B. Precision for Yes is 0.5, because 2 of the 4 actual Yes rows were predicted Yes
- C. Precision for No is 0.6, because 3 of the 5 rows predicted No are actually No
- D. Recall for Yes is 0.67, because 2 of the 3 rows predicted Yes are actually Yes
- **Answer:** `A, C` — 5 of 8 predictions match (Accuracy = 0.625), and of the 5 rows predicted No, 3 are actually No (Precision for No = 3/5 = 0.6).

**Q10 (multi):** A product analyst evaluates a model that predicts whether a customer leaves the platform. Yes means the customer left, and Yes is the positive class. The analyst runs confusion_matrix(y_test, y_pred) on 100 customers. Rows are actual labels (No, then Yes) and columns are predicted labels (No, then Yes).
[[50  5]
 [10 35]]
Which statements about this output and its metrics hold true?
- A. Recall for Yes is 35 / 40 = 0.875, because 40 customers in total were predicted to leave
- B. The bottom-left 10 counts customers who left but were predicted to stay: false negatives
- C. If No were the positive class, the top-right 5 would still be false positives
- D. Accuracy is (50 + 35) / 100 = 0.85, because the diagonal holds the correct predictions
- **Answer:** `B, D` — The bottom-left entry (10) represents actual Yes predicted as No (false negatives), and accuracy is the trace (50+35)/100 = 0.85.

### Classification Metrics and Model Comparison - Subjective (`subjective`)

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

### Classification Metrics and Model Comparison | Coding Practice (`coding`)

#### Problem 1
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

#### Problem None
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

#### Problem None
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


## Diary #27 (Part 2) — Masterclass 3: Introduction to ROS (`2026-11-21`)

### Masterclass 3: Introduction to ROS - Objective (`objective`)

**Q1 (mcq):** During an introduction to ROS (Robot Operating System) for new hires, a robotics team lead says ROS is a "meta operating system". A new hire asks what that term means for the robot's laptop, which already runs Ubuntu.
Which statement correctly describes ROS as a meta operating system?
- A. It replaces Linux on the robot's computer and boots directly on the hardware
- B. It runs on top of an operating system such as Linux and adds robot services
- C. It is the robot's brain that decides every action without any developer code
- D. It is a runtime for one computer that cannot connect several machines together
- **Answer:** `B` — ROS is called a meta-operating system because it runs atop an OS like Ubuntu Linux and provides hardware abstraction, messaging, and robotics services.

**Q2 (mcq):** A perception engineer notices that the camera driver sends images to a named channel, and the object detector receives them without the driver knowing who is listening. The team never wrote any networking code to make this happen.
Which part of the ROS equation is doing this work?
- A. Tools, the part used to configure, debug and visualise a system
- B. Capabilities, the ready-made libraries for mobility and grasping
- C. Plumbing, the messaging layer that moves data between programs
- D. Ecosystem, the community, packages and tutorials around ROS
- **Answer:** `C` — Topics/messaging between decoupled publisher and subscriber nodes form the 'plumbing' layer of ROS.

**Q3 (mcq):** A controls engineer is reviewing ROS for a motor controller loop that must meet strict timing deadlines on every cycle. The team lead asks which known ROS limitation matters most for this specific requirement.
Which ROS limitation should the engineer flag?
- A. Lack of support for developing real-time applications
- B. A steep learning curve for developers new to its concepts
- C. Robot modelling with URDF tags that takes a lot of time
- D. Complexity when building multi-robot distributed systems
- **Answer:** `A` — Standard ROS lacks hard real-time execution guarantees, which is critical for strict-deadline motor control loops.

**Q4 (mcq):** A junior robotics developer runs these commands in an Ubuntu terminal to set up a new workspace:
mkdir -p ~/amr_ws/src
cd ~/amr_ws/src
catkin_init_workspace
cd ..
catkin_make
source devel/setup.bash
Which folders will the developer see inside ~/amr_ws after these commands finish?
- A. Only src/, since catkin_init_workspace creates no other folders
- B. src/ and build/, since devel/ appears only after a package is added
- C. build/ and devel/ only, since catkin_make replaces the src/ folder
- D. src/, build/ and devel/, with the last two created by catkin_make
- **Answer:** `D` — After creating src/ and running catkin_make in ~/amr_ws, the workspace contains src/, build/, and devel/.

**Q5 (mcq):** A manipulation engineer is designing how a task node asks an arm node to move to a new pose. The move takes several seconds. The task node needs progress updates while the arm moves and a final outcome when it stops.
Which ROS communication channel should the engineer choose?
- A. A topic, so the task node publishes the pose and the arm broadcasts state
- B. A service, so the task node sends one request and waits for one response
- C. An action, so the task node sends a goal and gets feedback plus a result
- D. A parameter, so the pose is stored on the parameter server for the arm
- **Answer:** `C` — ROS actions support long-running goal requests with continuous progress feedback and a final result.

**Q6 (mcq):** A field robotics technician connects a Velodyne LiDAR to a laptop over Ethernet. The driver package was built with catkin_make, the workspace was sourced, the LiDAR was launched, and the point cloud topic was added in RViz. RViz still shows no point cloud. The laptop's network settings were never changed from their defaults.
What is the most likely cause?
- A. The LiDAR's IP address was never set in the laptop's network settings
- B. RViz shows point clouds only after a SLAM map is saved as YAML and PGM
- C. The driver had to be built with colcon build because this is ROS 1
- D. Point clouds appear only once a camera is added alongside the LiDAR
- **Answer:** `A` — When Ethernet LiDAR packets fail to appear with default laptop network settings, the laptop's Ethernet IP/subnet has not been configured to match the LiDAR.

**Q7 (multi):** A software lead is reviewing a new teammate's notes on how ROS organises software on disk and which packages cover which jobs.
Which two statements in the notes are correct?
- A. Gazebo is the package for building a map and locating the robot within it
- B. Message definitions live in the package's msg folder as .msg files
- C. Service definitions live in the package's msg folder as .srv files
- D. package.xml holds the package name, description, licence and dependencies
- **Answer:** `B, D` — Custom message definitions are stored as .msg files inside the package's msg/ directory, and package.xml holds metadata such as name, description, license, and dependencies.

**Q8 (multi):** A robotics team is porting a C++ node to Python with rospy. A code reviewer is checking the team's porting checklist before approving it.
Which statements on the checklist should the reviewer approve?
- A. A rospy node needs no node handle, because rospy handles that internally
- B. roscpp is the Python client library and is the best choice for prototyping
- C. ROS_WARN logs a warning, while ROS_FATAL logs a fatal-level message
- D. rospy.init_node takes the argument count, argument values and node name
- **Answer:** `A, C` — rospy manages node handles internally (unlike roscpp), and ROS_WARN/ROS_FATAL correspond to warning and fatal log levels (whereas roscpp is C++, and rospy.init_node does not take argc/argv).

**Q9 (multi):** A perception architect sketches the computation graph for a delivery robot. All nodes register with one ROS master:
Node	Publishes	Subscribes to
lidar_driver	/scan	none
camera_driver	/image	none
obstacle_detector	/obstacles	/scan, /image
planner	/path	/obstacles
rosbag recorder	none	/scan, /path
Which readings of this graph are correct?
- A. obstacle_detector gets data from both drivers because the topic names match
- B. /scan has one publisher and two subscribers, which a ROS topic allows
- C. lidar_driver must know the recorder's address before it can publish /scan
- D. The recorder writes incoming /scan and /path messages into one .bag file
- **Answer:** `A, B, D` — Matching topic names connect publishers and subscribers anonymously (allowing multiple subscribers like obstacle_detector and rosbag on /scan), and rosbag writes subscribed topics into a .bag file.

**Q10 (multi):** A navigation engineer runs a ROS 2 warehouse robot. The facts are:
Item	Detail
Map type	2D occupancy grid built with SLAM on Monday
Change since mapping	3 pallet stacks moved to new aisles on Wednesday
Symptom on relaunch	Robot seems unsure where it is on the same map
Sensors	One 2D LiDAR, no camera
Which conclusions are supported by these facts?
- A. On ROS 2, move_base builds the local and global costmaps this robot uses
- B. The local costmap tracks current position, the global one holds cell detail
- C. Moved pallets can confuse localisation, and a camera or 3D map would help
- D. The 2D grid keeps each pallet's height, so moved stacks are found by height
- **Answer:** `B, C` — The local costmap tracks obstacles around the robot's current position while the global costmap holds map-wide cell detail, and moved pallets can confuse 2D LiDAR localization where a camera or 3D map would help (move_base is ROS 1, and 2D grids lack height).

### Masterclass 3: Introduction to ROS - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function grid_report(grid) that summarises a 2D occupancy grid and lists every obstacle cell.

You are a robotics software engineer preparing an autonomous mobile robot (AMR) for navigation. A SLAM (simultaneous localisation and mapping) run produced the grid below. Before setting a 2D Nav Goal in RViz, the team wants a quick check of how much of the map is free, blocked or unknown.

2. Approach:

Start four counters at zero and an empty list for obstacle positions.

Walk through every row and every column, keeping both index numbers.

Add 1 to the free, occupied or unknown counter when a cell holds 0, 100 or -1.

Count any other value as invalid instead of guessing its state.

Record the (row, column) position of each occupied cell, in reading order.

Return a dictionary with the keys free, occupied, unknown, invalid and obstacles. Use plain Python only, with no external libraries.

3. Expected Output:

Cell values in an occupancy grid: 0 means free space (white), 100 means occupied by an obstacle (black), and -1 means unknown (gray, not observed while mapping). Rows and columns are numbered from 0.

Sample input:

[0,   0,   100, -1]
[0,   100, 100, -1]
[0,   0,   0,   0]
[-1,  0,   100, 0]
[0,   0,   7,   0]

Expected output for that input:

free: 12
occupied: 4
unknown: 3
invalid: 1
obstacles: [(0, 2), (1, 1), (1, 2), (3, 2)]

4. Starter Code:

# Sample grid - already filled in for you.
GRID = [
    [0, 0, 100, -1],
    [0, 100, 100, -1],
    [0, 0, 0, 0],
    [-1, 0, 100, 0],
    [0, 0, 7, 0],
]

FREE, OCCUPIED, UNKNOWN = 0, 100, -1

def grid_report(grid):
    report = {"free": 0, "occupied": 0, "unknown": 0, "invalid": 0, "obstacles": []}
    # TODO: walk every cell, update the counters and record obstacle positions
    return report

if __name__ == "__main__":
    result = grid_report(GRID)
    for key in ["free", "occupied", "unknown", "invalid", "obstacles"]:
        print(f"{key}: {result[key]}")

Bonus (Optional):

Add a function goal_is_free(grid, goal) that returns True only when the goal cell holds 0. A 2D Nav Goal should never point at an obstacle, an unknown cell or a position outside the grid. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #28 (Part 2) — Academic Session 23 - Unsupervised Learning - Clustering and Dimensionality Reduction (`2026-11-22`)

### Unsupervised Learning - Clustering and Dimensionality Reduction - Objective (`objective`)

**Q1 (mcq):** A data analyst at a retail company receives a customer table with three columns: age, monthly_income and city_tier. No column marks any customer as premium, budget or high spending. The analyst wants a model to find groups of similar customers in this table.
Which type of machine learning problem is this?
- A. Supervised learning, because the table is structured tabular data
- B. Unsupervised learning, because the table has features but no target
- C. Supervised learning, because every row describes a real, known customer
- D. Unsupervised learning, because all the columns hold numeric values only
- **Answer:** `B` — The table contains input features without any target column, which defines an unsupervised learning problem.

**Q2 (mcq):** A machine learning engineer at an e-commerce company lists three upcoming tasks on unlabeled data:
Group shoppers who show similar buying behavior.
Discover which products are connected to which other products.
Cut a 60-feature table down to fewer features with little loss of information.
Which mapping of tasks to unsupervised problem types is correct?
- A. 1 Clustering, 2 Dimensionality reduction, 3 Association
- B. 1 Association, 2 Clustering, 3 Dimensionality reduction
- C. 1 Dimensionality reduction, 2 Association, 3 Clustering
- D. 1 Clustering, 2 Association, 3 Dimensionality reduction
- **Answer:** `D` — Grouping similar shoppers is clustering, finding product connections is association, and compressing 60 features is dimensionality reduction.

**Q3 (mcq):** A data scientist is tracing one round of K-means by hand. After the assignment step, one cluster holds three customers:
Customer	Income	Spending score
P1	30	20
P2	40	40
P3	50	60
Where does K-means place the updated centroid of this cluster?
- A. At (40, 40), the mean of the points in the cluster
- B. At (30, 20), the first point assigned to the cluster
- C. At (50, 60), the point farthest from the other points
- D. At (40, 60), the middle income with the top spending
- **Answer:** `A` — K-means updates each centroid to the arithmetic mean of its assigned points: ((30+40+50)/3, (20+40+60)/3) = (40, 40).

**Q4 (mcq):** A junior data scientist runs this code on X, which holds 200 rows of unlabeled customer features:
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=4, random_state=42, n_init=10)
kmeans.fit(X)
print(sorted(set(kmeans.labels_)))
What does the last line print?
- A. [1, 2, 3, 4], one label per cluster counted from one
- B. [0, 1, 2], since labels stop one short of the cluster count
- C. [0, 1, 2, 3], one label per cluster counted from zero
- D. [0, 1, ..., 9], one label per initialization tried
- **Answer:** `C` — In scikit-learn, KMeans assigns 0-based integer cluster labels from 0 to n_clusters - 1, giving [0, 1, 2, 3].

**Q5 (mcq):** An ML engineer at a fintech company clusters transactions with KMeans. A fixed random_state already makes every run give the same result. The engineer now worries that a single random set of starting centroids could lead to a poor clustering.
Which change should the engineer make?
- A. Raise n_clusters so more centroids cover the data
- B. Change random_state to a single different seed
- C. Drop random_state so every run starts differently
- D. Set n_init=10 so ten starting sets are tried
- **Answer:** `D` — Setting n_init=10 runs K-means with ten different random centroid initializations and keeps the best solution.

**Q6 (mcq):** A data engineer writes these steps for a K-means walkthrough:
Fix K, the number of clusters.
Start with one random centroid per cluster.
Assign each point to its nearest centroid by distance.
Recalculate each centroid as the average of its points.
Repeat steps 1 to 4, choosing a new K in each round, until the clusters stabilize.
Which correction makes this walkthrough match the K-means algorithm?
- A. Step 3 should assign each point to its farthest centroid
- B. Step 5 should repeat only steps 3 and 4, keeping K fixed
- C. Step 4 should keep every centroid where it first started
- D. Step 2 should place all centroids at one shared point
- **Answer:** `B` — K-means keeps K fixed after initialization and iteratively repeats only the assignment (step 3) and centroid update (step 4) steps.

**Q7 (multi):** A data analyst at an education company prepares a student dataset with 120 columns. The columns include student_id, admission_number, date_of_birth and age, along with many activity metrics.
Which two statements correctly describe problems this high-dimensional data creates?
- A. Keeping both age and date_of_birth adds redundant information
- B. Adding more columns makes the data denser, so points sit closer
- C. student_id adds nothing to the analysis, so it is irrelevant
- D. More features lower computation, since each column holds less
- **Answer:** `A, C` — Keeping both age and date_of_birth introduces redundancy, and student_id is an irrelevant identifier; high dimensionality makes data sparser and increases computation.

**Q8 (multi):** A product manager is reviewing four proposals from the analytics team and wants to check how each one uses the terms supervised and unsupervised.
Which statements are correct?
- A. A sales table with no target column is supervised because it is tabular
- B. A house table with a price column is labeled data used for prediction
- C. Unsupervised learning applies when every row's output is already known
- D. Grouping students with similar behavior, with no labels, is unsupervised
- **Answer:** `B, D` — A house table with a price target is labeled supervised data, and grouping unlabeled students by behavior is unsupervised learning.

**Q9 (multi):** A senior data scientist runs PCA on a dataset with five features and gets five principal components:
Principal component	Fraction of variance
PC1	0.55
PC2	0.30
PC3	0.10
PC4	0.03
PC5	0.02
Which statements about choosing PCA components from this table are correct?
- A. Keeping PC1 and PC2 retains 85% of the variance in the data
- B. Keeping PC1 and PC2 loses 15% of variance and cuts dimensions by 40%
- C. Keeping PC1, PC2 and PC3 retains 95% of the variance, losing 5%
- D. Keeping PC1 to PC3 cuts the dimensions from five to three, a 40% drop
- **Answer:** `A, C, D` — PC1+PC2 retains 85% variance (reducing 5 to 2 dims is a 60% drop, not 40%), while PC1-PC3 retains 95% variance (5% loss) and reduces 5 dims to 3 (40% drop).

**Q10 (multi):** A marketing analyst runs K-means with K = 4 on customer income and spending score. Higher values mean higher income or higher spending. The analyst lists the centroid of each cluster:
Cluster	Centroid income	Centroid spending score
0	85	20
1	25	80
2	30	25
3	80	85
Which conclusions can the analyst correctly draw?
- A. Cluster 0 is the risky group, since its spending is high for its income
- B. Cluster 1 is the least healthy group: high spending on a low income
- C. Each centroid value is the mean of the points assigned to that cluster
- D. The labels 0 to 3 give the business a ready strategy for every group
- **Answer:** `B, C` — Cluster 1 has low income (25) and high spending (80), making it the least healthy group, and each centroid equals the mean of its cluster points.

### Unsupervised Learning - Clustering and Dimensionality Reduction - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function that uses K-means to split customers into groups and returns the customer IDs in each group.

You are a data analyst at a retail chain. The company holds income and spending scores for its customers but no segment labels. The marketing team wants the groups so it can plan a different strategy for each one.

2. Approach:

Use KMeans from sklearn.cluster and plain Python for everything else.

Build the feature list from the income and spending columns only, leaving out the customer ID.

Create the model with n_clusters=k, random_state=42 and n_init=10, then train it with fit.

Read the cluster of each customer from the labels_ attribute.

Collect the customer IDs that share a label into one group.

Sort the IDs inside each group, then sort the groups, and return them as a list of lists.

3. Expected Output:

Sample input (customer ID, monthly income, spending score):

C01, 20, 80
C02, 92, 88
C03, 23, 14
C04, 24, 85
C05, 96, 91
C06, 21, 12
C07, 26, 78
C08, 98, 84
C09, 25, 18

Expected output for that input with k = 3:

['C01', 'C04', 'C07']
['C02', 'C05', 'C08']
['C03', 'C06', 'C09']

4. Starter Code:

from sklearn.cluster import KMeans

# Reference data - already filled in for you.
CUSTOMERS = [
    ("C01", 20, 80),
    ("C02", 92, 88),
    ("C03", 23, 14),
    ("C04", 24, 85),
    ("C05", 96, 91),
    ("C06", 21, 12),
    ("C07", 26, 78),
    ("C08", 98, 84),
    ("C09", 25, 18),
]

def segment_customers(rows, k):
    # TODO: build the features, fit KMeans, group the IDs by label
    # and return the sorted groups.
    groups = []
    return groups

if __name__ == "__main__":
    for group in segment_customers(CUSTOMERS, 3):
        print(group)

Bonus (Optional):

For each group, compute the average income and average spending score by hand. Then name the group by its position, such as "low income, high spending", and flag which group is the risky one.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #29 (Part 2) — Revisiting Masterclass: Introduction to ROS (`2026-11-27`)

### Revisiting Masterclass: Introduction to ROS - Objective (`objective`)

**Q1 (mcq):** A robotics engineer has started a physical robot from a launch file. There is no graphical canvas, so the engineer opens a terminal to see which processes are running. The first goal is to print every node that is active in the robot system right now, including each sensor node.
Which command should the engineer run?
- A. ros2 topic list
- B. ros2 node list
- C. ros2 topic echo
- D. ros2 service list
- **Answer:** `B` — The command ros2 node list prints all currently active nodes in the ROS 2 graph.

**Q2 (mcq):** A field technician echoes the scan topic of a 2D LiDAR on a warehouse robot. Part of the ranges array reads:
ranges: [0.62, 0.58, Infinity, 1.75, Infinity, 3.10]
The technician needs to explain the Infinity entries to a new team member.
Which statement reads this output correctly?
- A. The Infinity entries mark the directions where an obstacle is closest
- B. Each value is how often the LiDAR publishes in that direction
- C. The Infinity entries mark directions with no obstacle detected
- D. The Infinity entries mean the LiDAR failed and must be restarted
- **Answer:** `C` — In ROS 2 LaserScan messages, Infinity indicates rays where no obstacle was detected within the sensor's max range.

**Q3 (mcq):** A robotics developer suspects that no node is using the LiDAR data yet. The developer wants a single command that reports how many publishers and how many subscribers the /scan topic has.
Which command gives the developer exactly this information?
- A. ros2 topic info /scan
- B. ros2 topic hz /scan
- C. ros2 node info /scan
- D. ros2 topic echo /scan
- **Answer:** `A` — The command ros2 topic info /scan displays the message type along with the publisher count and subscription count.

**Q4 (mcq):** A junior robotics engineer runs two Python nodes, each in its own terminal. The key lines are:
# publisher.py
self.pub = self.create_publisher(String, 'chatter', 10)
self.timer = self.create_timer(0.5, self.timer_callback)
# timer_callback sets msg.data = 'Hello ROS 2' and calls self.pub.publish(msg)
# subscriber.py
self.sub = self.create_subscription(String, 'chatter', self.listener_callback, 10)
# listener_callback logs 'I heard: ' + msg.data
Both nodes are running, and the engineer watches the subscriber terminal for 2 seconds.
What does the subscriber terminal show in that time?
- A. A single line, since a subscriber reads a topic only once
- B. About two lines, one for each second the nodes run
- C. No lines, because the subscriber never names MinimalPublisher
- D. About four lines, each reading "I heard: Hello ROS 2"
- **Answer:** `D` — With a 0.5-second timer publishing 'Hello ROS 2', watching for 2 seconds logs roughly 4 messages formatted as 'I heard: Hello ROS 2'.

**Q5 (mcq):** A robotics startup is adding an Intel RealSense depth camera to a robot that runs ROS 2 Jazzy on a Jetson Nano. The team lead wants the camera to publish its raw image, rectified image, depth points and camera information topics with the least custom work, using a sensor package if one exists.
Which approach should the team take?
- A. Write a new rclpy node from scratch that defines every camera topic
- B. Flash firmware onto an ESP32 and pass the frames over a serial bridge
- C. Install the vendor's camera package with apt, then run its launch file
- D. Open RViz2 and add the camera topics to the display so the camera starts
- **Answer:** `C` — Installing the vendor ROS 2 camera package via apt and running its launch file publishes all standard topics with minimal custom code.

**Q6 (mcq):** A simulation engineer adds the sensor nodes for a robot in the browser simulator. Afterwards, ros2 node list shows the LiDAR node twice, and ros2 topic info /scan reports two publishers. The engineer wants the scan data to be clean.
What should the engineer do?
- A. Add a second subscriber to /scan so the two counts are balanced
- B. Delete the duplicate LiDAR node so only one publisher remains
- C. Run ros2 topic hz on /scan to halve the publishing rate
- D. Rename the topic in the subscriber so it picks one publisher
- **Answer:** `B` — Removing the duplicate LiDAR node ensures only a single clean /scan publisher remains.

**Q7 (multi):** An embedded systems engineer is adding an MPU6050 IMU to an autonomous mobile robot (AMR) whose main computer is a Raspberry Pi. The engineer drafts four statements for the build notes.
Which two statements about this IMU setup are correct?
- A. The IMU connects to a microcontroller such as an ESP32 that runs firmware to read it
- B. The MPU6050 is the Bosch-made IMU that costs more and gives the most sophisticated data
- C. The developer must write the node that publishes the IMU readings as imu/data
- D. The micro-ROS agent is a microprocessor that takes the place of the ESP32 board
- **Answer:** `A, C` — An MPU6050 (made by InvenSense, not Bosch) connects to a microcontroller like an ESP32 and requires a node/firmware to publish imu/data; the micro-ROS agent is host software, not hardware.

**Q8 (multi):** A software engineer reviews this subscriber node before it is merged:
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.sub = self.create_subscription(String, 'chatter', self.listener_callback, 10)
    def listener_callback(self, msg):
        self.get_logger().info('I heard: ' + msg.data)
Which statements about this subscriber code hold true?
- A. The subscriber must import MinimalPublisher before it can receive chatter messages
- B. The subscriber needs only the topic name chatter, not the publisher's identity
- C. The subscriber only receives messages if both nodes run in the same terminal
- D. Importing Node directly lets the code write Node instead of rclpy.node.Node
- **Answer:** `B, D` — ROS 2 subscribers only need the topic name and message type without knowing the publisher, and importing Node directly allows subclassing Node instead of rclpy.node.Node.

**Q9 (multi):** An integration engineer checks a delivery robot before a test run and captures this terminal output:
$ ros2 topic info /scan
Publisher count: 1
Subscription count: 0
$ ros2 topic info /camera/depth/points
Publisher count: 1
Subscription count: 2
$ ros2 topic hz /scan
average rate: 7.5
$ ros2 topic bw /camera/depth/image_raw
2.15 MB/s
Which readings of this output are correct?
- A. No node is consuming the LiDAR scan data at the moment
- B. Two nodes subscribe to the depth points topic, which has one publisher
- C. The depth image topic is being published 2.15 times every second
- D. The LiDAR publishes its scan topic about 7.5 times each second
- **Answer:** `A, B, D` — Subscription count 0 means no /scan consumer, /camera/depth/points has 1 publisher and 2 subscribers, and ros2 topic hz 7.5 means ~7.5 messages/sec (whereas 2.15 MB/s is bandwidth).

**Q10 (multi):** A robotics lead is planning a wheeled AMR project in ROS 2 Jazzy. The robot has no arm. Most node code will be generated with AI tools. One team member has an Intel-chip laptop running Windows, and another has an Apple M2 MacBook. Both need Ubuntu 24.04 LTS.
Which two plans should the lead approve?
- A. Run the introspection commands to confirm AI-written nodes publish the expected topics
- B. Install Ubuntu side by side with macOS on the M2 MacBook to get full driver support
- C. Give the M2 MacBook user a virtual machine such as VMware to run Ubuntu instead
- D. Use MoveIt 2 to code the wheeled base's movement, since it is the robot movement library
- **Answer:** `A, C` — Introspection commands verify AI-generated nodes and an Apple M2 MacBook should run Ubuntu 24.04 in a VM (like VMware); MoveIt 2 is for robotic arms, not a wheeled AMR without an arm.

### Revisiting Masterclass: Introduction to ROS - Subjective (`subjective`)

1. Problem Statement:

Your task: Write a Python function that counts the publishers and subscribers of every topic in a robot's planned node list.

You are a robotics engineer reviewing an AI-generated ROS 2 architecture before it runs on a real robot. On the robot you would run ros2 topic info for each topic. Here you rebuild that same report from the planned node list, so duplicate nodes show up early.

2. Approach:

Read each node's publishes and subscribes lists from the sample input.

Keep a running publisher count and subscriber count for every topic name.

Count a node that appears twice as two separate publishers, just as ros2 node list would show it twice.

Sort the topics by name and build one line per topic in the format shown below.

Add "(check for duplicate nodes)" to any topic that has more than one publisher.

Use plain Python only, with no external libraries and no rclpy.

3. Expected Output:

Sample input (the planned node list):

SAMPLE_NODES = [
    {"name": "/depth_camera", "publishes": ["/camera/depth/image_raw", "/camera/depth/points"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/imu", "publishes": ["/imu/data"], "subscribes": []},
    {"name": "/object_detection", "publishes": [], "subscribes": ["/camera/depth/image_raw", "/camera/depth/points"]},
    {"name": "/ekf_localisation", "publishes": [], "subscribes": ["/imu/data"]},
]

Expected output for that input:

/camera/depth/image_raw: publishers=1, subscribers=1
/camera/depth/points: publishers=1, subscribers=1
/imu/data: publishers=1, subscribers=1
/scan: publishers=2, subscribers=0 (check for duplicate nodes)

4. Starter Code:

SAMPLE_NODES = [
    {"name": "/depth_camera", "publishes": ["/camera/depth/image_raw", "/camera/depth/points"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/imu", "publishes": ["/imu/data"], "subscribes": []},
    {"name": "/object_detection", "publishes": [], "subscribes": ["/camera/depth/image_raw", "/camera/depth/points"]},
    {"name": "/ekf_localisation", "publishes": [], "subscribes": ["/imu/data"]},
]

def topic_report(nodes):
    """Return one report line per topic, sorted by topic name."""
    # TODO: count publishers and subscribers for each topic
    # TODO: build the sorted report lines, flagging topics with more than one publisher
    lines = []
    return lines

if __name__ == "__main__":
    for line in topic_report(SAMPLE_NODES):
        print(line)

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #30 (Part 2) — Masterclass 4: Autonomous Navigation Technologies (`2026-11-28`)

### Masterclass 4: Autonomous Navigation Technologies - Objective (`objective`)

**Q1 (mcq):** A robotics software engineer is wiring together the autonomous navigation layers of a vehicle. Perception publishes at 20 Hz, localization at 80 Hz, planning at 5 Hz and control at 60 Hz. A teammate worries that the layers are out of step with each other.
Which requirement follows from the layers running at different rates?
- A. All layers must be slowed to match the 5 Hz planning rate
- B. Layers must exchange correctly timestamped information
- C. Control must run slower than planning to stay stable
- D. All four layers must share one universal update rate
- **Answer:** `B` — Because perception, localization, planning, and control run asynchronously at different frequencies, messages must be accurately timestamped.

**Q2 (mcq):** A perception engineer building an autonomous navigation system must detect cars and pedestrians as 3D objects directly from LiDAR point clouds. The output will be placed into a bird's-eye view around the vehicle.
Which algorithm should the engineer pick for this task?
- A. Faster R-CNN, built for 2D object detection
- B. U-Net, built for semantic segmentation
- C. DeepLab, built for semantic segmentation
- D. CenterPoint, built for 3D object detection
- **Answer:** `D` — CenterPoint is a 3D object detection model designed for LiDAR point clouds projected into a bird's-eye view.

**Q3 (mcq):** A mobile-robot engineer runs LiDAR SLAM (simultaneous localization and mapping) while an autonomous robot explores a new building with no prior map. After a long loop the map shows visible drift. When the robot returns to its entry hall, the system recognizes the place and adds a constraint that pulls the map and trajectory back into shape.
What is this SLAM event called?
- A. Loop closure
- B. Dead reckoning
- C. Data association
- D. Map matching
- **Answer:** `A` — Recognizing a previously visited location to add a constraint that corrects accumulated SLAM drift is called loop closure.

**Q4 (mcq):** A path-planning engineer is tracing an A* search on a grid from start node S to goal node G. Four open nodes are waiting to be explored:
Node	g (cost from S)	h (heuristic to G)
P	4	6
Q	5	4
R	3	8
T	9	1
Which node will the search explore next?
- A. Node R, since it has the smallest g value
- B. Node T, since it has the smallest h value
- C. Node Q, since it has the smallest g + h total
- D. Node P, since its g and h values are most balanced
- **Answer:** `C` — A* expands the open node with the lowest total f = g + h: Q has 5 + 4 = 9, compared to P (10), T (10), and R (11).

**Q5 (mcq):** A localization engineer is setting up a warehouse robot that has a LiDAR map of the building collected earlier. Several aisles look identical. When the robot powers on, its LiDAR scan matches two aisles equally well, so it could be in either one. The engineer needs a filter that keeps both possibilities alive until more evidence arrives.
Which localization filter should the engineer use?
- A. An extended Kalman filter with Jacobian linearization
- B. A particle filter, such as AMCL, using the known map
- C. A standard Kalman filter with linear Gaussian models
- D. An unscented Kalman filter that propagates sigma points
- **Answer:** `B` — A particle filter like AMCL represents multi-modal distributions, allowing it to track multiple matching aisle hypotheses simultaneously.

**Q6 (nat):** A state estimation engineer is configuring an unscented Kalman filter (UKF) for a delivery robot. The state vector holds six values: x position, y position, heading, speed, yaw rate and acceleration.
As a whole number, how many sigma points must the UKF select around the current mean?
- **Answer:** `13` — For a state vector of dimension n = 6, an Unscented Kalman Filter selects 2n + 1 = 2(6) + 1 = 13 sigma points.

**Q7 (multi):** A sensor-fusion engineer is reviewing a design note for the Kalman-family filter that fuses GNSS, IMU and wheel odometry on an autonomous car. The note contains four statements.
Which statements in the design note are correct?
- A. The measurement residual is the gap between the measurement and the prediction
- B. The Kalman gain sets how strongly a new measurement changes the estimate
- C. The EKF passes sigma points through the nonlinear function to handle it
- D. The standard Kalman filter suits strongly nonlinear models with no extra step
- **Answer:** `A, B` — The measurement residual is the difference between measurement and prediction, and the Kalman gain weights how strongly it updates the state; EKF uses Jacobians, not sigma points.

**Q8 (multi):** A route-planning engineer is choosing global planners for a fleet of autonomous delivery cars. The road map changes often because of closures, and every planned path must be one a car can actually drive.
Which planner choices fit these two needs?
- A. Dijkstra, since its heuristic estimate reduces exploration on large maps
- B. RRT*, since its random tree converges quickly to the optimum path
- C. D* Lite, since it repairs the previous plan when the map changes
- D. Hybrid A*, since its motion primitives over (x, y, θ) give drivable paths
- **Answer:** `C, D` — D* Lite efficiently replans when the map changes, and Hybrid A* uses motion primitives over (x, y, theta) to produce kinematically drivable paths.

**Q9 (multi):** A motion-planning engineer is tuning an MPC-based local planner in an autonomous shuttle's navigation stack. In one cycle a pedestrian steps into the lane. The planner has already predicted the pedestrian's short-term motion and built a cost map. MPC enforces a hard keep-out distance d_safe = 1.2 m. A higher score means better safety, comfort and progress.
Candidate	Collides with predicted pedestrian path?	Minimum clearance (m)	Score
T1	Yes	0.0	91
T2	No	0.8	86
T3	No	1.5	74
Which conclusions about this planning cycle are correct?
- A. The controller runs all of T3's horizon before measuring and planning again
- B. T1 is rejected despite its top score, since colliding paths are dropped first
- C. If no candidate met the 1.2 m keep-out, soft costs alone would still guarantee clearance
- D. T3 is selected, since T2's 0.8 m clearance breaks the 1.2 m hard keep-out
- **Answer:** `B, D` — Colliding trajectory T1 is discarded regardless of score, and T3 is chosen because T2 (0.8 m) violates the 1.2 m hard safety constraint; MPC executes only the first step before replanning.

**Q10 (multi):** A localization engineer is reviewing a log from an autonomous vehicle that drives through a long tunnel. The vehicle carries a prior LiDAR map of the route.
Time	GNSS / RTK	IMU + wheel odometry	LiDAR map matching
08:00, open road	Healthy	Running	Match found
08:02, inside tunnel	Degraded	Running	Match found
08:06, inside tunnel	Degraded	Running	Match found
Which conclusions can the engineer correctly draw from this log?
- A. Between 08:02 and 08:06, dead reckoning still gives high-rate estimates, but its error grows over time
- B. The vehicle should hold its 08:00 GNSS fix, since localization means reading GPS coordinates
- C. Aligning live LiDAR scans against the map can correct the drift that builds up in the tunnel
- D. If two tunnel bays matched the scan equally well, an EKF could carry both position hypotheses at once
- **Answer:** `A, C` — IMU and wheel odometry provide high-rate dead reckoning that drifts over time, while live LiDAR map matching corrects that drift in the tunnel; an EKF cannot hold multiple hypotheses.

### Masterclass 4: Autonomous Navigation Technologies - Subjective (`subjective`)

1. Problem Statement:

Your task: Draft a navigation design plan for a stadium delivery robot, choosing one method for each layer of its navigation stack.

You are a robotics engineer at a cricket stadium. The robot carries water to batsmen and bowlers, and supplies during medical emergencies. Your plan must name each choice and give one reason tied to the robot profile below.

2. Approach:

Read the robot profile and note which conditions affect each layer of the stack.

Pick the sensors for perception, including one for short-range detection near people.

Choose a map type and a localization filter, and say why the filter fits the profile.

Choose a global planner for the route and a local planner for avoiding moving people.

Describe what the robot should do when GNSS or a sensor stops working.

Write each choice as a labelled block with the method and one reason.

3. Expected Output:

Robot profile (your input):

Map: a LiDAR map of the playing field and the players' tunnels was built in advance.

GNSS (global navigation satellite system, which gives global position): works on the open field but drops inside the tunnels.

On board: wheel odometry, an IMU (inertial measurement unit), LiDAR, cameras and ultrasonic sensors.

Layout: two tunnel entrances on opposite sides look almost identical in LiDAR scans.

People: ground staff and players walk across the robot's path without warning.

Speed: the robot must reach a player quickly but pass people slowly and safely.

Requests: the start point and goal change with each request, but all stay inside the mapped stadium.

Expected output: one labelled block per layer, in plain lines and bullets. Here is the Control block, already filled to show the format:

Control
- Choice: Pure pursuit for steering, PID for speed
- Reason: Pure pursuit steers toward a look-ahead point on the path. PID tracks a lower target speed near people.

4. Starter Code:

Use this structure for your answer:

Stadium robot navigation plan

Sensors
- Choice: [sensors you will use]
- Reason: [what each one adds for this robot]

Map type
- Choice: [map type or types]
- Reason: [why it fits the stadium]

Localization filter
- Choice: [filter]
- Reason: [link it to the robot profile]

Global planner
- Choice: [algorithm]
- Reason: [why it suits the stadium route]

Local planner and obstacle avoidance
- Choice: [approach]
- Reason: [how it handles people crossing the path]

Control
- Choice: Pure pursuit for steering, PID for speed
- Reason: Pure pursuit steers toward a look-ahead point on the path. PID tracks a lower target speed near people.

Fallback when GNSS or a sensor fails
- Choice: [what the robot does]
- Reason: [why this keeps people safe]

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #31 (Part 2) — Academic Session 24 - Building a Complete ML Pipeline (`2026-11-29`)

### Building a Complete ML Pipeline - Objective (`objective`)

**Q1 (mcq):** A bank has lent money to many customers, and defaults are common. A data scientist receives a labelled dataset of past customers, where each row records whether that customer repaid or did not repay. The bank wants a system that predicts this outcome for a new applicant.
Which problem type should the data scientist frame this as?
- A. Unsupervised learning, because the model must discover repayment groups
- B. Supervised binary classification, because labels have two outcomes
- C. Supervised regression, because the model outputs a repayment amount
- D. Multi-class classification, because many customers have defaulted
- **Answer:** `B` — Predicting whether a customer repaid or did not repay using labeled historical data is a supervised binary classification problem.

**Q2 (mcq):** A data analyst one-hot encodes a Branch column with pd.get_dummies(df, columns=['Branch'], dtype=int). The column holds five rows:
Row	Branch
0	ECE
1	IT
2	IT
3	CSE
4	ECE
Which values, from row 0 to row 4, appear in the new Branch_IT column?
- A. 1, 0, 0, 0, 1
- B. 0, 0, 0, 1, 0
- C. 0, 1, 1, 0, 1
- D. 0, 1, 1, 0, 0
- **Answer:** `D` — Rows 1 and 2 have Branch = IT while rows 0, 3, and 4 do not, producing [0, 1, 1, 0, 0] in Branch_IT.

**Q3 (mcq):** A junior data analyst runs df.isnull().sum() on a six-row dataset. The data has no outliers, and the three gaps sit in three different rows:
Row	Age	StudyHours	Score
0	21	4	68
1	NaN	6	74
2	23	5	71
3	22	NaN	65
4	24	7	NaN
5	20	3	60
Which way of handling the missing values should the analyst choose?
- A. Fill each gap with its column mean using fillna(), keeping all six rows
- B. Drop every row with a gap using dropna(), since three rows remain clean
- C. Fill each gap with 0 using fillna(), since zero means the value is absent
- D. Drop the three columns that contain gaps, since rows must stay complete
- **Answer:** `A` — With only 6 rows and no outliers, mean imputation via fillna() preserves all rows without distorting distributions with zeros or dropping half the dataset.

**Q4 (mcq):** An HR data analyst has experience (years) and salary (rupees) on very different scales. The analyst runs:
from sklearn.preprocessing import StandardScaler
data = [[2, 300000], [5, 650000], [9, 1200000], [14, 1800000]]
scaler = StandardScaler()
new_values = scaler.fit_transform(data)
Which description of new_values is correct?
- A. A DataFrame of shape (4, 2) whose column means are about 0
- B. A NumPy array of shape (2, 4) whose column means are about 0
- C. A NumPy array of shape (4, 2) whose column means are about 0
- D. A NumPy array of shape (4, 2) whose column means are about 1
- **Answer:** `C` — StandardScaler.fit_transform returns a NumPy array of shape (4, 2) with standardized columns whose means are approximately 0.

**Q5 (mcq):** A machine learning engineer is building one complete, reusable object that scales the features and then trains a logistic regression model. Pipeline, StandardScaler and LogisticRegression are already imported from the right modules.
Which line builds the pipeline correctly?
- A. Pipeline([('scaler', StandardScaler), ('model', LogisticRegression)])
- B. Pipeline([('scaler', StandardScaler()), ('model', LogisticRegression())])
- C. Pipeline([(StandardScaler(), 'scaler'), (LogisticRegression(), 'model')])
- D. Pipeline({'scaler': StandardScaler(), 'model': LogisticRegression()})
- **Answer:** `B` — Scikit-learn Pipeline expects a list of (name, instantiated_estimator) tuples: Pipeline([('scaler', StandardScaler()), ('model', LogisticRegression())]).

**Q6 (nat):** A credit-risk analyst tests a loan-default model and gets these confusion-matrix counts on the test set:
Count	Value
True positives (TP)	42
True negatives (TN)	38
False positives (FP)	14
False negatives (FN)	6
Rounded to 2 decimal places, what is the model's precision?
- **Answer:** `0.75` — Precision = TP / (TP + FP) = 42 / (42 + 14) = 42 / 56 = 0.75.

**Q7 (multi):** An ML engineer keeps a notebook where missing values are filled with fillna(), Branch is encoded with get_dummies() and the features are rescaled with StandardScaler, each in its own cell. Every week a fresh batch of applicant data arrives and needs the same treatment before the model can score it.
Which statements describe genuine problems with this setup?
- A. Each step stores its own result, so many preprocessing objects must be managed
- B. Running steps separately stops one-hot encoding from working on text columns
- C. The same preprocessing must be run again on the test data and on new data
- D. Running steps separately makes StandardScaler change the shape of its output
- **Answer:** `A, C` — Separate notebook cells require managing multiple standalone preprocessing objects and manually repeating identical transformations on test and incoming weekly batches.

**Q8 (multi):** A backend engineer copies this script into a service, and it fails before training starts:
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import LogisticRegression
pipeline = Pipeline([
    ('scaler', StandardScaler),
    ('model', LogisticRegression())
])
Which changes would fix the errors in this script?
- A. Rename the step 'model' to 'estimator', the name Pipeline requires
- B. Import LogisticRegression from sklearn.linear_model instead
- C. Replace the pipeline with separate fit_transform() calls per step
- D. Pass StandardScaler() with parentheses so the step holds an object
- **Answer:** `B, D` — LogisticRegression must be imported from sklearn.linear_model (not sklearn.metrics), and StandardScaler() must be instantiated with parentheses.

**Q9 (multi):** A senior data scientist at a telecom company has 400 customer records and a pipeline that scales the features and then fits a logistic regression model. The script is:
from sklearn.model_selection import train_test_split
from sklearn.metrics import precision_score
X = df[['Tenure', 'MonthlySpend', 'SupportCalls']]
y = df['Churned']
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=7
)
pipeline.fit(X_train, y_train)
y_pred = pipeline.predict(X_test)
precision = precision_score(y_test, y_pred)
Which conclusions about this script are correct?
- A. X_test holds 120 rows and X_train holds 280 rows of the 400 records
- B. Keeping random_state=7 fixed makes the split repeat exactly on every rerun
- C. Reporting recall instead requires computing TP and FN by hand from y_pred
- D. precision_score receives the true labels first, then the predicted labels
- **Answer:** `A, B, D` — With 400 rows and test_size=0.3, X_test has 120 rows and X_train has 280; fixed random_state=7 ensures repeatability, and precision_score takes (y_true, y_pred).

**Q10 (multi):** An analytics lead at a retail chain plans two models and writes down their targets:
Task	What the model predicts	Example target values
Task 1	Next month's revenue per store	412500, 389000, 455750
Task 2	Whether a customer will churn	Yes, No
The lead also plans on building a complete scikit-learn pipeline that wraps preprocessing and training for each task.
Which statements should the lead accept as correct?
- A. Task 1 predicts a number, so MAE, MSE and RMSE are suitable metrics for it
- B. Data collection for both tasks should run as the first step inside Pipeline
- C. Task 2 has two outcomes, so precision, recall and F1 score can evaluate it
- D. Logistic regression suits Task 1 because its target is a numeric rupee value
- **Answer:** `A, C` — Task 1 is regression (evaluated with MAE, MSE, RMSE) and Task 2 is binary classification (evaluated with precision, recall, F1); Pipeline does not perform data collection.

### Building a Complete ML Pipeline - Subjective (`subjective`)

1. Problem Statement:

Your task: Write one Python script that preprocesses a student placement dataset and trains a scikit-learn Pipeline to predict placement.

You are a junior ML engineer at a training institute. The placement team now runs each preprocessing step in a separate notebook cell. They want one complete, repeatable script that also reports how well the model predicts placement.

2. Approach:

Fill the missing values in StudyHours, Attendance and PreviousMarks with each column's mean.

One-hot encode the Branch column with get_dummies(), using dtype=int so the new columns hold 1 and 0.

Separate the features X (every column except Placed) from the target y (Placed).

Split the data with train_test_split, using test_size=0.25 and random_state=42.

Build a Pipeline with a StandardScaler step and then a LogisticRegression step. Fit it on the training set and predict on the test set.

Print the six lines shown below, with each metric rounded to 2 decimal places. Use pandas and scikit-learn only.

3. Expected Output:

Sample input (12 rows). Schema: StudyHours (float), Attendance (float), PreviousMarks (float), Branch (text: CSE, IT or ECE), Placed (int: 1 = placed, 0 = not placed). NaN marks a missing value.

StudyHours,Attendance,PreviousMarks,Branch,Placed
2,60,55,IT,0
8,92,85,CSE,1
3,NaN,58,ECE,0
7,88,80,IT,1
NaN,70,62,CSE,0
9,95,90,ECE,1
1,55,50,CSE,0
6,85,NaN,IT,1
4,68,60,ECE,0
8,90,88,CSE,1
2,62,52,IT,0
7,86,82,ECE,1

Expected output for that input:

Missing values after filling: 0
Feature columns: ['StudyHours', 'Attendance', 'PreviousMarks', 'Branch_CSE', 'Branch_ECE', 'Branch_IT']
Train rows: 9 | Test rows: 3
Accuracy: 1.00
Precision: 1.00
Recall: 1.00

4. Starter Code:

import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, precision_score, recall_score

# The sample input is already filled in for you.
df = pd.DataFrame({
    'StudyHours': [2, 8, 3, 7, np.nan, 9, 1, 6, 4, 8, 2, 7],
    'Attendance': [60, 92, np.nan, 88, 70, 95, 55, 85, 68, 90, 62, 86],
    'PreviousMarks': [55, 85, 58, 80, 62, 90, 50, np.nan, 60, 88, 52, 82],
    'Branch': ['IT', 'CSE', 'ECE', 'IT', 'CSE', 'ECE', 'CSE', 'IT', 'ECE', 'CSE', 'IT', 'ECE'],
    'Placed': [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 1],
})

# TODO 1: fill the gaps in StudyHours, Attendance and PreviousMarks with each column's mean
# TODO 2: one-hot encode Branch with get_dummies (dtype=int)
# TODO 3: separate the features X from the target y (Placed)
# TODO 4: split with test_size=0.25 and random_state=42
# TODO 5: build the Pipeline (scaler, then model), fit it and predict on X_test
# TODO 6: print the six lines shown in Expected Output

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.


## Diary #32 (Part 2) — Revisiting Masterclass: Autonomous Navigation Technologies (`2026-12-04`)

### Revisiting Masterclass: Autonomous Navigation Technologies - Objective (`objective`)

**Q1 (mcq):** Speed of light c, travel time t:
Which expression gives the LiDAR distance to the reflecting surface?
- A. 2 × c × t
- B. 2 × t / c
- C. c × t / 2
- D. c / (2 × t)
- **Answer:** `C` — Because the laser pulse travels to the surface and back in total time t, the one-way distance is c * t / 2.

**Q2 (mcq):** A mapping engineer is choosing a map for an autonomous car in a city. The car must know where the stop lines and crosswalks are, and that it should give way to pedestrians first.
Which kind of map gives the car this information?
- A. An HD map, which records lanes, signs and rules
- B. An occupancy grid built with a 2D LiDAR
- C. A point cloud map built with a 3D LiDAR
- D. The odom frame, which tracks distance travelled
- **Answer:** `A` — An HD map encodes semantic road elements such as lanes, stop lines, crosswalks, traffic signs, and right-of-way rules.

**Q3 (mcq):** A sensor integration engineer mounts a LiDAR 1.5 meters ahead of a delivery robot's center, on its forward axis. The LiDAR reports an obstacle 6 meters straight ahead of the LiDAR.
How far ahead of the robot's center is the obstacle?
- A. 4.5 meters
- B. 6.0 meters
- C. 9.0 meters
- D. 7.5 meters
- **Answer:** `D` — Adding the LiDAR offset (1.5 m) to the measured obstacle distance ahead of the LiDAR (6.0 m) gives 7.5 m ahead of the robot center.

**Q4 (mcq):** An A* search runs with its heuristic removed.
Which search method does it turn into?
- A. RRT, a tree that sprouts random branches
- B. Dijkstra, spreading out in every direction
- C. Hybrid A*, the variant used in most robots
- D. DWA, a method used by local planners
- **Answer:** `B` — Removing the heuristic (setting h = 0) reduces A* to Dijkstra's algorithm, which expands uniformly by path cost g.

**Q5 (mcq):** A robotics team lead at a small autonomous shuttle startup is choosing how the shuttle will sense its surroundings. The team has a modest compute budget, no powerful GPU and very little recorded driving video.
Which sensing approach fits this team best?
- A. Camera-only, training a model on driving video so it learns to drive
- B. Camera-only, because fewer complex sensors make it easier to implement
- C. A roof-mounted 3D LiDAR with traditional robot-style navigation
- D. A vision-language-action model that turns video into driving actions
- **Answer:** `C` — A roof-mounted 3D LiDAR with a traditional modular navigation stack works well under modest compute without GPUs or large recorded driving video datasets.

**Q6 (nat):** A field robotics technician is checking the odometry that feeds a warehouse robot's navigation. The wheel encoder shows one wheel turning at 120 RPM (rotations per minute). The wheel radius is 0.15 meters, and the team uses π = 3.14.
Rounded to 2 decimal places, how many meters does the wheel roll in one minute?
- **Answer:** `113.04` — Distance per minute = 120 * (2 * pi * r) = 120 * 2 * 3.14 * 0.15 = 113.04 meters.

**Q7 (multi):** A navigation engineer is reviewing the publish rates set for a delivery robot's navigation stack. The configured rate for each layer is shown below.
Layer	Configured rate
Localization	100 Hz
Global planner	20 Hz
Local planner	15 Hz
Controller	5 Hz
Select all that apply: which configured rates fall outside the typical range for that layer?
- A. Localization at 100 Hz
- B. Global planner at 20 Hz
- C. Local planner at 15 Hz
- D. Controller at 5 Hz
- **Answer:** `B, D` — A global planner typically runs at ~0.5-5 Hz (20 Hz is unusually high) and a low-level controller typically runs at ~50-100+ Hz (5 Hz is too slow), while 100 Hz localization and 15 Hz local planning are typical.

**Q8 (multi):** A localization engineer is tuning how an autonomous test car keeps track of its position. The route has a sharp hairpin bend and a long tunnel with no GPS signal. In one test the car is also picked up and placed elsewhere on the map.
Select all that apply: which statements about the filters on this route are correct?
- A. A UKF suits the hairpin bend better than an EKF
- B. Fewer particles help the car find itself faster after it is moved
- C. A basic Kalman filter alone handles the hairpin bend well
- D. Inside the tunnel, uncertainty grows until GPS returns
- **Answer:** `A, D` — UKF handles nonlinearities like a sharp hairpin bend better than EKF (and linear KF fails), while uncertainty grows in a GPS-denied tunnel until GPS returns; relocalization needs more particles, not fewer.

**Q9 (multi):** A sensor fusion engineer is checking one update of an autonomous delivery van's Kalman filter. The van starts at the 40-meter mark on a straight road with fair confidence. The wheel encoders then say it drove 8 meters, and GPS now reports 50 meters.
Select all that apply: which statements about this update are correct?
- A. The blended estimate lands somewhere between 48 m and 50 m
- B. After the 8-meter drive, the filter is more confident than at the start
- C. On a slippery road, the blend should lean toward the 50 m GPS value
- D. Among tall buildings, the filter should drop the wheels and use only GPS
- **Answer:** `A, C` — The Kalman filter blends the 48 m odometry prediction and 50 m GPS measurement between 48 m and 50 m, leaning toward GPS when slippery roads increase wheel odometry uncertainty.

**Q10 (multi):** An autonomous navigation engineer is reviewing an autonomous car's test drive. The car must pass a parked van, then approach a zebra crossing where a person stands at the edge. The test settings are shown below.
Setting	Value
Local planner horizon	6 seconds
Planner safety margin	lowered from 1.0 m to 0.2 m
Select all that apply: which conclusions about this test drive are correct?
- A. The car can hold its speed at the crossing until the person steps onto it
- B. The 0.2 m margin can make the car pass very close to the van, or even hit it
- C. A 6-second horizon sits within the local planner's usual 2 to 8 second window
- D. MPC should predict the whole route at once, so it never has to correct its path
- **Answer:** `B, C` — Lowering the safety margin to 0.2 m risks colliding with or passing too close to the van, and a 6 s horizon is within the typical 2-8 s local planner window.

### Revisiting Masterclass: Autonomous Navigation Technologies - Subjective (`subjective`)

Problem Statement:

You are a perception engineer on an autonomous car team. A new LiDAR has just been mounted ahead of the car's center. Before the planner trusts it, you check a few readings by hand against obstacles whose map positions were surveyed. A wrong transform would put every obstacle in the wrong spot, and that error would travel down into planning and control.

Your task: Write a transform check sheet that converts three LiDAR readings into map coordinates and flags any that miss the surveyed position.

Show the working for every step. Use only the values given below.

Car pose and sensor setup:

The car center sits at (12, 8) in the map, in meters.

The heading θ is 90 degrees, so the car faces north. Angles are measured from the map's x-axis, which points east.

The LiDAR sits 0.5 meters ahead of the car center, on the car's forward axis.

In a LiDAR reading (lx, ly), lx is meters ahead and ly is meters to the side. Left is positive and right is negative.

For θ = 90 degrees, cos θ = 0 and sin θ = 1.

Transform steps for this LiDAR (all lengths in meters):

Car frame:   cx = lx + 0.5
             cy = ly
Rotation:    rx = cx·cos θ − cy·sin θ
             ry = cx·sin θ + cy·cos θ
Map frame:   mapX = carX + rx
             mapY = carY + ry

LiDAR readings with their surveyed map positions:

Reading	lx	ly	Surveyed map position
R1	4.0	0.0	(12.0, 12.5)
R2	2.5	1.0	(11.0, 11.0)
R3	6.0	-2.0	(10.0, 14.5)

Tasks:

Task 1: Move each reading into the car frame. Add the LiDAR offset to find cx and cy for R1, R2 and R3.

Task 2: Rotate by the heading. Work out rx and ry for each reading using θ = 90 degrees.

Task 3: Place each reading on the map. Add the car's map position to get mapX and mapY for each reading.

Task 4: Compare with the survey. Mark a reading PASS when both coordinates are within 0.5 meters of its surveyed position. Otherwise mark it FLAG.

Task 5: Explain any flag. In one or two sentences, name the likely cause of each flagged reading and why it matters for planning.

Bonus (Optional): Turn the car around. Redo R1 with the car facing west instead, where θ = 180 degrees, cos θ = −1 and sin θ = 0.

Output:

Your answer is one check sheet. It has a block of labelled lines for each reading, then one line explaining any flag.

Shape only, for a different situation:

Setup: car at (0, 0), heading 0 degrees (cos 0 = 1, sin 0 = 0), LiDAR 1 m ahead of center

R1 (lx = 3.0, ly = 1.0)
- Car frame: cx = 3.0 + 1 = 4.0, cy = 1.0
- Rotation: rx = 4.0 × 1 − 1.0 × 0 = 4.0, ry = 4.0 × 0 + 1.0 × 1 = 1.0
- Map position: (0 + 4.0, 0 + 1.0) = (4.0, 1.0)
- Surveyed: (4.0, 1.0)
- Check: PASS

Flag explanation: No reading was flagged.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code below.

Starter Code:

Setup: car at (12, 8), heading 90 degrees (cos 90 = 0, sin 90 = 1), LiDAR 0.5 m ahead of center

R1 (lx = 4.0, ly = 0.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (12.0, 12.5)
- Check: TODO

R2 (lx = 2.5, ly = 1.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (11.0, 11.0)
- Check: TODO

R3 (lx = 6.0, ly = -2.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (10.0, 14.5)
- Check: TODO

Flag explanation: TODO


## Diary #33 (Part 2) — Academic Session 25 - Module Wrap-up: Hands-On Predictive Modelling Practice (`2026-12-05`)

### Module Wrap-up: Hands-On Predictive Modelling Practice - Objective (`objective`)

**Q1 (mcq):** X = df.drop("placed", axis=1)
What does axis=1 tell drop to do in this line?
- A. Remove the first row of the data frame
- B. Keep only the placed column in the result
- C. Remove the placed column, not a row
- D. Remove every row with a missing value
- **Answer:** `C` — Passing axis=1 to df.drop tells pandas to drop the named column 'placed' rather than a row.

**Q2 (mcq):** A product manager at an online store lists four prediction tasks for the data team. The team wants to start with the task whose output is a definite category.
Which task is a classification problem?
- A. Predict whether an email is spam
- B. Predict the selling price of a house
- C. Predict next month's sales in rupees
- D. Predict tomorrow's temperature in a city
- **Answer:** `A` — Predicting whether an email is spam outputs a discrete category (spam or not spam), whereas house price, sales, and temperature are continuous regression targets.

**Q3 (mcq):** A junior data analyst loads a dataset into df with shape (50, 6). One of the six columns is the target placed, and the analyst builds X by dropping it. The split then uses test_size=0.2.
What does X_test.shape show after the split?
- A. (40, 5)
- B. (10, 6)
- C. (40, 6)
- D. (10, 5)
- **Answer:** `D` — Dropping the target leaves 5 feature columns, and test_size=0.2 on 50 rows yields 10 test rows, so X_test.shape is (10, 5).

**Q4 (mcq):** model.predict_proba(X_test) returns these rows:
[[0.30 0.70]
 [0.85 0.15]
 [0.45 0.55]]
Which list does model.predict(X_test) return for these rows?
- A. [0, 1, 0]
- B. [1, 0, 1]
- C. [1, 1, 0]
- D. [0, 0, 1]
- **Answer:** `B` — Class 1 probabilities (0.70, 0.15, 0.55) exceed 0.5 for rows 0 and 2 and fall below 0.5 for row 1, yielding predicted classes [1, 0, 1].

**Q5 (mcq):** A data analyst at a coaching institute has a data frame df with 18 feature columns and one target column, placed. The analyst wants X to hold every column except the target. Typing all 18 feature names would be slow and could cause spelling mistakes.
Which line builds the feature set X the right way?
- A. X = df.drop("placed", axis=0)
- B. X = df.drop("study_hours", axis=1)
- C. X = df.drop("placed", axis=1)
- D. y = df.drop("placed", axis=1)
- **Answer:** `C` — X = df.drop('placed', axis=1) drops only the target column 'placed' and keeps all 18 feature columns in X.

**Q6 (nat):** A machine learning engineer at a college tests a placement model on 8 students. The list y_test holds the actual results. The list y_pred holds the model's predictions, where 1 means placed and 0 means not placed.
Student	Actual (y_test)	Predicted (y_pred)
1	1	1
2	0	0
3	1	0
4	1	1
5	0	0
6	1	1
7	0	1
8	0	0
Rounded to 2 decimal places, what value does accuracy_score(y_test, y_pred) return?
- **Answer:** `0.75` — Six of the 8 predictions match y_test (students 1, 2, 4, 5, 6, 8), so accuracy_score is 6 / 8 = 0.75.

**Q7 (multi):** A data analyst at a college receives a new placement data frame df with 200 rows. Before any modelling, the analyst runs a few basic checks to find missing values and column types.
Select all that apply: which statements about these exploration calls are true?
- A. df.isnull().sum() returns the number of missing values in each column
- B. df.describe() reports a count for each column that includes null values
- C. df.shape returns the first five rows together with the column count
- D. df.info() lists each column's non-null count and its data type
- **Answer:** `A, D` — df.isnull().sum() counts missing values per column and df.info() shows non-null counts and dtypes, whereas describe() excludes nulls in count and shape returns (rows, cols).

**Q8 (multi):** A data scientist at a training institute has 40 student rows, with 24 placed (class 1) and 16 not placed (class 0). The data scientist splits the data with this call:
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=7, stratify=y
)
Select all that apply: which statements about this split are true?
- A. The training set gets 25% of the rows, which is 10 rows
- B. Running it again with random_state=7 gives the same split
- C. The test set keeps the 60:40 class ratio of the full data
- D. The value 7 must be changed to 42, the required seed value
- **Answer:** `B, C` — Fixing random_state=7 ensures reproducible splits and stratify=y preserves the 60:40 class ratio in the test set (which gets 25% = 10 rows).

**Q9 (multi):** A data scientist at an online learning platform builds a predictive model of whether a learner completes a course. The data frame df has 60 rows and 6 columns: 5 features plus the target completed, where 1 means completed and 0 means not. A count plot of completed shows 27 zeros and 33 ones. The split uses test_size=0.25 and stratify=y.
Select all that apply: which statements are correct for this project?
- A. X_train.shape is (45, 5) after dropping the target and splitting
- B. Linear regression fits best here, since the target column holds numbers
- C. The bars of 27 and 33 add up to 60 rows, which validates the count plot
- D. A logistic regression model's coef_ would hold 5 values, one per feature
- **Answer:** `A, C, D` — 75% of 60 rows with 5 features gives X_train.shape = (45, 5), 27 + 33 = 60 validates the count plot, and logistic regression coef_ stores 5 feature weights (linear regression is inappropriate for binary classification).

**Q10 (multi):** An analytics lead at a telecom company reviews a churn model, where 1 means the customer left and 0 means they stayed. For 5 test customers, predict_proba(X_test) and y_test give these values:
Row	Class 0 probability	Class 1 probability	Actual (y_test)
1	0.62	0.38	0
2	0.20	0.80	1
3	0.55	0.45	1
4	0.10	0.90	1
5	0.70	0.30	0
Select all that apply: which statements about this model's output are true?
- A. predict_proba(X_test)[:, 1] gives 0.62, 0.80, 0.55, 0.90 and 0.70
- B. accuracy_score(y_test, y_pred) returns 0.8 for these 5 rows
- C. Precision and recall are learned parameters, stored next to coef_
- D. Row 3 is predicted as class 0, even though its actual value is 1
- **Answer:** `B, D` — Row 3 has P(class 0) = 0.55 > 0.45 so it is predicted as 0 despite actual 1, making 4 of 5 predictions correct for an accuracy of 0.8; predict_proba[:, 1] gives [0.38, 0.80, 0.45, 0.90, 0.30].

### Module Wrap-up: Hands-On Predictive Modelling Practice - Subjective (`subjective`)

Problem Statement:

You are a junior data scientist at a college placement cell. The cell keeps past records of study hours, attendance, previous marks, internships and whether each student was placed. The placement officer wants a predictive model that flags students likely to be placed, so others get support early. Before anyone relies on it, the team needs proof of how often it is right on students it has never seen.

Your task: Complete the Python program that trains a logistic regression model to predict placement and reports its test accuracy.

Use the 20 records already typed into the Starter Code. Use Pandas and scikit-learn only.

Columns in the data dictionary, all whole numbers:

study_hours: hours the student studied.

attendance: the student's attendance in percent.

previous_marks: the student's earlier marks.

internship: 1 means the student did an internship, 0 means no.

placed: the target, where 1 means placed and 0 means not placed.

Key Terms:

X and y: the features and the target that you build in Task 1.

results: the data frame you build in Task 4, with the columns actual, predicted and correct.

accuracy: the share of test predictions the model gets right, which you compute in Task 5.

Tasks:

Task 1: Separate the features and the target. Put the four feature columns in X and the placed column in y. Remove the target column instead of typing every feature name.

Task 2: Split the data into training and testing sets. Keep 20% of the rows for testing, use a random state of 42, and stratify on y. Print both feature shapes with the labels shown under Output.

Task 3: Train a logistic regression model. Create the model with its default settings and train it on the training data only.

Task 4: Predict and compare. Predict the placement of the test students. Build results with the actual values, the predicted values and a correct column that is True when they match, then print it.

Task 5: Measure the accuracy. Compute the test accuracy and print it rounded to 2 decimal places, after the label Accuracy:.

Bonus (Optional): Score two new students. Print the placement probability, rounded to 2 decimal places, for two new students. The first studied 5 hours with 78 attendance, 70 previous marks and an internship. The second studied 4 hours with 70 attendance, 64 previous marks and no internship.

Output:

Your answer is the completed Python program. When it runs, it prints the two shapes, the results data frame and the accuracy.

Expected output for the sample input:

Training shape: (16, 4)
Testing shape: (4, 4)
    actual  predicted  correct
14       0          1    False
6        0          0     True
5        1          1     True
11       1          1     True
Accuracy: 0.75

Why: the student at index 14 was not placed but is predicted as placed, so 3 of the 4 test predictions are right.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code below.

Starter Code:

import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

data = {
    "study_hours":    [2, 7, 4, 8, 1, 6, 3, 9, 5, 7, 2, 8, 4, 6, 7, 9, 5, 1, 6, 4],
    "attendance":     [60, 88, 72, 91, 55, 85, 65, 95, 78, 70, 62, 89, 74, 82, 86, 93, 80, 58, 76, 66],
    "previous_marks": [52, 81, 64, 86, 48, 77, 58, 90, 70, 74, 55, 84, 61, 79, 80, 88, 72, 50, 69, 63],
    "internship":     [0, 1, 0, 1, 0, 1, 0, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1, 0],
    "placed":         [0, 1, 0, 1, 0, 1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 1, 1, 0, 0, 0],
}
df = pd.DataFrame(data)

# TODO: Task 1 - build X (the four features) and y (the placed column).

# TODO: Task 2 - split with 20% for testing, random state 42, stratify on y,
#       then print "Training shape:" and "Testing shape:" with the feature shapes.

# TODO: Task 3 - create a logistic regression model and train it on the training data.

# TODO: Task 4 - predict on the test features, build results with actual,
#       predicted and correct columns, and print results.

# TODO: Task 5 - compute the accuracy and print "Accuracy:" with it rounded to 2 places.
