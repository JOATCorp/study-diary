# Data Visualisation with Matplotlib (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Data Visualisation with Matplotlib



What You'll Learn

In this pre-read, you'll discover:


How to choose between a line chart, a bar chart, and a histogram based on what kind of question you're actually asking

How to build each of the three chart types in Matplotlib, from a dataset you already know how to filter and group

How to read a chart back in plain language — what its shape or pattern actually tells you about the data behind it

How titles, axis labels, color, and grid lines turn a technically-correct chart into one someone else can actually understand

How plt.subplots() lets you show two related charts side by side in a single figure for easy comparison



Detailed Explanation

Matching the Question to the Picture — Why Chart Type Choice Matters

Before writing a single line of Matplotlib code, the real decision is which chart type actually answers your question. A line chart, a bar chart, and a histogram each answer a fundamentally different kind of question, and picking the wrong one can make a true finding look confusing or misleading.

"How did something change over time?"        → Line chart
"How do categories compare to each other?"    → Bar chart
"What's the shape/spread of one variable?"    → Histogram

Last session you already produced the raw materials for all three without realizing it: a groupby() summary is bar-chart-ready, a single numeric column is histogram-ready, and any data indexed by time or sequence is line-chart-ready.


Habit to build: Before opening Matplotlib, say your question out loud first — "I want to compare cities" points you straight to a bar chart; "I want to see how signups changed month to month" points you straight to a line chart.



Line Charts — Showing Change Over Time

A line chart plots a sequence of values connected by lines, and it is the right choice specifically when your x-axis represents an ordered progression — almost always time.

plt.plot(months, new_customers)

Jan → Feb → Mar → Apr → May → Jun
 12     18    15    22    27    24     (new customers signed up each month)

The line itself is what makes a trend visible — rising, falling, flat, or oscillating — in a way a plain list of six numbers doesn't immediately show.


Watch out: A line chart implies continuity between points — it visually suggests values existed between January and February, which isn't literally true for monthly totals. It's still the right chart for trend questions, but be aware of what the connecting line is quietly implying.



Bar Charts — Comparing Categories

A bar chart uses the height (or length) of bars to compare a value across separate, unordered categories — exactly what a groupby() summary produces.

plt.bar(cities, avg_income_by_city)

Chennai |████████████████████  43500
Delhi   |███████████████████   40500
Mumbai  |█████████████████     36500
Pune    |██████████████████████ 46250

Bar charts make it immediate which category is highest or lowest — something that's technically visible in a groupby table too, but takes a moment of reading rather than an instant glance.


Common misconception: A bar chart's categories don't have an inherent order the way a line chart's x-axis does — don't read anything into which city happens to be plotted first unless you deliberately sorted them that way first.



Histograms — Seeing the Shape of a Single Variable

A histogram takes one numeric column, splits its range into "bins," and shows how many values fall into each bin — revealing the shape of a distribution, not a comparison between named categories.

plt.hist(customers["income"], bins=5)

32000-36500  |██       (2 customers)
36500-41000  |█        (1 customer)
41000-45500  |███      (3 customers)
45500-50000  |█        (1 customer)

This is the same "shape of the data" idea you may have met conceptually elsewhere — a histogram is how you actually see it, rather than just describe it in words.


Key habit: Always check how many bins you're using before trusting a histogram's shape — too few bins hides real structure, too many bins makes small, noisy datasets look falsely detailed.



Making Charts Clear — Titles, Labels, Color, and Grid Lines

A chart with no title or axis labels forces the viewer to guess what they're looking at — and a chart that gets shared outside your notebook needs to stand on its own.

plt.bar(cities, avg_income_by_city, color="steelblue")
plt.title("Average Income by City")
plt.xlabel("City")
plt.ylabel("Average Income (₹)")
plt.grid(axis="y", alpha=0.3)

Each addition answers a specific missing question for the viewer: the title says what the chart is about, the axis labels say what the numbers and categories mean, color can highlight a category of interest, and light grid lines make it easier to read specific values off the bars without cluttering the chart.


Habit to build: Treat plt.title(), plt.xlabel(), and plt.ylabel() as mandatory, not optional — a chart without them is only useful to the person who already knows what it shows.



Showing Two Charts Together with plt.subplots()

Sometimes one chart isn't enough — comparing a bar chart of averages next to a histogram of the full distribution tells a richer story than either alone. plt.subplots() creates a figure containing multiple chart "slots" arranged in a grid, which you then fill in one at a time.

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].bar(cities, avg_income_by_city, color="steelblue")
axes[0].set_title("Average Income by City")

axes[1].hist(customers["income"], bins=5, color="coral")
axes[1].set_title("Income Distribution")

plt.tight_layout()
plt.show()

axes[0] and axes[1] behave like two independent mini-charts you style separately, which is why each line above targets one or the other by index. plt.tight_layout() is a small finishing touch that prevents the two subplots' titles and labels from overlapping each other.


Forward-looking connection: Next session reuses exactly this subplots pattern, alongside a correlation heatmap, to explore a brand-new real-world dataset end-to-end.



Practice Exercises

1. Pattern Recognition — Which Chart Fits?

For each question below, state whether a line chart, bar chart, or histogram is the right choice:

A. "How did average order value change week over week this quarter?"
B. "How is customer age distributed across our entire customer base?"
C. "Which of our four regions has the highest average income?"
D. "Did daily website visits trend upward over the last 30 days?"


2. Spot The Error — The Unlabeled Chart

A teammate shows you a bar chart with four tall bars of different heights and no title, axis labels, or legend. What specifically is wrong with this chart, and what two or three additions would make it usable by someone outside your team?


3. Real-Life Application — Choosing and Justifying a Chart

Using last session's city-level average income summary (Chennai: 43500, Delhi: 40500, Mumbai: 36500, Pune: 46250), decide which chart type you'd use to present this to a regional manager, and write two sentences justifying your choice over the other two chart types.


4. Concept Detective — Why Does Bin Count Change the Story?

A student plots a histogram of customer incomes with 2 bins and sees a flat, uninformative shape; a classmate plots the same data with 20 bins and sees a jagged, noisy shape. Explain why the same data produces two such different-looking histograms, and what a reasonable middle ground might look like.


5. Planning Ahead — Designing a Two-Chart Comparison

Before writing any code, sketch (in words) a plt.subplots() layout that would let a viewer compare "which city has the most customers" against "how spread out customer incomes are" in one figure. Name which chart type goes in each slot and why.
