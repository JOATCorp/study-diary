# 11. Tutorial Session

- **Session ID:** `165901`
- **Date & Time:** 8 Sept 2026, 8:00 pm – 9:00 pm (`2026-09-08`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-1 (`recommended`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Overview of Loops in Python

This lecture focuses on one of the prominent topics in Python programming: loops. The session covers the fundamental concepts of loops, their types, differences between them, and practical applications through hands-on examples and a quiz.

## Types of Loops

Python has two main types of loops:

- **For Loop**: Used when you know the exact number of iterations required
- **While Loop**: Used when you don't know the exact number of iterations but know the stopping condition

## Key Difference: For Loop vs While Loop

The fundamental distinction between these two loop types can be understood through real-world scenarios:

- **For Loop**: Similar to a punishment where a student must write homework exactly 10 times. The number of repetitions is known beforehand. For example, running around a ground for 10 complete rounds means you know exactly when to stop.

- **While Loop**: Similar to being asked to write until the teacher returns to class. You don't know the exact number of times you need to repeat the task, but you know the condition to stop. For example, running for one hour means the duration is fixed, but the number of rounds depends on speed.

**Rule of Thumb**: Use `for` loop when you know the number of iterations; use `while` loop when you know the stopping condition.

## Range Function

- **Purpose**: Generates a sequence of numbers without manually writing each one
- **Syntax**: `range(start, stop, step)`
- **Key Points**:
  - The ending number is always excluded
  - For `range(100)`, numbers start from 0 to 99
  - For `range(1, 100)`, numbers start from 1 to 99
  - The step parameter allows skipping numbers (e.g., `range(1, 21, 2)` generates odd numbers)

## For Loop Structure

```python
for i in range(1, 101):
    print(i)
```

- `i` is a temporary variable that changes with each iteration
- Always end with a colon `:`
- Indentation is crucial for code inside the loop

## While Loop Structure

```python
i = 1
while i < 21:
    print(i)
    i = i + 1
```

- Must initialize the variable before the loop
- Requires an explicit condition for stopping
- **Critical**: Must include an increment/decrement statement (`i = i + 1`), otherwise the loop becomes infinite
- Always end the condition line with a colon `:`

## Importance of Increment/Decrement in While Loops

- Without incrementing or decrementing the loop variable, the loop will run infinitely
- Each iteration must modify the loop variable to eventually reach the stopping condition
- Example: If using `i = i - 1`, the loop will never reach a higher number and will run infinitely

## Practical Example: Printing Odd Numbers from 1 to 20

**Using For Loop**:
```python
for i in range(1, 21, 2):
    print(i)
```

**Using While Loop**:
```python
i = 1
while i < 21:
    print(i)
    i = i + 2
```

## Using Else with Loops

- An `else` block can be attached to both `for` and `while` loops
- The `else` block executes when the loop completes normally (without encountering a `break` statement)
- The `else` block is independent and not required to be inside the loop

## Integration of Loops with Conditional Statements

- Loops and conditional statements (if-else) are often used together in real-world applications
- Conditions can be placed inside loops to control the flow of execution
- This combination allows for more complex and practical programming scenarios

## Stopping Infinite Loops

- If an infinite loop accidentally runs, press the stop/interrupt button in the IDE to terminate execution
- Control flow statements like `break`, `continue`, and `pass` are used to control loop behavior (covered in upcoming sessions)

## Key Takeaways

- Choose `for` loops when the number of iterations is known
- Choose `while` loops when only the stopping condition is known
- Always increment/decrement loop variables in `while` loops to avoid infinite loops
- The `range()` function is essential for `for` loops and always excludes the ending number
- Loops can be combined with conditional statements for more complex logic
- Understanding when and how to use each loop type is crucial for interview questions and practical programming
