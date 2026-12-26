# Data Visualisation with Matplotlib - Subjective

- **Assignment ID:** `84786`
- **Lecture:** Academic Session 13 - Data Visualisation with Matplotlib
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write one Matplotlib script that draws a labelled line chart comparing monthly app sign-ups for the North and South regions.

You are a data analyst at a mobile app company. The marketing head wants a data visualisation of both regional trends on a single chart. Anyone reading the chart must be able to tell the two regions apart without asking you.

2. Approach:


Import the pyplot module from Matplotlib with its standard alias.

Draw the North series as a line with circle markers and a label of "North".

Draw the South series as a dashed line with square markers and a label of "South".

Add the title "Monthly Sign-ups: North vs South", the x-axis label "Month" and the y-axis label "Sign-ups".

Show the legend and turn on the grid lines.

Display the finished figure as the last step.


3. Expected Output:

Sample input (monthly sign-ups):

months = Jan, Feb, Mar, Apr, May, Jun
north  = 120, 135, 128, 150, 162, 170
south  = 100, 118, 125, 122, 140, 158

Expected output for that input (one chart window showing):

- Title: Monthly Sign-ups: North vs South
- X-axis labelled "Month", showing Jan to Jun
- Y-axis labelled "Sign-ups"
- North: solid line with circle markers at each month
- South: dashed line with square markers at each month
- A legend naming North and South
- Grid lines visible behind both lines

4. Starter Code:

import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
north = [120, 135, 128, 150, 162, 170]
south = [100, 118, 125, 122, 140, 158]

# TODO: draw the North line with circle markers and a label

# TODO: draw the South line as a dashed line with square markers and a label

# TODO: add the title and both axis labels

# TODO: show the legend and turn on the grid

plt.show()

Bonus (Optional):

Below the line chart, draw a second chart. Show June sign-ups for both regions as horizontal bars, print each value on its bar, and swap the axis labels to suit horizontal bars. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
