# Python Functions and File Handling (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Python Functions and File Handling



What You'll Learn

In this pre-read, you'll discover:


How to package a block of code into a reusable function using def, so you never have to retype the same logic twice

The difference between a function's parameters (what it expects) and its return value (what it hands back)

How to write text to a file and read it back, so your program's work survives after the notebook closes

How to write and read a CSV file - the format behind almost every spreadsheet and dataset you'll ever open

A quick first look at how Pandas can load the same CSV file with far less manual work than Python's built-in csv module



Detailed Explanation

Packaging Code Into a Reusable Function

Every session so far, you've written each block of logic fresh, right where you needed it. Today that changes: you can write a block of code once, give it a name, and reuse it as many times as you like.

A useful analogy: think of a function like a coffee machine. You don't rebuild the machine every time you want coffee - you just press the button (call the function) with your chosen settings (the inputs), and it hands you a finished cup (the output), every time, the same reliable way.

A function is a named, reusable block of code, defined once with def, that you can run again and again by "calling" it.

def average_score(scores):
    return sum(scores) / len(scores)

class_scores = [45, 88, 62, 90, 34, 75]
avg = average_score(class_scores)
print("Class average:", avg)

Class average: 65.66666666666667

Notice the function does nothing on its own the moment it's defined - it only runs when you actually call it, average_score(class_scores), further down.


Key mental model: Defining a function (def average_score(...):) and calling it (average_score(class_scores)) are two completely separate steps - writing the recipe isn't the same as cooking the meal.



Parameters In, Return Values Out

Functions become genuinely useful once you understand exactly what goes in and what comes back out. The word inside the parentheses when you def a function is called a parameter - a placeholder for whatever value gets handed in later. The value the function hands back with return is its return value.

def letter_grade(score):
    if score >= 90:
        return "A"
    elif score >= 75:
        return "B"
    elif score >= 60:
        return "C"
    elif score >= 40:
        return "D"
    else:
        return "F"

print(letter_grade(88))
print(letter_grade(34))

B
F

Here, score is the parameter - it stands in for whatever number you pass when calling the function - and each return statement is a different possible output, depending on which branch runs.


Common misconception: print() inside a function and return are not the same thing. print() just displays something on screen; return actually hands the value back so it can be stored in a variable and used elsewhere in your code.



Writing To and Reading From a Text File

So far, everything you've built disappears the moment your notebook session ends. Real programs need to save their work to a file - a piece of information stored on disk that outlives the program that created it.

students = [("Aditi", 45), ("Rahul", 88), ("Meera", 62),
            ("Kabir", 90), ("Zara", 34), ("Farhan", 75)]

with open("class_summary.txt", "w") as f:
    for name, score in students:
        f.write(f"{name}: {score} -> {letter_grade(score)}
")

with open("class_summary.txt", "r") as f:
    print(f.read())

Aditi: 45 -> D
Rahul: 88 -> B
Meera: 62 -> C
Kabir: 90 -> A
Zara: 34 -> F
Farhan: 75 -> B

The "w" mode opens a file for writing (creating it if it doesn't exist, replacing its contents if it does), and "r" opens a file for reading. The with keyword automatically closes the file for you once you're done - a small habit that prevents a whole category of bugs.


Habit worth building: Always use with open(...) as f: rather than opening a file without it - it guarantees the file gets closed properly even if something goes wrong partway through.



Writing and Reading a CSV File

A CSV (comma-separated values) file is just a text file with a very specific shape: one line per row, values separated by commas - it's the format behind nearly every spreadsheet export and dataset you'll ever open. Python's built-in csv module handles the comma-splitting and quoting details for you.

import csv

with open("class_grades.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "score"])
    for name, score in students:
        writer.writerow([name, score])

with open("class_grades.csv", "r") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)

['name', 'score']
['Aditi', '45']
['Rahul', '88']
['Meera', '62']
['Kabir', '90']
['Zara', '34']
['Farhan', '75']

Look closely at those scores - '45', '88' - they're printed with quotes because csv.reader hands you back every value as plain text, even the numbers. You'd need int() (from an earlier session!) to convert them before doing any math.


Forward connection: That very gap - CSV values arriving as text - is exactly why last-but-one session's lesson on type conversion (int(), float(), str()) matters so much once you start working with real files.



A Quick Look Ahead: Reading the Same CSV With Pandas

This is a brief preview, not something you need to master today. Python's csv module works fine, but it makes you handle every detail by hand. Pandas is a library that can load the same CSV file in one line and automatically figure out sensible data types for each column.

import pandas as pd

df = pd.read_csv("class_grades.csv")
print(df)
print(df.dtypes)

     name  score
0   Aditi     45
1   Rahul     88
2   Meera     62
3   Kabir     90
4    Zara     34
5  Farhan     75
name     str
score    int64
dtype: object

Notice the score column's numbers here are not in quotes, and df.dtypes confirms Pandas already recognised them as actual numbers (int64) - something you had to do manually with int() when using the csv module.


Bonus, not required today: You'll meet Pandas properly in a later session - for now, just notice that it exists and that it saves you the manual type-conversion step you just did by hand.



Bringing It Together - Functions That Read and Write Real Data

Everything today combines into one realistic workflow: write a function once, then use it inside a loop that reads from or writes to a file - exactly the pattern behind almost every data-processing script you'll ever build.

define a function (e.g. letter_grade)
        |
        v
loop over your data, calling the function each time
        |
        v
write each result to a file (or read existing data from one)


Bringing it together: By the end of today, given any repeated task that needs to save or load real data, you should immediately think: "one function, one file, one loop" - the same three ingredients, combined differently, solve almost every beginner data task.



Practice Exercises

1. Pattern Recognition - Parameter or Return Value?

For each part of the function below, identify whether it's a parameter or a return value:

def double(number):
    return number * 2

A. number in def double(number):
B. number * 2 in return number * 2
C. The 10 in a call like double(10)


2. Spot The Error - The File That Wouldn't Read

with open("notes.txt", "w") as f:
    contents = f.read()
print(contents)

A classmate says this code crashes with an error about the file not being readable. What file mode is being used here, why does .read() fail with it, and what one-word change fixes it?


3. Real-Life Application - A Reusable Discount Function

Imagine an online store applies a 10% discount to orders over ₹1000 and no discount otherwise. Write out, in plain English or code, what a function called apply_discount(order_total) should take in as its parameter and what it should return for an order of ₹1500 versus an order of ₹800.


4. Concept Detective - Why Do CSV Numbers Arrive as Text?

A new teammate is confused that after reading a CSV file with the csv module, a column that clearly contains numbers is printed with quotes around each value, like '45'. Explain, in your own words, why this happens and what you'd need to do before using those values in a calculation.


5. Planning Ahead - A Function-Design Checklist

Before writing any new function, build a short checklist (4-5 items) you'd personally run through - for example, "what single job should this function do?" and "what should it take in, and what should it return?" This is exactly the habit that keeps functions small, reusable, and easy to test.
