# Python Control Flow - Conditionals and Loops - Objective

- **Assignment ID:** `83161`
- **Lecture:** Academic Session 4 - Python Control Flow - Conditionals and Loops
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst is reviewing three snippets submitted by trainees, all intended to print the even numbers from 1 to 10.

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
Snippet 1, the while-loop version
Snippet 2, the range-with-modulo version
Snippet 3, the range-with-step-of-2 version
None of the three snippets are correct

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager preparing a live demo asks a developer to make two log codes print on a single line instead of stacked on separate lines:

print(101, end=' ')
print(202)

What output does this code produce?
101 then 202, printed on two separate lines
101202, printed with no space in between
A blank line printed before 101 202
101 202, printed on one line, space-separated

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst needs a for loop with print(i) in its body to print every multiple of 3 from 3 through 30, inclusive, and nothing else.

Which range() call produces exactly that sequence?
range(3, 31, 3)
range(3, 30, 3)
range(3, 34, 3)
range(0, 30, 3)

---

## Question 4 (`Multi-Select`)

Multi Select: Select all correct options
A DevOps engineer is reviewing the behavior of the range() function before writing an on-call script.

Which of the following statements about range() are correct?
`range()` cannot accept a negative step value to count downward
`range(start, end, step)` always requires all three arguments to be given
The end argument passed to `range()` is excluded from the sequence
`range(7)` starts at 0 and stops before 7, using a default step of 1

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
A product manager is reviewing the following snippet used to tag qualifying batch IDs in a log line:

for i in range(15, 25):
    if i % 3 == 0:
        print(i, end='|')

Which of the following statements about this snippet's behavior are correct?
The output is `15|18|21|24|`, with a trailing pipe and no newline
`range(15, 24)` instead of `range(15, 25)` would still include 24
The loop checks 10 numbers, 4 of which satisfy the modulo test
Removing `end='|'` prints each qualifying number on its own line

---

## Question 6 (`Multi-Select`)

Multi Select: Select all correct options
A backend engineer is reviewing the following snippet, which is meant to print the squares of 3 through 9:

for i in range(3, 10):
    print(i * i)

A teammate reviewing the snippet raises four claims about whether it behaves as intended.

Which of these claims hold up?
`range(3, 10)` already covers the value 10, so no range change is needed
This prints the squares of 3 through 9: 9, 16, 25, 36, 49, 64, 81
Replacing `i * i` with `i ** 2` produces the same output values
An equivalent `while` loop needs `i = 3`, `i <= 9`, and `i += 1` as steps

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A DevOps engineer writes a script intended to print internal port numbers 3 through 9, inclusive:

for port in range(3, 9):
    print(port)

A teammate warns that this loop won't print the range the engineer expects. Which sequence of values does it actually print?
Ports 3, 4, 5, 6, and 7
Ports 4, 5, 6, 7, 8, and 9
Ports 3, 4, 5, 6, 7, and 8
Ports 3, 4, 5, 6, 7, 8, and 9

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst writes the following code to classify a sensor reading:

if 7 < 3:
    print("Low")
elif 7 == 7:
    print("Medium")
else:
    print("High")

What does this code print?
The output is "Low", because the first condition is true
The output is "Medium", the first true branch in the chain
The output is "High", because every earlier condition is false
Nothing prints, because two conditions in the chain are true

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is mentoring a new hire whose custom loop keeps running forever. While reviewing the code together, the engineer points out that every loop needs three specific parts to run correctly and eventually stop.

Which three components must every loop include?
Initialization, condition, and updation
Declaration, iteration, and termination
Assignment, comparison, and increment only
A starting value, an ending value, and print

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer's script hangs and has to be killed manually:

count = 5
while count > 0:
    print(count)
    count = count

Why does this loop never terminate, and what is the minimal fix?
Use `count >= 0` instead of `count > 0` as the condition
`count = count` never updates `count`; fix it to `count -= 1`
`while` loops cannot contain a `print()` statement in their body
Start `count` at 0 instead of 5, since 5 is too large a start

---
