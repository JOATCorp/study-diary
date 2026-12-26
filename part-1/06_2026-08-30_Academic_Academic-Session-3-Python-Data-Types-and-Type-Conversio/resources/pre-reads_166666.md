# Python Data Types and Type Conversion (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Python Data Types and Type Conversion



What You'll Learn

In this pre-read, you'll discover:


Why Python cares so much about a value's data type, and what actually goes wrong when you ignore it

The sneaky beginner trap where a number typed into a form or read from a file is secretly stored as text, not a number

How to deliberately convert a value's type using int(), float(), and str() - and which direction each one goes

Why real-world data (spreadsheets, CSV files, web forms) makes type conversion something you'll use constantly, not just a classroom exercise

A simple habit for checking a value's type before trusting it in a calculation



Detailed Explanation

Why the Data Type of a Value Actually Matters

You already met Python's four basic data types last session - int, float, str, and bool. Today's question is: why does Python enforce this distinction so strictly instead of just figuring out what you mean?

A useful analogy: think of data types like electrical plugs and sockets. A US two-pin plug simply will not fit into a UK three-pin socket - not because either is "wrong," but because they're built for different systems, and forcing them together risks damage. Python behaves the same way: it won't silently force a piece of text into a math operation meant for numbers, because the two are built for different purposes.

price = 250
label = "Rs."

total = price + label

Running this raises a TypeError: unsupported operand type(s) for +: 'int' and 'str' - Python is refusing to plug a number into a slot built for compatible types, exactly like the mismatched plug.


Key mental model: A TypeError about mismatched types isn't Python being difficult - it's Python protecting you from a calculation that wouldn't make sense in the first place.



The Sneaky Problem: Numbers That Are Secretly Text

Here's the beginner trap that catches almost everyone at least once: a value can look like a number to your eyes while Python is actually storing it as text (a str). This happens constantly when data comes from outside your own code - a web form, a spreadsheet cell, or a file - because those sources hand Python everything as text by default.

age_from_form = "23"   # looks like a number, but it's a string
print(type(age_from_form))

<class 'str'>

Visually, "23" and 23 look almost identical, but to Python they're completely different kinds of values - one is text with two characters in it, the other is a whole number you can do arithmetic on.


Common misconception: Printing a value doesn't tell you its type - print(age_from_form) displays 23 either way, whether it's stored as "23" (text) or 23 (a number). You have to actually check with type() to know for sure.



Converting Between Types: int(), float(), and str()

Once you know a value has the "wrong" type for what you want to do with it, Python gives you three small, dedicated functions to convert it: int() turns a value into a whole number, float() turns it into a decimal number, and str() turns it into text.

Type conversion is the deliberate act of changing a value from one data type to another, using a built-in function named after the type you're converting to.

A helpful analogy: think of these functions like a currency exchange counter. The value itself doesn't change in meaning - ₹100 is still ₹100 - but you're deliberately converting it into a different format so it works correctly wherever you're about to spend it.

age_text = "23"
age_number = int(age_text)
print(age_number, type(age_number))

price_text = "499.99"
price_number = float(price_text)
print(price_number, type(price_number))

score = 87
score_text = str(score)
print(score_text, type(score_text))

23 <class 'int'>
499.99 <class 'float'>
87 <class 'str'>

Each function only ever produces the type named in its own name - int() never hands you back a float, and vice versa - which makes it easy to predict exactly what you'll get.


Habit worth building: If you're about to do math on a value that came from a form, file, or user input, run type() on it first - it takes one line and saves you from a TypeError later.



Why This Matters With Real Data

This isn't just a classroom exercise - it's one of the most common first steps in working with any real dataset. Imagine a short customer feedback form where people type their age and their satisfaction rating into text boxes. The moment that data reaches your Python program, every single field - including the numeric-looking ones - arrives as text.

responses = ["23", "31", "45"]

total_age = 0
for age_text in responses:
    total_age = total_age + int(age_text)

average_age = total_age / len(responses)
print(average_age)

33.0

Without the int() conversion inside the loop, that same code would crash with a TypeError the moment it tried to add a string to a number - this is exactly the gap between data as it arrives and data as you actually need it.


Forward connection: When you start reading real CSV files and spreadsheets later in this program, this exact pattern - converting a text column to numbers before doing any math on it - is one of the very first things you'll do to every dataset.



Bringing It Together - A Type-Safety Habit

Everything today builds toward one simple, repeatable habit: before trusting any value in a calculation, know its type, and if it's the wrong one, convert it deliberately rather than guessing.

raw_price = "1250.50"
raw_quantity = "3"

total_cost = float(raw_price) * int(raw_quantity)
print(total_cost)

3751.5

Notice that each conversion function was chosen deliberately - float() for a price that may have decimals, int() for a whole-number quantity - rather than converting everything the same way. That small decision, repeated consistently, is what separates code that crashes on real-world data from code that handles it smoothly.


Bringing it together: By the end of today, whenever a calculation doesn't behave the way you expect, your very first instinct should be to ask: "what type is this value actually stored as?" - and you'll have the tools to fix it in one line.



Practice Exercises

1. Pattern Recognition - Which Conversion Function Fits?

For each situation below, identify which function (int(), float(), or str()) is the natural fit:

A. A quantity field from an order form arrives as "5" and needs to be used in a whole-number calculation.
B. A product price arrives as "79.99" and needs to be used in a calculation that may involve decimals.
C. A calculated total of 499 needs to be inserted into a sentence of text, like "Your total is 499".


2. Spot The Error - The Calculation That Wouldn't Run

quantity = "3"
unit_price = 2
total = quantity * unit_price
print(total)

A classmate says this code runs without crashing, but the result is "33" instead of 6. What data type is quantity actually stored as, why does multiplying it by a number repeat the text instead of doing math, and what one-line fix produces the correct numeric result?


3. Real-Life Application - Cleaning a Signup Form

Imagine a signup form collects three fields as plain text: "29" (age), "5.8" (height in feet), and "Aditi" (name). Write out, in plain English or in code, exactly which conversion function (if any) you'd apply to each field before storing it, and explain why one of the three fields needs no conversion at all.


4. Concept Detective - Why Doesn't Python Just Guess?

A new teammate asks: "Why doesn't Python just automatically figure out that '23' + 5 should give 28, the way a calculator would?" Explain, in your own words, why forcing you to convert types explicitly is actually a safety feature rather than an inconvenience.


5. Planning Ahead - A Type-Checking Checklist

Before running any calculation on a value that came from outside your own code (a form, a file, or user input), build a short checklist (4-5 items) you'd personally run through - for example, checking the value's type with type() and deciding which conversion function it needs, if any. This is exactly the habit that prevents TypeError crashes before they happen.
