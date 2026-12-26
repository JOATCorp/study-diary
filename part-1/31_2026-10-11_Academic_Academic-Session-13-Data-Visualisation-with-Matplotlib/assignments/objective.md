# Data Visualisation with Matplotlib - Objective

- **Assignment ID:** `84785`
- **Lecture:** Academic Session 13 - Data Visualisation with Matplotlib
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A school operations analyst keeps a daily attendance table for a coaching centre.






























Day	Students present
Monday	28
Tuesday	31
Wednesday	27
Thursday	36
Friday	40

The centre head asks whether attendance is generally rising or falling across the week. The analyst plans to use data visualisation and turn the table into a Matplotlib chart.

Which statement best explains why a chart helps with this question?
A table is better for trends because every exact value stays visible for side-by-side checks.
A chart shows the pattern at a glance, while a table needs value-by-value comparisons.
A chart is only needed when the table has more than a few hundred rows of attendance data.
A table and a chart reveal trends equally well, so the choice is purely a matter of taste.

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A QA engineer reviews a weekly defects chart built with this call.

plt.plot(weeks, defects, marker="D")

What shape marks each actual data point on this line?
Each data point is drawn as a small circle.
Each data point is drawn as a small square.
Each data point is drawn as a small triangle.
Each data point is drawn as a small diamond.

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A support team lead is building a data visualisation of resolved tickets per team with plt.bar(teams, tickets). Managers keep guessing bar heights, so the lead wants the exact count printed on top of every bar.

Which code adds the value labels correctly?
bars = plt.bar(teams, tickets) then plt.bar_label(bars)
plt.bar(teams, tickets) then plt.bar_label(teams)
bars = plt.bar(teams, tickets) then plt.bar_label(tickets)
plt.bar(teams, tickets) then plt.bar_label() alone

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A logistics analyst runs this script to compare orders by region.

import matplotlib.pyplot as plt

regions = ["North", "South", "East"]
orders = [120, 90, 150]

plt.barh(regions, orders)
plt.xlabel("Number of Orders")
plt.ylabel("Region")
plt.show()

Which description matches the chart this script draws?
Three vertical bars, regions along the x-axis and order counts on the y-axis.
Three points joined by straight lines, showing an order trend from North to East.
Three horizontal bars, regions along the y-axis and order counts on the x-axis.
Three scattered points, with regions on the y-axis and no bars drawn at all.

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A growth product manager has two numeric lists for ten marketing campaigns: ad_spend and leads. The manager wants to see how leads change as ad spend increases, with each campaign shown on its own.

Which call should the manager use?
plt.bar(ad_spend, leads) to compare each campaign as a category
plt.barh(leads, ad_spend) to list campaigns as sideways bars
plt.plot(leads, ad_spend) to join the campaigns into one trend line
plt.scatter(ad_spend, leads) to place each campaign as one point

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A business analyst wrote this script to compare two stores. Reviewers say they cannot tell which line belongs to which store.

plt.plot(months, store_a, marker="o", label="Store A")
plt.plot(months, store_b, marker="s", label="Store B")
plt.title("Monthly Sales: Store A vs Store B")
plt.xlabel("Month")
plt.ylabel("Sales (in Cr)")
plt.grid(True)
plt.show()

Which single change fixes the problem?
Add marker="o" to both calls so each line gets a distinct shape
Add plt.legend() before plt.show() so labels map to colours
Add plt.grid(True) a second time so the lines are easier to tell
Replace label= with color= so each line shows its store name

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A weather data analyst plots daily temperatures with this call.

plt.plot(days, temps, marker="s", color="green", linestyle="--")
plt.show()

Which statements about the resulting chart are correct?
Each actual data point is highlighted with a square marker.
The line is drawn solid because markers override linestyle.
The line between points is dashed and coloured green.
Grid lines appear, since adding a marker turns them on.

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A UX researcher is charting how many survey respondents picked each of five design tools. The researcher uses plt.bar() and is now polishing the chart.

Which two statements about this bar chart are correct?
Lines joining the bars would show a meaningful trend across these categories.
Passing one value such as color="red" gives every bar the same colour.
plt.bar_label() can take the list of category names to print the values.
After switching to plt.barh(), the x and y axis labels should be exchanged.

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A growth analyst records ad spend and sign-ups for six campaigns.









































Campaign	ad_spend	signups
C1	2	18
C2	4	25
C3	5	31
C4	7	38
C5	9	47
C6	10	52

The analyst wants to see how sign-ups change as ad spend increases.

Which statements about charting this data are correct?
plt.scatter(ad_spend, signups) puts spend on the x-axis and sign-ups on the y-axis.
The points rise from lower left to upper right, so the two variables are positively related.
A categorical channel column can be shown by colour, using one labelled scatter call per channel plus a legend.
Since both columns are numeric, a line plot joining the campaigns is the better tool for this relationship question.

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A customer-support manager tracks resolved tickets per month for two teams.









































Month	Team X	Team Y
Jul	42	30
Aug	38	36
Sep	45	33
Oct	51	40
Nov	49	47
Dec	56	52

The manager wants one chart that compares how both teams trend over these months.

Which of these statements hold for this data and a Matplotlib chart of it?
plt.bar() is the right chart here, because a bar plot is the standard choice for showing a trend over time.
Team X's resolved tickets rise every single month from July to December with no dip along the way.
Two plt.plot() calls, each with its own label, followed by plt.legend(), show both trends on one chart.
Team Y ends December above its July value and rises in four of its five month-to-month steps.

---
