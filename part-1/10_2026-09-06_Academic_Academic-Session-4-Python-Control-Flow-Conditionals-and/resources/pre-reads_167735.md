# Python Control Flow - Conditionals and Loops (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Python Control Flow - Conditionals and Loops



What You'll Learn

In this pre-read, you'll discover:


Why for loops are the tool of choice whenever you already know how many things you're repeating over

How break, continue, and range() let you control a loop from the inside instead of always running it start to finish

Why while loops are the tool of choice when you don't know in advance how many times something needs to repeat

How to nest one loop inside another to build up a real summary, like a per-section grade tally

How list comprehensions let you write many common loops in a single, compact line

A quick recap of if/elif/else - just enough to use decisions correctly inside a loop, since you've already seen the core idea



Detailed Explanation

Quick Recap: Decisions with if/elif/else

You've already met the core idea of a decision in code: an if statement runs a block only when its condition is True, and elif/else let you chain several conditions so exactly one branch runs. This section is a short refresher, not new ground - today's real focus is what you do inside the loop that uses this decision.

score = 82

if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
elif score >= 60:
    grade = "C"
elif score >= 40:
    grade = "D"
else:
    grade = "F"

print("Score:", score, "-> Grade:", grade)

Score: 82 -> Grade: B

Python checks each condition top to bottom and stops at the first one that's True - score >= 75 matches before score >= 60 is ever checked, so grade becomes "B".


Recap-only note: If this feels unfamiliar, revisit last session's material before moving on - everything from here assumes you're comfortable reading an if/elif/else block like the one above, since it's about to become the "decision" half of nearly every loop you write today.



Repeating Actions Automatically: The for Loop

Once you have more than one value to check, retyping the same decision by hand for each one quickly becomes unworkable. A for loop runs the same block of code once for every item in a collection, automatically.

A helpful analogy: a for loop is like a teacher walking down a fixed class roster, calling out one name at a time - it knows exactly how many names are on the list before it starts, and it visits every single one, in order.

class_scores = [45, 88, 62, 90, 34, 75]

for s in class_scores:
    if s >= 90:
        g = "A"
    elif s >= 75:
        g = "B"
    elif s >= 60:
        g = "C"
    elif s >= 40:
        g = "D"
    else:
        g = "F"
    print(f"Score {s} -> Grade {g}")

Score 45 -> Grade D
Score 88 -> Grade B
Score 62 -> Grade C
Score 90 -> Grade A
Score 34 -> Grade F
Score 75 -> Grade B

Notice the exact same decision logic from the recap above is now reused automatically for all six scores - this pairing of a loop with a decision inside it is one of the most common patterns in all of programming, and it's the pattern this entire session builds toward.


Forward connection: This "loop through every row, decide something for each one" pattern is exactly what you'll do constantly once you start working with Pandas DataFrames later in this program - just with thousands of rows instead of six.



Controlling a Loop From the Inside: break, continue, and range()

A for loop doesn't have to run start-to-finish on autopilot - you can control it from inside. Three tools make this possible:

range(1, 11)   generates the numbers 1 through 10, without you writing them out by hand
break          immediately exits the loop entirely, skipping everything left to check
continue       skips only the current item and jumps straight to the next one

Think of range() as a ticket dispenser that hands out numbers one at a time so a loop knows exactly what to count through. break is like a fire alarm - everyone leaves immediately, no matter where they were in the process. continue is more like being told "skip this one, next please" - the loop keeps going, just past that one item.

for i in range(1, 11):
    if i == 7:
        print("Found 7! Stopping early.")
        break
    if i % 2 == 0:
        continue
    print("Odd number:", i)

Odd number: 1
Odd number: 3
Odd number: 5
Found 7! Stopping early.

range() generates a sequence of numbers for a loop to count through; break exits a loop immediately; continue skips just the current pass.


Watch out: break and continue only affect the nearest loop they're written inside - if you nest loops (next section), a break inside the inner loop does not stop the outer one.



Repeating Until a Condition Changes: The while Loop

A for loop is perfect when you already know how many items you're going through. But sometimes you don't know in advance how many repetitions you'll need - you just want to keep going "while" something is still true. That's what a while loop is for.

retry_scores = [30, 38, 45]
attempt = 0
passed = False

while attempt < len(retry_scores) and not passed:
    current_score = retry_scores[attempt]
    attempt += 1
    print(f"Attempt {attempt}: scored {current_score}")
    if current_score >= 40:
        passed = True

if passed:
    print(f"Passed on attempt {attempt} with a score of {current_score}")
else:
    print("Did not pass in the available attempts")

Attempt 1: scored 30
Attempt 2: scored 38
Attempt 3: scored 45
Passed on attempt 3 with a score of 45

This models a student getting up to three retake attempts, stopping the moment they pass - you genuinely don't know ahead of time whether that will take one attempt or all three, which is exactly the situation a while loop is built for.


Habit worth building: Every while loop needs something inside it that eventually makes its condition False (here, attempt increasing and passed becoming True) - forget that, and you've written an infinite loop that never stops.



Loops Inside Loops: Nesting and Building Up a Result

Real data is rarely one flat list - it's often a group of groups, like several class sections, each with its own list of scores. A nested loop is simply one loop written inside another, so the inner loop runs completely for every single pass of the outer loop.

Think of it like a school inspector visiting every classroom (the outer loop), and inside each classroom, checking every student's score one by one (the inner loop) before moving to the next room.

sections = {
    "Section A": [45, 88, 62],
    "Section B": [90, 34, 75],
}

tally = {}
for section_name, scores in sections.items():
    counts = {"A": 0, "B": 0, "C": 0, "D": 0, "F": 0}
    for s in scores:
        if s >= 90:
            g = "A"
        elif s >= 75:
            g = "B"
        elif s >= 60:
            g = "C"
        elif s >= 40:
            g = "D"
        else:
            g = "F"
        counts[g] += 1
    tally[section_name] = counts
    print(section_name, "->", counts)

Section A -> {'A': 0, 'B': 1, 'C': 1, 'D': 1, 'F': 0}
Section B -> {'A': 1, 'B': 1, 'C': 0, 'D': 0, 'F': 1}

Nesting one loop inside another lets you repeat a whole process (checking every score) once for every item in an outer collection (each section). Notice counts is reset fresh at the start of every outer pass - that's the "accumulator" pattern: start empty, add to it inside the loop, keep the running result once the inner loop finishes.


Key mental model: Indentation is what tells Python which loop a line belongs to. The counts reset line sits one level "outside" the inner for, so it runs once per section - not once per student. Getting this indentation wrong is the single most common nested-loop mistake.



Writing a Loop in One Line: List Comprehensions

Once for loops feel comfortable, Python offers a genuinely useful shortcut for one very common pattern: "build a new list by doing something to every item in an old list." This is called a list comprehension, and because it's really just a loop compressed into one line, it deserves real attention today, not just a passing glance.

def get_grade(s):
    if s >= 90:
        return "A"
    elif s >= 75:
        return "B"
    elif s >= 60:
        return "C"
    elif s >= 40:
        return "D"
    else:
        return "F"

comprehension_grades = [get_grade(s) for s in class_scores]
print(comprehension_grades)

['D', 'B', 'C', 'A', 'F', 'B']

This one line produces exactly the same list as writing a full for loop that appends to an empty list, step by step. A list comprehension can also filter, using if at the end instead of inside the loop body:

passing_scores = [s for s in class_scores if s >= 40]
print(passing_scores)

[45, 88, 62, 90, 75]

A list comprehension is [expression for item in collection], optionally followed by if condition - the exact same loop, written as one expression instead of several lines.


Common misconception: A list comprehension isn't a different concept from a for loop - it's the identical repetition, just written more compactly once you're comfortable with the longer version. If a comprehension ever feels confusing, mentally "unfold" it back into a regular for loop with an .append() - they always do the same thing.



Bringing It Together - Loops as the Backbone, Decisions as the Detail

Today's real habit is this: loops decide how many times something happens and over what; a decision inside the loop decides what happens on each individual pass. The for/while choice is about the shape of the repetition; if/elif/else inside it is just one possible detail of what that repetition does each time.

for each score in the class list:      <- the loop: how many times, over what
    if score is high enough for A:     <- the decision: what to do this time
        record A
    elif ...
    else:
        record F

Whether you know the exact number of repetitions in advance (for) or need to keep going until a condition changes (while), whether you write it long-hand or compress it into a list comprehension - the shape is always: a loop on the outside, a decision (if there is one) as one small step inside it.


Bringing it together: By the end of today, given any repeated task ("do X for every item"), you should reach for a loop first - and only then ask whether any per-item decision is needed inside it.



Practice Exercises

1. Pattern Recognition - for or while?

For each scenario below, identify whether a for loop or a while loop is the natural fit, and briefly say why:

A. Printing the grade for every one of 30 students in a fixed class list.
B. Asking a user to keep entering a password until they type the correct one.
C. Adding up the total of exactly 12 monthly expenses stored in a list.
D. Rolling a dice repeatedly until it lands on a 6.


2. Spot The Error - The Loop That Never Ends

count = 0
while count < 5:
    print("Counting:", count)

A classmate says this code runs forever and eventually has to be stopped manually. What's missing from inside the loop, and what one line would fix it?


3. Real-Life Application - Processing a Batch of Orders

An online store gives a 10% discount on orders over ₹1000, a 5% discount on orders between ₹500 and ₹1000, and no discount below that. Given a list of order amounts, orders = [1200, 700, 300, 950], write the loop (with a decision inside it) that prints each order's amount, its discount percentage, and its final price after the discount. Success looks like: four printed lines, one per order, each showing the correct discount tier.


4. Concept Detective - Why Does This Nested Loop Overcount?

A teammate writes this to count how many "A" grades appear across two class sections combined, but the total comes out wrong:

sections = {"Section A": [45, 88, 62], "Section B": [90, 34, 75]}
a_count = 0
for section_name, scores in sections.items():
    for s in scores:
        a_count = 0  # reset here
        if s >= 90:
            a_count += 1

Explain, in your own words, exactly which line is misplaced and why it makes a_count wrong for every section except possibly the very last student checked.


5. Planning Ahead - A Loop-Choice Checklist

Before writing any repeated-action code, build a short checklist (4-5 items) you'd personally run through to decide between a for loop, a while loop, and a list comprehension - for example, asking "do I already know exactly how many times I need to repeat this?" or "am I just building a new list from an old one, with no extra printing or side effects?" This is exactly the habit that prevents accidentally infinite loops, and helps you spot when a comprehension would be cleaner than a full loop.
