# Python Basics - Variables and Data Types - Objective

- **Assignment ID:** `82779`
- **Lecture:** Academic Session 2 - Python Basics - Variables and Data Types
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`Multi-Select`)

Multi Select: Select all correct options
An engineering manager is auditing four independent Python snippets for a training exercise:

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
Snippet 2 prints `15` (integer conversion and addition)
Snippet 3 prints `True` (uppercase `E` in lowercase-only string)
Snippet 1 prints `15` (numeric addition of strings)
Snippet 4 prints `15` (exponentiation and modulus)

---

## Question 2 (`Multi-Select`)

Multi Select: Select all correct options
A frontend developer is validating the conditional logic of a form-checking script and needs to know which comparison expressions evaluate to True.

7 <= 7
9 > 10
3 >= 2
6 != 6

Which of these expressions evaluate to True?
`7 <= 7`
`9 > 10`
`3 >= 2`
`6 != 6`

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer is auditing type-casting and floor-division behavior before writing a report, using these four expressions: int(7.9), int(-6.8), -13 // 4, and -13 // 5. The engineer evaluates the following claims about what each expression evaluates to.

Which of these claims are correct?
`int(7.9)` gives `8` by rounding to the nearest whole number
`int(-6.8)` gives `-6` via truncation toward zero (not flooring)
`-13 // 4` gives `-3` by dropping the decimal part
`-13 // 5` gives `-3` via floor to the largest integer ≤ result

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is reviewing a teammate's code and must flag any variable name that breaks Python's naming rules before the code is merged. The candidate names are:

market@share
1stQuarter
customer-id
customerID

Which one of these names follows Python's variable naming rules?
`market@share`
`1stQuarter`
`customer-id`
`customerID`

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
A QA engineer is reviewing conditional test assertions built from logical operators and needs to identify which of the following evaluate to True.

(6 > 2) and (1 > 5)
not (2 > 9)
(6 > 2) or (1 > 5)
not (3 == 3)

Which of these expressions evaluate to True?
`(6 > 2) and (1 > 5)` — and requires all true
`not (2 > 9)` — negation flips false
`(6 > 2) or (1 > 5)` — or needs one true
`not (3 == 3)` — negation flips true

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A DevOps engineer is tracing through the following compound-assignment sequence to debug a monitoring script:

x = 8
x = x - 3
x -= 4
x *= 2
x /= 4
print(x)

What value does this script print?
Integer `0`
Float `1.0`
Float `0.5`
Integer `2`

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior developer is exploring Python's type() function to understand how values are categorized before writing a data-validation script. They run the following four lines in a Python shell:

type(True)
type("True")
type(1)
type(1.0)

Which option correctly lists the four results in order?
`str`, `bool`, `int`, `float`
`bool`, `str`, `int`, `float`
`bool`, `bool`, `int`, `float`
`bool`, `str`, `float`, `int`

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager is testing a script that is supposed to add two numbers entered by the user. The script reads both values with input() and adds them directly, with no casting: n1 = input(), n2 = input(), print(n1 + n2). During testing, the manager enters 7 at the first prompt and 8 at the second.

What does the script print?
`15` (numeric addition)
`7.8` (decimal output)
`78` (string concatenation)
A `TypeError` exception

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A mobile app developer is writing a script that reads a package's weight from the user, must support decimal weights such as 2.5, and then prints double the weight.

Which casting approach should the developer use when reading the weight?
Cast the input with `int()` to match the age-calculator pattern for whole numbers
Cast the input with `float()` to match the rectangle-area pattern for decimals
Skip casting entirely; `input()` already returns numeric values ready for arithmetic
Cast with `int()` first, then multiply the resulting string by 2 as a workaround

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst is reviewing floor-division behavior for negative numbers before writing a report. They evaluate the following four expressions in Python:

-15 // 4
-15 // 5
17 // 4
-17 // 4

Which option correctly matches what Python actually returns for these four expressions, in order?
`-4`, `-3`, `4`, `-5`
`-3`, `-3`, `4`, `-4`
`-4`, `-3`, `4`, `-4`
`-3`, `-3`, `4`, `-5`

---
