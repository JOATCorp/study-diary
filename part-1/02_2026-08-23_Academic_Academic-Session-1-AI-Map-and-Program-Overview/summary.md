# 02. Academic Session 1 - AI Map and Program Overview

- **Session ID:** `165892`
- **Date & Time:** 23 Aug 2026, 2:00 pm – 4:00 pm (`2026-08-23`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Google Colab: https://colab.research.google.com/drive/12oOPRXKXEJoK0KgSQxGULl7iIXSRXPpE?usp=sharing

Resources shared :-

1. https://colab.research.google.com/drive/12oOPRXKXEJoK0KgSQxGULl7iIXSRXPpE?usp=sharing

---

## Official LMS AI Summary

### Introduction to Machine Learning and AI with Python Basics

This is the first lecture of a comprehensive machine learning and AI course, conducted by Aditya Jain, a data scientist with a Master's degree in Data Science and AI from IIT Bombay. The session focuses on foundational concepts and introduces the Python programming environment.

## Course Overview and Expectations

- **Diverse Student Background**: The batch includes IT professionals, working professionals from various fields, engineering students, and students from non-technical backgrounds
- **No Prerequisites**: While Python, SQL, and data analytics knowledge would be helpful, the only true requirement is consistent attendance and sincere engagement
- **Pacing**: The course will move at a pace suitable for the majority of students, as most have zero prior experience with machine learning and AI
- **Disclaimer**: Students with prior knowledge may find early lectures easier but are encouraged to attend as they will learn valuable insights throughout

## Learning Environment and Tools

- **Google Colaboratory (Google Colab)**: Free, web-based Python notebook used for all lectures
  - No installation required
  - Independent of system specifications (RAM, processor, memory)
  - Automatic resource management provided by Google
  - Notebooks will be shared after each lecture

- **Course Structure**: 
  - Live coding demonstrations (no copy-pasting unless necessary)
  - Interactive sessions with yes/no confirmations for understanding
  - Short breaks between concepts for retention
  - Q&A sessions through designated channels (chat for interaction, Q&A section for doubts)

## Why Python?

**Simplicity and Accessibility**:
- Easiest programming language to learn
- Syntax similar to everyday English communication
- Example: Hello World requires only `print("hello world")` compared to multiple lines in C++

**Rich Library Support**:
- NumPy: Numerical computing
- Pandas: Data manipulation
- Matplotlib and Seaborn: Data visualization
- Scikit-learn: Machine learning algorithms
- TensorFlow, PyTorch, Keras: Deep learning frameworks
- Django: Web development framework

**Industry Adoption**: Widely used by major companies like Google, Amazon, and startups for AI/ML development

## Important Terminologies

**Algorithm vs. Program**:
- **Algorithm**: Step-by-step logical instructions to solve a problem (language-independent)
- **Program**: Implementation of an algorithm in a specific programming language that computers can execute

**Syntax**: Grammatical rules followed by a programming language (similar to grammar in human languages)

**Programming Language**: A medium of communication between humans and machines

## Python Basics

### Print Function and Output
- `print()`: Displays content on screen
- **Default behavior**: Each print statement creates a new line (default end parameter is `\n`)
- **Multiple outputs**: Can be separated by commas (prints with spaces) or combined using `\n`
- **String vs. Computation**:
  - `print("2+3")` outputs: `2+3` (text as-is)
  - `print(2+3)` outputs: `5` (mathematical computation)

### Data Types

**Four Primary Data Types**:

1. **Integer (int)**: Whole numbers without decimals (e.g., 3, -5, 0)
2. **Float**: Numbers with decimal points (e.g., 2.5, 9.0, -5.2)
   - Division operations always return floats in Python (e.g., 4/2 = 2.0, not 2)
3. **String (str)**: Text written within quotes (single or double)
   - Text in quotes is treated literally
4. **Boolean (bool)**: Only two values—`True` or `False` (must be capitalized)

**Type Function**: `type()` reveals the data type of any value
- `type(5)` returns `int`
- `type(2.5)` returns `float`
- `type("hello")` returns `str`
- `type(True)` returns `bool`

### Variables

**Concept**: Containers for storing data values, like kitchen containers for different ingredients

**Syntax**: `variable_name = value`

**Naming Rules**:
- Must start with an alphabet (A-Z, a-z) or underscore (_)
- Cannot start with a digit
- Can contain alphabets, digits, and underscores after the first character
- Cannot contain spaces or hyphens

**Naming Conventions** (used by industry):
1. **Camel Case**: `stateName` (each new word capitalized)
2. **Snake Case**: `state_name` (underscores between words)

**Important**: Variable names are case-sensitive (`Age` ≠ `age`)

**Variable Characteristics**:
- Stores latest assigned value
- Can be used in operations
- Enables code reusability and flexibility

**String Concatenation**: Using `+` operator with strings attaches them together
- `"hello" + "world"` outputs: `helloworld`
- Different from arithmetic addition with numbers

### Taking User Input

**Input Function**: `input()` captures user data
- `name = input()`: Takes user input and stores it in variable
- Enables dynamic, reusable code
- Real-world application: Websites asking for username/password

**Practical Example**:
```python
name = input()
print("Hello, " + name)
```
- If user enters "Aditya", output: `Hello, Aditya`
- If user enters "Riya", output: `Hello, Riya`
- Same code works for unlimited different inputs

## Mathematical Operations

- **Addition**: `4 + 4 = 8`
- **Subtraction**: `4 - 3 = 1`
- **Multiplication**: `4 * 2 = 8`
- **Division**: `4 / 2 = 2.0` (always returns float)
- **Multiple variables**: `A + B` performs arithmetic on variable values

## Error Handling

**Common Errors**:
- **Syntax Error**: Incorrect grammar (e.g., missing quotes, invalid variable names)
- **Name Error**: Variable used without quotes when it's not defined (case-sensitive issues)
- **Practical Learning**: Errors are teaching tools—understanding why they occur is crucial

## Course Expectations

- **Attendance**: Mandatory and sincere
- **Practice**: Required between lectures
- **Interaction**: Active participation with yes/no confirmations
- **Note-taking**: Optional but can be helpful
- **Feedback**: Honest feedback after each session is requested

## Key Takeaways

1. Python is chosen for its simplicity and extensive library ecosystem
2. Understanding syntax is crucial—it's the grammar of programming
3. Variables are fundamental for flexible, reusable code
4. Data types determine how values are processed
5. User input enables dynamic, real-world applications
6. Practice and consistent attendance are the only true prerequisites for success
