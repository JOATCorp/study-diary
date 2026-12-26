# 07. Tutorial Session

- **Session ID:** `165897`
- **Date & Time:** 1 Sept 2026, 8:00 pm – 9:00 pm (`2026-09-01`)
- **Type:** Tutorial — Practice & Doubts
- **Instructor / Host:** Divyasriroy Jalaparthi
- **Tags:** Live, Doubt Resolution, Module-1 (`recommended`)

---

## Shared Session Notes & Links

Notes: Book_Recommendations_AI_DS
[Book_Recommendations_AI_DS](https://coding-platform.s3.amazonaws.com/dev/lms/tickets/6669d522-5702-4769-b508-6e698fc4db84/bYVPLciwRkM3QXxJ.pdf)

---

## Official LMS AI Summary

### Overview of Python Operators and Conditional Statements

This lecture covered fundamental programming concepts including arithmetic operators, comparison operators, logical operators, and conditional statements in Python, with practical examples and real-world applications.

## Arithmetic Operators

- **Basic Operations**: Addition, subtraction, multiplication, and modulus are straightforward operations
- **Division vs. Floor Division**:
  - Standard division (`/`) always returns a float value (e.g., 5/10 = 0.5)
  - Floor division (`//`) returns only the integer part, ignoring decimal values (e.g., 345/17 = 20)
  - Use floor division when you need integer results without typecasting
- **Exponential Operator** (`**`): Raises a number to a power (e.g., 2**5 = 32)
- **Modulus Operator** (`%`): Returns the remainder after division
- Works with negative numbers as well

## Assignment vs. Comparison Operators

- **Single Equal Sign (`=`)**: Used for assignment only (e.g., `a = 5` assigns the value 5 to variable a)
- **Double Equal Sign (`==`)**: Used for comparison only (e.g., `a == b` checks if a and b are equal)
- This distinction is critical and frequently asked in interviews
- Comparison operators always return a boolean value (True or False)

## Comparison Operators

Common comparison operators include:
- `==` (equal to)
- `!=` (not equal to)
- `>` (greater than)
- `<` (less than)
- `>=` (greater than or equal to)
- `<=` (less than or equal to)

All comparison operations return boolean values and are used to evaluate conditions.

## Logical Operators

**AND Operator**: Both conditions must be true for the result to be true
- Example: Friend 1 wants to go to movie AND Friend 2 wants to go to movie → They go together
- If one condition is false, the entire result is false

**OR Operator**: At least one condition must be true for the result to be true
- Example: Friend 1 wants to go to movie OR Friend 2 wants to go to movie → They will go
- Only if both conditions are false, the result is false

**NOT Operator**: Returns the opposite value
- `not True` = `False`
- `not False` = `True`
- Used when you need the contrast or opposite of a condition

## Conditional Statements

**IF Statement**: Used when you have a single condition
- Syntax requires a colon (`:`) at the end
- Must include indentation before the statement to execute
- Example: `if a > 0: print("positive")`

**ELSE Statement**: Executes when the IF condition fails
- Always placed at the end of conditional blocks
- No condition is specified after else
- Serves as a default option when all other conditions fail

**ELIF Statement**: Short for "else if," used for multiple conditions
- Allows checking additional conditions beyond just if and else
- Can have unlimited elif statements
- Always placed between if and else
- Each elif must have its own condition

**Order Matters**: The sequence is always if → elif → else
- Cannot place else before elif
- Python reads conditions line by line and stops once a condition is true

## Practical Example: Checking if a Number is Positive, Negative, or Zero

```
if a > 0:
    print("positive")
elif a == 0:
    print("zero")
else:
    print("negative")
```

This structure handles all possible scenarios and provides appropriate output based on the value of variable a.

## Key Learning Points

- Always use double equal signs (`==`) for comparison, never single equal (`=`)
- Conditional statements require colons and proper indentation to function correctly
- The number of conditions depends on the problem requirements—there is no fixed limit
- Python is an interpreted language that processes code line by line, executing only the condition that is true
- Understanding real-world applications of these concepts (like the movie examples) helps reinforce programming logic
