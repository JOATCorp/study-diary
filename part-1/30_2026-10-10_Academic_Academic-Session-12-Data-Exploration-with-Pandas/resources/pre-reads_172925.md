# Data Exploration with Pandas (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Data Exploration with Pandas



What You'll Learn

In this pre-read, you'll discover:


How to pull out exactly the rows you care about from a DataFrame using boolean conditions — and how to combine several conditions at once

How sorting a DataFrame reveals who's at the top or bottom of any metric, instantly

How groupby() turns a flat table of individual rows into category-level summaries — averages, counts, totals — per group

Why apply() exists for the cases no built-in Pandas function covers, and how to write your own small transformation rule

How filtering, sorting, and grouping combine into a single real workflow that answers an actual business question



Detailed Explanation

Filtering Rows — Answering "Which Customers Match This?"

Once a dataset is clean, the first thing you almost always want to do is narrow it down to the rows that matter for your question. Pandas does this with boolean indexing: you write a condition that evaluates to True or False for every row, and pass it inside square brackets to keep only the True rows.

mumbai_customers = customers[customers["city"] == "Mumbai"]
older_customers  = customers[customers["age"] > 30]

To combine multiple conditions, use & (and) and | (or) — not Python's plain and/or, which don't work element-by-element on a column — and wrap each condition in parentheses:

high_value_mumbai = customers[(customers["city"] == "Mumbai") & (customers["income"] > 35000)]


Watch out: Forgetting the parentheses around each condition when using & or | is the single most common filtering error — Python's operator precedence will try to evaluate & before the comparisons, raising a confusing error.



Sorting — Putting Rows in a Meaningful Order

Filtering answers "who qualifies?" — sorting answers "who's first?" sort_values() reorders the DataFrame by one or more columns, ascending by default.

by_income_desc = customers.sort_values("income", ascending=False)
by_city_then_income = customers.sort_values(["city", "income"], ascending=[True, False])

Sorting by multiple columns works like a tiebreaker: rows are ordered by the first column, and whenever two rows tie on it, the second column decides the order between them. This is exactly how you'd answer "within each city, who earns the most?" without grouping at all — just sort and read down the list.


Key habit: Sorting doesn't change your original data unless you reassign it or pass inplace=True — customers.sort_values(...) on its own just returns a new, sorted view. Save it to a variable if you want to keep using it.



Grouping and Summarizing — From Individual Rows to Category Patterns

Filtering and sorting still show you individual rows. groupby() does something different: it collapses many rows into one summary row per category, using an aggregation function you choose — mean(), sum(), count(), and others.

avg_income_by_city = customers.groupby("city")["income"].mean()
customers_per_city  = customers.groupby("city")["name"].count()

Conceptually:
  All rows  →  split into groups by "city"  →  apply mean() to each group's income
            →  one summary number per city, not per customer

You can also compute several aggregations at once with .agg():

city_summary = customers.groupby("city")["income"].agg(["mean", "count", "max"])


Common misconception: groupby() alone does nothing visible — customers.groupby("city") just creates a grouping object. Nothing is computed until you chain an aggregation like .mean() or .agg() onto it.



apply() — When No Built-In Function Does What You Need

Pandas has built-in functions for the common cases — mean(), sum(), string methods, and so on — but sooner or later you'll need a transformation that's specific to your own business rule, with no ready-made function for it. That's what apply() is for: it runs a function of your own choosing on every row (or every value in a column).

def income_bracket(income):
    if income >= 45000:
        return "High"
    elif income >= 37000:
        return "Mid"
    else:
        return "Low"

customers["income_bracket"] = customers["income"].apply(income_bracket)

The function you pass to apply() can be as simple or as involved as the rule requires — the point is that Pandas has no idea what "High," "Mid," and "Low" should mean for your business, so you write exactly that logic once and apply() runs it everywhere.


Habit to build: Reach for a built-in Pandas function first — it's almost always faster and simpler. Use apply() specifically when you've checked and no built-in option expresses the rule you need.



Putting It Together — A Full Filter → Sort → Group Workflow

Real analysis rarely uses just one of these tools in isolation — it chains them. A typical question like "which city has the most high-value customers, and who are they?" needs all three:

# Step 1: Filter to high-value customers only
high_value = customers[customers["income"] > 40000]

# Step 2: Sort them so the highest earners appear first within the filtered set
high_value_sorted = high_value.sort_values("income", ascending=False)

# Step 3: Group the filtered set by city to see where high-value customers concentrate
high_value_by_city = high_value.groupby("city")["name"].count()

Notice the order: filter first (narrow to what matters), then sort or group on what's left. Doing it in the wrong order — grouping the entire unfiltered dataset, for instance — would mix in customers you never meant to include.


Forward-looking connection: Every summary you produce this way — a filtered table, a sorted ranking, a grouped average — is exactly the kind of result you'll hand to Matplotlib next session to turn into a chart.



Practice Exercises

1. Pattern Recognition — Which Tool Does the Job?

For each task below, state whether it calls for filtering, sorting, groupby(), or apply() (more than one may apply):

A. "Show me only customers from Delhi."
B. "Rank all customers from highest to lowest income."
C. "What's the average age in each city?"
D. "Label each customer as 'Young' or 'Senior' based on a custom age cutoff."


2. Spot The Error — The Broken Filter

A teammate writes this code to find customers who are either from Mumbai or over age 40, but it raises an error:

result = customers[customers["city"] == "Mumbai" or customers["age"] > 40]

What's wrong with this line, and what's the one-line fix?


3. Real-Life Application — Finding the Target Segment

Using the cleaned customers dataset (Aisha, Ben, Carlos, Elena, Farid, Grace, Hassan — ages, cities, and incomes all filled in from last session), write the Pandas code to find all customers over age 30 with income above ₹40,000, sorted by income descending. State which customers would appear in the result.


4. Concept Detective — Why Doesn't groupby() Show Anything?

A student runs customers.groupby("city") and is confused that nothing prints except a strange object description, not a table of numbers. Explain what's happening and what they need to add to actually see city-level averages.


5. Planning Ahead — Designing a Multi-Step Query

Before writing code, sketch (in words) the filter → sort → group steps you'd use to answer: "Which city has the highest average income among customers under age 35?" Name the exact order of operations and why that order matters.
