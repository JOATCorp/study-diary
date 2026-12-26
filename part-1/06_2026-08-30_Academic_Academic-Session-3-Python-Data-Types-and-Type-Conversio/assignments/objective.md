# Python Data Types and Type Conversion - Objective

- **Assignment ID:** `82826`
- **Lecture:** Academic Session 3 - Python Data Types and Type Conversion
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A DevOps engineer is writing a quick sanity check and evaluates the following expression in a Python shell: print(3 % 7).

What value does this expression print?
7, because the divisor is what gets returned when the dividend is the smaller number.
0, because 3 // 7 (floor division) evaluates to 0 first, and that becomes the printed result.
3, because when the number being divided is smaller than the divisor, the entire dividend becomes the remainder.
0.428571..., because 3 / 7 (true division) is what the modulo operator actually returns.

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
"A learner wrote the following code to find the larger of two numbers, A and B:

if A > B:
    print(A)
else:
    print(B)

They test it with A = 6 and B = 6. The output is 6, which looks correct — but an instructor still flags the code as having a hidden problem.
What is the issue with this code?"
The code is fully correct as written, because it happens to output the right value of 6 for this particular test case, and no further condition is ever needed for any pair of inputs.
The comparison operator `>` should simply be replaced everywhere with `>=`, so that the `if` branch executes instead of the `else` branch whenever the two values are equal.
When `A` and `B` are equal, the code falls into the `else` branch and prints `B`, silently treating equality as "B is greater" instead of reporting it, even though the number printed is correct here.
The code will throw a runtime error and crash immediately whenever `A` and `B` happen to be exactly equal to one another, without printing anything at all.

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A team lead is training new engineers on elif-based conditional chains and lists several claims about the general pattern if <cond1>: A  elif <cond2>: B  else: C.

Which of the following claims about this pattern are correct?
`<cond2>` is evaluated on every single run of the chain, regardless of whether `<cond1>` has already evaluated to true or false.
If `<cond1>` evaluates to true, `<cond2>` is never evaluated at all, even when `<cond2>` would also have been true.
This pattern always requires at least one `elif` branch between the `if` and the `else`; zero `elif` branches is not allowed.
The `else` block executes only when both `<cond1>` and `<cond2>` have evaluated to false, with neither one ever matching.

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A site reliability engineer is classifying shipment weights into three non-overlapping bands — "light" for under 10kg, "medium" for 10 to 50kg inclusive, and "heavy" for above 50kg — and wants a conditional structure that avoids unnecessary checks once a matching band is found.

Which implementation should the engineer choose?
A single `if`/`elif`/`else` chain, ordered low to high, dropping the lower bound once the chain already guarantees it.
Three independent `if` statements, each checking its own weight range on every run, with no `elif` connecting any of them together.
A single `if` statement nested three levels deep, with no `elif` branch and no `else` fallback anywhere in the structure.
Three independent `if` statements, each condition combined with `and` to double-check the boundaries of the adjacent bands as well, just in case.

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
An engineering manager is simplifying an elif chain that classifies employee tenure (in years) into bands: below 2 years is "junior", 2 to 5 years inclusive is "mid", and above 5 years is "senior". The original, explicit code is:

if years < 2:
    level = "junior"
elif years >= 2 and years <= 5:
    level = "mid"
else:
    level = "senior"

Which of the following changes to the middle condition preserve the original behavior for every possible value of years?
Leaving the middle condition exactly as `years >= 2 and years <= 5:`, unchanged from the original chain.
Rewriting the middle condition as `elif years >= 2:`, dropping the upper bound instead of the lower one.
Rewriting the middle condition as `elif years <= 5:`, since reaching that `elif` already guarantees `years >= 2` is true.
Rewriting the `if` line to `if years <= 2:`, while leaving the middle condition as `years >= 2 and years <= 5:` unchanged.

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst is reviewing two versions of the same classification logic before a code review. Both versions are run with score = 40.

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
Version 1 evaluates all three independent `if` conditions on every run even after one has matched, while Version 2 stops checking once a condition is found true.
Version 1 and Version 2 differ in printed output for some values of `score`, because independent `if` statements cannot express the exact same ranges the way `elif` does here.
Version 2 raises a syntax error because dropping the lower bound in its `elif` condition leaves part of the intended range completely unchecked.
Version 1 is invalid Python because a sequence of independent `if` statements always needs a trailing `else` block at its very end.

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A platform engineer wrote the following order-sensitive conditional (elif) chain to classify integers by divisibility by 4 and 6:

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
For `number = 8`, the code prints "not divisible by 4 or 6", even though 8 is divisible by 4.
For `number = 12`, the code prints "divisible by only 4", which is factually incorrect because 12 is divisible by both 4 and 6.
For `number = 18`, the code prints "divisible by only 6", which is the factually correct classification for 18.
For `number = 7`, the code prints "not divisible by 4 or 6", which is the correct classification.

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A quality-assurance engineer runs the following snippet:

x = 2 ** 4
if x > 20:
    print("A")
elif x > 10:
    print("B")
else:
    print("C")

What does this program print?
The program prints "A", since `2 ** 4` is already greater than 20 before any other condition is checked.
The program prints "C", since neither the `if` condition nor the `elif` condition ever evaluates to true here.
The program prints both "B" and "C", since two separate branches of the chain end up matching at once.
The program prints "B", since `2 ** 4` is greater than 10 but not greater than 20, so the `elif` branch runs.

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A junior engineer wrote the following program to assign a shipping tier and print a remainder check for an order:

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
For `order_value = 45`, the program prints `bronze 3`, since neither `order_value > 100` nor `order_value > 50` is true, and `45 % 7` leaves a remainder of 3.
For `order_value = 3`, the program prints `bronze 3`, because when the dividend (3) is smaller than the divisor (7), the entire dividend becomes the remainder.
For `order_value = 120`, the program prints `gold 1`, because the `elif order_value > 50` branch is checked and found true before the `if` branch ever runs.
Replacing `if order_value > 100:` with `if order_value = 100:` would still correctly check whether `order_value` equals 100, since `=` and `==` behave identically inside a condition.

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is mentoring a new teammate on Python control flow and wants to explain how an elif condition behaves inside a conditional chain such as if <cond1>: ... elif <cond2>: ... else: ....

Which statement correctly describes how an elif condition is evaluated?
Every `elif` condition in a chain is checked on each run, and the first true block found is the one that overrides any earlier match, regardless of order.
An `elif` condition is checked only if every condition above it in the same chain — the `if` and any earlier `elif` — has already evaluated to false.
An `elif` behaves exactly like an independent `if` statement, so every `elif` condition in the chain runs its own check no matter what happened earlier.
An `elif` requires a matching `else` at the end of its chain, and without that trailing `else` present the whole chain simply fails to run at all.

---
