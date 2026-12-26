# NumPy for Data Manipulation (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

NumPy for Data Manipulation



What You'll Learn

In this pre-read, you'll discover:


How to pull out exactly the rows, columns, or single values you need from a NumPy array, without looping over it by hand

Why NumPy's built-in sum, mean, min, and max replace pages of manual loop code with a single line

What "reshaping" an array actually does to its data — and why it's easy to reshape something into a shape that no longer makes sense

How today's slicing-and-summarizing pattern is the exact same pattern Pandas uses to filter and describe real datasets next session



Detailed Explanation

Slicing and Indexing — Pulling Out Exactly the Data You Need

Last session you learned to build one- and two-dimensional arrays. The next natural question is: once the data is in an array, how do you get a specific piece of it back out? Slicing extracts a range of elements from an array using the start:stop syntax, while indexing extracts a single row, column, or exact value using its position.

steps = 2D array, 4 people (rows) x 5 days (columns)

steps[0]        → the whole first row (one person's full week)
steps[:, 2]     → the whole third column (everyone's Wednesday)
steps[0, 0:3]   → Monday-Wednesday for just the first person
steps[2, 3]     → one exact value: person 3's Thursday reading

A useful analogy: think of a 2D array as a seating chart — a row index picks a whole row of seats, a column index picks a whole column, and a comma lets you combine both to point at one exact seat.


Key mental model: The comma inside the square brackets always means "row selection, then column selection" — array[rows, columns] — and a bare : means "give me all of them along this axis."



Aggregate Functions — Summarizing an Array in One Line

Once you can pull data out, the next question is usually "what does this data add up to, or average out to?" NumPy's built-in aggregate functions — sum(), mean(), min(), and max() — collapse an entire array, or one axis of it, into a single summary number, without writing a loop to add things up by hand.

steps.sum(axis=1)   → total steps per person   (collapse across days)
steps.mean(axis=0)  → average steps per day     (collapse across people)
steps.min()          → the single lowest reading in the whole array
steps.max()          → the single highest reading in the whole array


Forward connection: axis=0 and axis=1 control which direction you collapse the array — this exact idea reappears, almost unchanged, as the axis parameter in Pandas' own .sum() and .mean() next session.



Reshaping Arrays — Changing Shape Without Changing Data

Sometimes the data itself is correct, but its shape doesn't match what a function or model expects. Reshaping rearranges the same values into a new shape using .reshape(), as long as the total number of elements stays the same — a 4x5 array (20 values) can become a 5x4 array, a 2x10, or a flat 1D array of 20, but never a shape that doesn't multiply out to 20.

original shape: (4, 5)   → 20 values total
.flatten()      → shape (20,)   → one long row
.reshape(5, 4)  → shape (5, 4)  → same 20 values, rearranged row by row


Watch out: Reshaping only rearranges values in the order they're stored — it does not know or care what those values originally meant. Flattening and reshaping a "4 people x 5 days" array into "5 x 4" produces a valid array, but its rows no longer line up with real days or real people unless you deliberately design the reshape to preserve that meaning. Always ask "does this new shape still mean what I think it means?" before trusting it.



Bringing It Together — From Raw Numbers to ML-Ready Arrays

Every idea in this session connects at exactly this point. Take a table of four people's daily step counts across a work week: slicing lets you pull out one person's data or one day's data on demand; the aggregate functions turn that raw table into the totals and averages a fitness app would actually display; and reshaping is what happens behind the scenes whenever that data needs to be restructured to feed into the next stage of a pipeline — say, a machine learning model that expects one long row per training example instead of a grid.

Raw array (4 people x 5 days)
        ↓ slice
One person's week / one day's readings
        ↓ aggregate
Per-person totals, per-day averages, overall min/max
        ↓ reshape (when needed)
Restructured array, ready for the next processing step

This slice → aggregate → reshape sequence is precisely what "preparing numerical data for a machine learning pipeline" means in practice — not one dramatic step, but three small, composable operations used together.


Habit worth building: Before reshaping any array, first check its .shape and do the multiplication in your head — if the numbers don't match your target shape, NumPy will raise an error rather than silently guessing what you meant.



Practice Exercises

1. Pattern Recognition — Slice, Aggregate, or Reshape?

For each request below, name which single operation (slicing, an aggregate function, or reshaping) answers it directly:

A. "Give me just Wednesday's readings for everyone."
B. "What's the average reading per person across the whole week?"
C. "I have 20 flat readings — turn them into a 4x5 grid."
D. "What was the single highest reading recorded all week?"


2. Spot The Error — The Reshape That Doesn't Fit

A student has a 1D array of 18 sensor readings and tries to run readings.reshape(4, 5), expecting a 4-row, 5-column grid.

Explain exactly why this fails, and state the one number relationship that must always hold true between an array's original shape and any shape you try to reshape it into.


3. Real-Life Application — A Weekly Fitness Summary

Using a 2D array of 4 people's daily step counts across 5 days (rows = people, columns = days), write out, in plain NumPy-style pseudocode, the three lines you'd need to report: each person's weekly total, the single most-active day across everyone, and the lowest single reading recorded all week.


4. Concept Detective — Why axis=0 and axis=1 Give Different Answers

Running steps.sum(axis=0) and steps.sum(axis=1) on the same 4x5 array produces two arrays of different lengths (one with 5 numbers, one with 4). Explain why, in terms of which direction each axis "collapses," and what each of the two resulting arrays actually represents.


5. Planning Ahead — A Checklist Before Trusting a Reshaped Array

Build a short checklist (4-5 questions) you'd run through before using a reshaped array in later code — covering whether the total element count matches, whether the new shape still groups related values together meaningfully, and how you'd catch a reshape that "worked" (didn't error) but produced nonsense groupings.
