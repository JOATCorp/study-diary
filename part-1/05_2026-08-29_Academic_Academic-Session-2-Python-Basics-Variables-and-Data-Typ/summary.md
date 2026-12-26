# 05. Academic Session 2 - Python Basics - Variables and Data Types

- **Session ID:** `165895`
- **Date & Time:** 29 Aug 2026, 2:00 pm – 4:00 pm (`2026-08-29`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1OlZBtAaon1deaO7vrNrktdZOvHTpbXFi?usp=sharing

---

## Official LMS AI Summary

### Python Basics: Data Types, Typecasting, and Operators

## Overview of the Session

This lecture builds upon previous concepts and focuses on typecasting, arithmetic operators, comparison operators, logical operators, and an introduction to decision-making with if statements. The instructor emphasizes that each lecture is interconnected and revision of previous concepts is essential for understanding new topics.

## Recap of Previous Concepts

### Print and Type Functions
- **Print function**: Used to display output on the screen (e.g., `print("Hello, friends")`)
- **Type function**: Returns the data type of a value
  - `type(1)` returns `int`
  - `type(3.4)` returns `float`
  - `type(True)` returns `bool`
  - `type("true")` returns `str`

### Variable Naming Rules
- Variable names must start with a letter or underscore
- Can contain letters, digits, and underscores after the first character
- Special characters and hyphens are not allowed
- Two standard naming conventions in the industry:
  - **Camel Case**: `firstName`
  - **Snake Case**: `first_name`
- The choice between conventions depends on the company's ecosystem and coding standards

### Input Function
- `input()` function takes user input from the console
- By default, `input()` always returns a string, regardless of what the user enters

---

## Typecasting

### Concept
Typecasting is the process of converting one data type to another data type.

### Common Typecasting Functions

**Integer Typecasting (`int()`)**
- Converts values to integers
- `int("35")` returns `35` (integer)
- `int(4.5)` returns `4` (truncates decimal part)
- `int(-4.5)` returns `-4`

**Float Typecasting (`float()`)**
- Converts values to floating-point numbers
- `float("3.4")` returns `3.4` (float)
- Useful when dealing with decimal values

### Practical Application

When taking numeric input from users, apply typecasting immediately:
```
n1 = int(input())
n2 = int(input())
sum = n1 + n2
print(sum)
```

**Why it's necessary**: Without typecasting, `"4" + "5"` results in string concatenation (`"45"`) instead of arithmetic addition (`9`).

---

## Arithmetic Operators

Arithmetic operators perform mathematical operations on numeric values.

| Operator | Symbol | Example | Result |
|----------|--------|---------|--------|
| Addition | `+` | `4 + 5` | `9` |
| Subtraction | `-` | `4 - 5` | `-1` |
| Multiplication | `*` | `10 * 3` | `30` |
| Division | `/` | `10 / 3` | `3.33` |
| Floor Division | `//` | `10 // 3` | `3` |
| Power | `**` | `3 ** 2` | `9` |
| Modulus (Remainder) | `%` | `5 % 2` | `1` |

### Floor Division (Important Detail)
- Floor division returns the floor value (highest integer lower than the given number)
- For positive numbers: `10 // 3 = 3`
- For negative numbers: `-10 // 3 = -4` (not `-3`)
  - Reason: `-10 / 3 = -3.33`, and the highest integer **lower than** `-3.33` is `-4`

---

## Assignment Operators

### Basic Assignment
- `x = 10` assigns value 10 to variable x

### Shorthand Assignment Operators

| Operator | Equivalent | Example |
|----------|-----------|---------|
| `+=` | `x = x + n` | `x += 2` |
| `-=` | `x = x - n` | `x -= 5` |
| `*=` | `x = x * n` | `x *= 10` |
| `/=` | `x = x / n` | `x /= 10` |

**Note**: Division always results in a float value (e.g., `9 / 10 = 0.9`)

---

## Comparison Operators

Comparison operators evaluate conditions and return `True` or `False`.

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `>` | Greater than | `10 > 5` | `True` |
| `<` | Less than | `10 < 4` | `False` |
| `>=` | Greater than or equal to | `5 >= 5` | `True` |
| `<=` | Less than or equal to | `4 <= 5` | `True` |
| `==` | Equal to | `4 == 4` | `True` |
| `!=` | Not equal to | `4 != 5` | `True` |

**Important**: Use `==` (double equals) to check equality, not `=` (single equals, which is for assignment).

---

## Logical Operators

Logical operators combine multiple conditions and return `True` or `False`.

### AND Operator
- Returns `True` only when **all** conditions are true
- If even one condition is false, the result is `False`
- Example: `(4 > 3) and (5 < 3)` = `True and False` = `False`

### OR Operator
- Returns `True` if **at least one** condition is true
- Returns `False` only when **all** conditions are false
- Example: `(4 > 3) or (5 < 3)` = `True or False` = `True`

### NOT Operator
- Toggles boolean values
- `not True` = `False`
- `not False` = `True`
- Example: `not (4 > 7)` = `not False` = `True`

### Best Practice
Always use brackets around individual conditions for clarity:
```
if (age > 18) and (status == "student"):
    print("Eligible")
```

---

## Membership Operators

Membership operators check if a value exists in a sequence.

### IN Operator
- Checks if a character or substring is present in a string
- Example: `'A' in 'Aditya'` returns `True`
- **Case-sensitive**: `'a' in 'Aditya'` returns `False`

---

## Introduction to Decision Making (If Statements)

### Concept
Decision making allows code execution based on conditions. If a condition is true, specific statements execute; otherwise, they are skipped.

### Syntax
```
if condition:
    statement1
    statement2
```

### Key Points
- The colon (`:`) after the condition is required
- **Indentation** defines the block of code that belongs to the if statement
- One tab or 4 spaces denote one indentation level
- If the condition is false, indented statements are skipped entirely

### Example
```
age = int(input())
if age > 18:
    print("Yes")
```
- If age is 20, output: `Yes`
- If age is 15, output: (nothing)

### Indentation in Python
- Python uses indentation instead of curly brackets to define code blocks
- All statements with the same indentation level belong to the same block
- Improper indentation results in errors

---

## Key Takeaways

1. **Always revise previous concepts** as each lecture builds on prior knowledge
2. **Use typecasting** when taking numeric input with the `input()` function
3. **Understand floor division** carefully, especially with negative numbers
4. **Use double equals (`==`)** for comparison, not single equals (`=`)
5. **Always use brackets** in logical operations for clarity
6. **Remember indentation** is crucial in Python for defining code blocks
7. **Practice regularly** to solidify these foundational concepts

---

## Next Steps

- The detailed coverage of if-else statements and additional control flow concepts will continue in the next lecture
- Revision of all concepts discussed is essential for understanding upcoming topics
