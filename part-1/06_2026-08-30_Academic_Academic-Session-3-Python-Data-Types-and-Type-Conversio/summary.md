# 06. Academic Session 3 - Python Data Types and Type Conversion

- **Session ID:** `165896`
- **Date & Time:** 30 Aug 2026, 2:00 pm – 4:00 pm (`2026-08-30`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/132uUhWHUvixmZr2sLEfzfSs_MOIdli5i?usp=sharing

---

## Official LMS AI Summary

### Third Lecture on Python Operators and Conditional Statements

## Overview
This lecture continues from the previous session and focuses on reinforcing operator concepts and introducing conditional statements (if-else structures) for controlling program flow based on specific conditions.

---

## Recap of Previous Session: Arithmetic and Comparison Operators

### Arithmetic Operators
- **Basic Operations**: Addition (+), subtraction (-), multiplication (*), and division (/)
- **Floor Division**: Double forward slash (//) returns the floor value (e.g., 6 // 4 = 1)
- **Power Operator**: Double asterisk (**) raises a number to a power (e.g., 3 ** 2 = 9)
- **Modulus Operator (%)**: Returns the remainder after division
  - Key concept: When dividing a smaller number by a larger number, the entire smaller number becomes the remainder (e.g., 4 mod 5 = 4)

### Comparison Operators
- Always return either `True` or `False`
- Include: equal to (==), not equal to (!=), greater than (>), less than (<), etc.
- Note: Use double equals (==) for comparison, not single equals (=)

---

## Conditional Statements: If-Else Structure

### Basic If-Else Concept
- **If Statement**: Executes code block only if the condition is `True`
- **Else Statement**: Executes when the if condition is `False`
- **Key Point**: In if-else, only ONE condition is checked; if it is true, the code enters the if block; otherwise, it enters the else block
- One of the two blocks will always execute

### Limitation of If-Else
- Can only handle two cases (if or else)
- Not suitable for scenarios with multiple conditions

---

## Nested If-Else and Elif Statements

### Nested If-Else
- An if-else statement written inside another if-else statement
- Allows handling of multiple conditions
- Example: Checking mark ranges for grade assignment

### Elif (Else If) Statement
- Combination of "else" and "if"
- **Important Rule**: An elif is checked only if the previous condition is `False`
- Eliminates unnecessary condition checking
- Syntax allows for cleaner, more efficient code

### Optimization Technique
- When using elif chains, redundant conditions can be removed
- If a previous condition failed, it's already established that certain conditions are false
- Example: If the first condition (marks < 25) is false, marks must be ≥ 25, so this doesn't need to be rechecked in the elif

### Order Matters
- Always place the most specific conditions at the top
- Placing general conditions first can prevent specific conditions from being checked
- Example: Checking "divisible by both 3 and 5" must come before checking "divisible by 3 only"

---

## Practical Examples

### Password Verification
- Take password input from the user
- Compare with stored password using `==` (double equals for comparison)
- Print "correct" or "incorrect" based on match

### Even or Odd Checker
- Use modulus operator: if `n % 2 == 0`, number is even
- Otherwise, number is odd

### Positive, Negative, or Zero
- Three conditions: greater than 0 (positive), less than 0 (negative), equal to 0 (zero)
- Use if-elif-else structure

### Grade Assignment Based on Marks
- Multiple ranges: 95+ (A), 70-94 (B), 50-69 (C), 30-49 (D), below 30 (Fail)
- Optimized approach: Check only the lower boundary in elif statements since previous conditions established upper boundaries

### Divisibility Checker
- Check if a number is divisible by 3 and/or 5
- Must check "divisible by both" before checking individual divisibility
- Condition order is critical for correct output

---

## Key Takeaways

- **No Memorization Needed**: Conditional logic becomes natural with practice
- **Efficiency Matters**: Avoid redundant condition checks in elif chains
- **Order is Critical**: Specific conditions should precede general ones
- **Practice is Essential**: Regular coding practice makes these concepts intuitive
- **Double Equals for Comparison**: Always use `==` for conditional checks, not single `=`
