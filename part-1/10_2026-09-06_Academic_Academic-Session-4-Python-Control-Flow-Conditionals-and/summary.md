# 10. Academic Session 4 - Python Control Flow - Conditionals and Loops

- **Session ID:** `165900`
- **Date & Time:** 6 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-06`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1Wz6qz1QJjMneg2OxjELyttdI6el5nuh1?usp=sharing

---

## Official LMS AI Summary

### ### Overview of Loops and Conditional Statements in Python

This lecture covered a comprehensive introduction to loops and a quick recap of conditional statements, focusing on practical implementation and various problem-solving approaches.

## Conditional Statements Recap

- **If-Else Statements**: Simple conditional logic where if a condition is true, the code block executes; otherwise, the else block runs
  - Example: `if 4 > 2: print("A") else: print("B")`
- **Elif Statements**: Used when multiple conditions need to be checked sequentially
  - Once a condition evaluates to true, the remaining conditions are skipped
  - Example: `if condition1: action1 elif condition2: action2 else: action3`

## Introduction to Loops

Loops are used to repeat tasks multiple times instead of writing repetitive code. There are two main types of loops in Python:

### While Loop

**Three Essential Components**:
1. **Initialization**: Set the starting value (e.g., `i = 1`)
2. **Condition**: Define when the loop should continue (e.g., `while i <= 5`)
3. **Updation**: Change the loop variable (e.g., `i += 1`)

**Example**:
```
i = 1
while i <= 5:
    print(i)
    i += 1
```

**Important**: Without proper updation, an infinite loop occurs where the condition never becomes false

**Filtering with Conditions**: You can use modulo operator to filter results
- Example: To print only even numbers, use `if i % 2 == 0: print(i)`

### For Loop

**Basic Syntax**: `for i in range(start, end, step): print(i)`

**Key Points**:
- The **end value is exclusive** (not included in the range)
- **Default parameters**: If only one parameter is given, start defaults to 0 and step defaults to 1
- Example: `range(5)` is equivalent to `range(0, 5, 1)` and produces 0, 1, 2, 3, 4

**Step Size Variations**:
- Positive step: Increment by specified value (e.g., `range(1, 11, 2)` gives odd numbers)
- Negative step: Decrement by specified value (e.g., `range(10, 0, -1)` prints 10 down to 1)

**Iterating Over Strings**: For loops can iterate through each character in a string
- Example: `for char in "Aditya": print(char)` prints A, D, I, T, Y, A individually

## The `end` Parameter in Print Statements

- **Default behavior**: Each print statement ends with a newline character
- **Custom ending**: Use `print(value, end=" ")` to specify what comes after the printed value
- Example: `print(i, end=" ")` prints values space-separated instead of on new lines

## Practical Problem-Solving Approaches

**Multiple Solutions Exist**: The same problem can be solved in different ways

**Example Problems**:

1. **Print Even Numbers (1-10)**
   - Method 1: Start from 2 with step size 2: `for i in range(2, 11, 2): print(i)`
   - Method 2: Loop through all numbers and filter: `for i in range(1, 11): if i % 2 == 0: print(i)`

2. **Print Numbers in Reverse (10 to 1)**
   - Method 1: Use negative step: `for i in range(10, 0, -1): print(i)`
   - Method 2: Use subtraction: `for i in range(10): print(10 - i)`

3. **Print Multiplication Table**: `for i in range(1, 11): print(f"5 x {i} = {5 * i}")`

4. **Iterate with User Input**: 
   - Take input: `n = int(input())`
   - Process: `for i in range(1, 11): print(n * i, end=" ")`

## Smart Assignment Operators

- `i += 1` is equivalent to `i = i + 1`
- `i -= 1` is equivalent to `i = i - 1`
- Similar operators: `*=`, `/=`, etc.

## Key Takeaways

- Practice is essential for gaining confidence with loops and conditionals
- Understand the three components of while loops: initialization, condition, and updation
- Remember that the end value in range() is exclusive
- Multiple approaches exist for the same problem; choose based on clarity and efficiency
- Loops can iterate over numbers, strings, and other sequences
- Proper loop control prevents infinite loops and ensures desired output
