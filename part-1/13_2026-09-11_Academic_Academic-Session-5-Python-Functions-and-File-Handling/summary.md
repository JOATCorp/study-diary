# 13. Academic Session 5 - Python Functions and File Handling

- **Session ID:** `168129`
- **Date & Time:** 11 Sept 2026, 8:00 pm – 10:00 pm (`2026-09-11`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1DwesT6_IjWvSS-p_wwbNq1ykLkN51T2f?usp=sharing

---

## Official LMS AI Summary

### Comprehensive Guide to Python Functions and File Handling

## Overview
This lecture continues the Python fundamentals module, focusing on three main topics: loop control statements (break and continue), function creation and usage, and file handling. The session emphasizes practical coding applications and reusable code concepts.

---

## Loop Control Statements

### Break Statement
- **Purpose**: Exits or terminates the loop immediately when encountered
- **Behavior**: When a break statement is executed, the loop stops completely and the program continues with the next statement after the loop
- **Example**: In a loop from 0-9, if break is set at i=5, the output will be: 0, 1, 2, 3, 4

### Continue Statement
- **Purpose**: Skips the current iteration and moves to the next iteration of the loop
- **Behavior**: The continue statement does not exit the loop; it only skips the remaining code in the current iteration
- **Example**: In a loop from 0-9, if continue is set at i=5, the output will be: 0, 1, 2, 3, 4, 6, 7, 8, 9 (5 is skipped)
- **Key Difference**: Continue allows the loop to continue with the next iteration, whereas break terminates the loop entirely

---

## Functions - Core Concepts

### What is a Function?
- A **reusable block of code** that performs a specific, dedicated task
- Functions eliminate code repetition and improve maintainability
- Examples of built-in functions: `print()`, `type()`, `range()`

### Function Definition vs. Function Calling
- **Definition**: Creating a function using the `def` keyword. This does not execute the code inside
- **Calling**: Executing the function by writing its name followed by parentheses. Only when a function is called does the code inside execute

### Basic Function Syntax
```python
def function_name():
    # Code block with proper indentation
    print("Hello")

# Function calling
function_name()
```

### Parameters and Arguments
- **Parameters**: Variables defined in the function definition. These are placeholders for values
- **Arguments**: Actual values passed to the function when it is called
- **Example**:
  ```python
  def greet(name):  # 'name' is a parameter
      print(f"Hello, {name}")
  
  greet("Aditya")  # "Aditya" is an argument
  ```

### Multiple Parameters
- Functions can accept multiple parameters separated by commas
- Example: `def add(a, b)` accepts two parameters
- The built-in `print()` function accepts multiple parameters and prints them separated by spaces

---

## Return Statement

### Purpose of Return
- **Return** sends a value back from the function to the caller
- Allows the computed value to be stored in a variable for later use
- The return statement also marks the end of a function; any code after return will not execute

### Print vs. Return
- **Print**: Displays output on the screen but does not return any value
- **Return**: Sends a value back to the caller; nothing is printed unless explicitly printed in the calling code
- **Return Value**: If no return statement is used, the function returns `None`

### Examples

**Using Print (no return value)**:
```python
def square(n):
    print(n * n)

square(5)  # Prints: 25
result = square(5)  # result will be None
```

**Using Return (value can be stored)**:
```python
def square(n):
    return n * n

result = square(5)  # result = 25
print(result)  # Prints: 25
```

### Returning Multiple Values
- A function can return multiple values as a tuple
- Example:
  ```python
  def function():
      return 3, 4, 5
  
  values = function()  # values = (3, 4, 5)
  ```

---

## Practical Function Examples

### Example 1: Calculate Area of Rectangle
```python
def area(length, breadth):
    return length * breadth

result = area(10, 5)  # Returns 50
print(result)
```

### Example 2: Add Two Numbers
```python
def add(a, b):
    return a + b

result = add(4, 5)  # Returns 9
```

### Example 3: Check Student Pass/Fail
```python
def score(marks, total):
    percent = (marks / total) * 100
    if percent > 40:
        return "Pass"
    else:
        return "Fail"

result = score(400, 500)  # Returns "Pass" (80%)
```

### Example 4: Calculate GST
```python
def calculate_gst(amount):
    gst = 0.18 * amount
    return gst

tax = calculate_gst(100)  # Returns 18
```

### Code Reusability Concept
- Instead of writing the same logic repeatedly, create a function once and call it multiple times
- Real-world analogy: Applications like WhatsApp use functions to handle repeated tasks (like sending messages) without rewriting code for each user

---

## File Handling

### Why File Handling?
- Allows programs to create, read, write, and modify files without manual intervention
- Essential for automated systems with minimal human intervention
- Enables programs to store and retrieve data persistently

### File Access Modes
- **Read Mode (R)**: Opens an existing file to read its content. The file must already exist with content
- **Write Mode (W)**: Creates a new file or overwrites an existing file. Any previous content is deleted
- **Append Mode (A)**: Opens an existing file and adds content to the end without removing previous content

### Basic File Handling Syntax

**Creating and Writing to a File**:
```python
file = open("student.txt", "w")  # Create file in write mode
file.write("AJ")  # Write content (returns number of characters written)
file.close()  # Close file to make changes permanent
```

**Important**: The `file.close()` statement must be called to make changes permanent. Without it, the content will not be saved.

**Reading from a File**:
```python
file = open("student.txt", "r")  # Open file in read mode
data = file.read()  # Read entire content
print(data)  # Output: AJ
file.close()  # Close file
```

**Appending to a File**:
```python
file = open("student.txt", "a")  # Open file in append mode
file.write("\nHello")  # Add new content (use \n for new line)
file.close()
```

### Key Differences Between Modes

| Mode | Behavior |
|------|----------|
| Read (R) | Reads existing file content; file must exist |
| Write (W) | Creates new file or overwrites existing file; previous content is lost |
| Append (A) | Adds content to end of existing file; previous content is retained |

### File Handling Process
1. **Open** the file using `open()` with the filename and mode
2. **Perform** read, write, or append operations
3. **Close** the file using `close()` to save changes permanently

---

## Important Notes

- **Indentation**: All code inside a function must be indented consistently (similar to loops and if statements)
- **Scope**: Variables defined inside a function are limited to that function's scope
- **Function Naming**: Use clear, relevant names that describe what the function does
- **Incremental Learning**: Concepts are taught progressively; advanced file handling (like CSV files) will be covered when needed

---

## Practice Recommendations

- Create a file in write mode with content and verify it saves
- Read content from the created file
- Append additional content to the file and observe the differences
- Write multiple functions with different parameter combinations
- Practice returning different data types from functions
