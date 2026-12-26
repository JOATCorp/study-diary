# Python Basics - Variables and Data Types (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Python Basics - Variables and Data Types



What You'll Learn

In this pre-read, you'll discover:


How to write a Python statement and actually run it in Google Colab, so you can see your own code produce a result for the first time

What a variable really is - a labeled box that holds a piece of information you can use again later

The four basic data types you'll use constantly - whole numbers, decimals, text, and true/false values - and how Python tells them apart

Five string methods (upper, lower, split, strip, replace) that let you clean up and reshape text with a single line of code

Why getting comfortable with variables and data types today is what makes every future line of Python in this program easier to read and write



Detailed Explanation

Writing Your First Python Statements in Google Colab

Don't worry if you've never written a line of code before - everyone in this room starts exactly here. A statement is simply one complete instruction that Python carries out, from top to bottom, one at a time. You type it into a code cell in Google Colab and press Shift+Enter, and Python runs it immediately.

A helpful analogy: think of a Colab notebook like a recipe card in a kitchen. Each code cell is one step of the recipe - "chop the onions," "boil the water" - and Python is the cook who follows your steps in order, exactly as written, no more and no less.

print("Hello, Python!")

Running that single line makes Python display the text Hello, Python! back to you. That's it - that's your first working program. Every larger program you'll ever write in this course, no matter how advanced, is still just a sequence of statements like this one, run one after another.


Habit worth building: Run each new code cell the moment you write it, rather than writing five cells and running them all at once - it's much easier to spot which single line caused a problem.



Variables - Giving Data a Name You Can Reuse

Once you can run a statement, the next question is: how do you hold on to a piece of information so you can use it again later? That's exactly what a variable is for.

A variable is a name you create in Python that stores a piece of data, so you can refer back to that data later using the name instead of retyping the value.

A simple way to picture this: a variable is like a labeled jar in a kitchen cupboard. You don't need to remember exactly what's inside just by looking at the jar - the label tells you. Write sugar on a jar once, and every recipe afterward can just say "add sugar" instead of describing the contents from scratch.

student_name = "Aditi"
age = 21
is_enrolled = True

Here, student_name, age, and is_enrolled are all variables - each one is a labeled jar holding a different value. Anywhere later in your notebook, typing student_name hands you back "Aditi" without retyping it.


Key mental model: The = sign in Python doesn't mean "equals" the way it does in a math class - it means "store the value on the right into the jar named on the left."



The Four Basic Data Types: Numbers, Decimals, Text, and True/False

Not all information is the same kind of thing, and Python keeps track of that difference using data types. The four you'll use constantly as a beginner are: whole numbers (int), decimal numbers (float), text (str), and true/false values (bool).

A data type tells Python what kind of value a variable is holding, which affects what you're allowed to do with it.

Think of it like a laundry service that sorts every item into one of four bins before washing: whites, colors, delicates, and heavy fabrics. Each bin gets treated differently - the sorting rule is fixed, and mixing them up causes problems (a delicate item tumbled with heavy jeans gets damaged, just like adding text to a number in Python throws an error).

age = 21              # int - a whole number
gpa = 8.7             # float - a decimal number
student_name = "Aditi" # str - text, always in quotes
is_enrolled = True     # bool - only ever True or False

Data Type    Holds                Example
---------    -----                -------
int          whole numbers        21, -5, 1000
float        decimal numbers      8.7, 3.14, -0.5
str          text                 "Aditi", "B.Tech CSE"
bool         true/false only      True, False

You can always check a variable's type with Python's built-in type() function - typing type(age) prints <class 'int'>, confirming the jar labeled age is holding a whole number.


Common misconception: "21" (in quotes) and 21 (no quotes) look similar but are completely different types to Python - the first is text (str), the second is a number (int) - and Python will not let you do math on the text version without converting it first.



Useful String Methods - upper(), lower(), split(), strip(), replace()

Text data is almost never perfectly clean the moment you get it - names arrive with extra spaces, inconsistent capitalization, or need to be broken into pieces. Python's string methods are small, built-in tools that reshape text with a single line, attached to the text itself using a dot.

A string method is a built-in action you can call directly on a piece of text (a string) to transform or inspect it, written as text.method_name().

raw_name = "  aditi sharma  "

print(raw_name.upper())              # "  ADITI SHARMA  "
print(raw_name.lower())              # "  aditi sharma  "
print(raw_name.strip())              # "aditi sharma" (spaces removed from ends)
print(raw_name.strip().split())      # ['aditi', 'sharma'] (split into a list of words)
print(raw_name.strip().replace("aditi", "priya"))   # "priya sharma"

Each method does exactly one clear job: upper()/lower() change case, strip() removes leading/trailing whitespace, split() breaks text into a list of pieces wherever there's a space (or another character you specify), and replace() swaps one piece of text for another.


Forward connection: These same five methods are what you'll reach for constantly once you start cleaning messy real-world datasets with Pandas later in this program - a customer name field with stray spaces or inconsistent capitalization is fixed with exactly the same .strip() and .lower() you just learned.



Bringing It Together - Reading Your Own Mini Data Record

Everything in this pre-read stacks into one habit: using a handful of variables, each with the right data type, to represent one real "thing" - here, one student.

student_name = "  Aditi Sharma  "
age = 21
gpa = 8.7
is_enrolled = True

clean_name = student_name.strip().upper()
print(clean_name, age, gpa, is_enrolled)
# ADITI SHARMA 21 8.7 True

This is a genuinely realistic pattern: a messy piece of text comes in, a string method cleans it, and a small group of variables - each holding the right data type - together describe one complete record. Every future session that touches real data (spreadsheets, databases, Pandas DataFrames) is really just this same idea, scaled up to thousands of rows instead of one.


Bringing it together: By the end of today, you should be able to look at any small piece of information - a name, an age, a yes/no fact - and immediately know two things: what Python data type it should be, and how you'd clean it up if it arrived messy.



Practice Exercises

1. Pattern Recognition - Which Data Type Fits?

For each value below, identify which Python data type (int, float, str, or bool) is the natural fit - no coding required, just match the value to the type:

A. "Chennai"
B. 42
C. 19.99
D. False
E. "2026" (a year, written with quotes around it)


2. Spot The Error - The Jar That Wouldn't Open

age = "21"
next_year_age = age + 1
print(next_year_age)

A classmate, brand new to Python like you, says this code crashes with an error. What data type is age actually stored as here, why does adding 1 fail, and what one-line fix would make it work?


3. Real-Life Application - Designing a Student Profile

Imagine you're building a "digital ID card" for yourself using only what you learned today - no coding background needed, just everyday reasoning. List at least 5 variables you'd create (for example, name, age, favorite subject), and for each one state which of the four data types it should be and why.


4. Concept Detective - Why Does "5" + "5" Not Equal 10?

A new teammate, just as new to this as you, is confused that typing "5" + "5" in Python gives "55" instead of 10. Explain in your own words what's actually happening, using what you know about data types.


5. Planning Ahead - A Text-Cleaning Checklist

Before using any piece of text data a user has typed into a form (like a name or an email), build a short checklist (4-5 items) of string methods and checks you'd personally run through to make sure the text is clean and consistent - for example, checking for extra spaces or inconsistent capitalization. This is exactly the habit that separates confident beginners from confused ones.
