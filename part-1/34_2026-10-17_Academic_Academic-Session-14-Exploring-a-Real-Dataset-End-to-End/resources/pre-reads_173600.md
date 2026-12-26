# Exploring a Real Dataset End-to-End (pre-reads)

- **Author:** Vinod Jantikar
- **Module:** module-1

---

Pre-Read: Exploring a Real Dataset End-to-End

This diagram shows how today's session builds on your Pandas and Matplotlib sessions, why it matters for the course path and real-world work, and where it leads next.



Notes


Previous sessions shown: Data Exploration with Pandas and Data Visualisation with Matplotlib. (The exact topics listed are a reasonable summary; your instructor may adjust them.)

Today's session: Exploring a Real Dataset End-to-End. You will load a real-world dataset in Google Colab, clean it, summarise it, make at least three charts, and explain two or three findings in plain language.

Upcoming session (tentative): What is Machine Learning? Supervised vs Unsupervised Learning. (Exact title and topics may be adjusted by your instructor.)

About the examples: The code in this pre-read uses a small housing dataset that ships with Google Colab (california_housing_train.csv), so you can try it with no downloads. It is illustrative: your instructor may use a different dataset in class, and file names, column names and results can differ. The workflow stays the same.



Before you begin: This pre-read takes about 12 to 15 minutes. Colab is optional but recommended: you can paste any code block into a cell and run it. Read through once; the live session will make everything click even deeper.



What You'll Learn

In this pre-read, you'll discover:


The seven-step workflow that takes you from a raw file to a finding: question, load, inspect, clean, summarise, chart, communicate

How to load and inspect a dataset in Google Colab with Pandas, using head(), shape, info(), describe() and isna()

How to clean a dataset: fix types, handle missing values, remove duplicates, and spot impossible or capped values, while keeping a record of every decision

How to produce a summary of key statistics with describe(), groupby() and corr()

How to build at least three charts (a histogram, a scatter plot and a bar chart) and place them together with plt.subplots()

How to turn a chart into a plain-language finding that a non-technical reader can act on, including its caveat



Detailed Explanation

The Big Idea: One Repeatable Path from Raw Data to Insight

In earlier sessions you practised one skill at a time: filtering and grouping in Pandas, then drawing charts in Matplotlib. Real projects need all of them together, in the right order. A reliable way to remember the order is this path:

1. Question  →  2. Load  →  3. Inspect  →  4. Clean  →  5. Summarise  →  6. Chart  →  7. Communicate

Think of it like cooking from a market bag of ingredients. You decide what dish you want (the question), unpack the bag (load), check what you actually got (inspect), wash and trim it (clean), taste as you go (summarise), plate it (chart) and describe it to the person eating it (communicate). Skipping the washing or the tasting is how bad meals, and bad conclusions, happen.


Habit to build: Write your question in one sentence before you load anything, for example "What is most strongly linked to house prices in this dataset?" A question keeps you from drawing every possible chart and then not knowing what to say.



Step 1 and 2: Set Up in Google Colab and Load the Data

Google Colab runs Python in your browser. Each block of code lives in a cell, and cells share the same memory, so a variable you create in one cell is available in the next.

import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("/content/sample_data/california_housing_train.csv")

pd.read_csv() reads a CSV file into a DataFrame, a table with named columns. To use your own file instead, upload it with the Files panel on the left of Colab, then use its path (or use from google.colab import files and files.upload()).


Good habit: Name the first DataFrame df and never change it. Do all your cleaning on a copy so you can always return to the original.



Step 3: Inspect Before You Trust

Before cleaning or charting anything, look at what you loaded. These five calls answer most first questions:

df.head()          # the first five rows: what does one row represent?
df.shape           # (rows, columns): how big is it?
df.info()          # column names, data types, non-missing counts
df.describe()      # count, mean, min, max and quartiles for numeric columns
df.isna().sum()    # how many values are missing in each column?

Read the output like a detective, not a typist. Ask:


What does one row stand for? (In the housing file, one row describes one small area, not one house.)

Are the data types right? A column of numbers stored as text, or a date stored as text, will break charts later.

Do the min and max make sense? A negative age or an income of zero is a warning sign.

Which columns have missing values, and how many?



Watch out: describe() only covers numeric columns by default. Text columns need value_counts() instead, for example df["ocean_proximity"].value_counts() if your dataset has such a column.



Step 4: Clean the Data, and Write Down What You Did

Cleaning means fixing problems that would mislead your analysis. Work on a copy:

clean = df.copy()

# 1. Remove exact duplicate rows
print("Duplicates:", clean.duplicated().sum())
clean = clean.drop_duplicates()

# 2. Handle missing values (only if isna() showed some)
clean = clean.dropna(subset=["median_house_value"])          # drop rows missing the target
clean["total_bedrooms"] = clean["total_bedrooms"].fillna(
    clean["total_bedrooms"].median()                         # fill a numeric gap with the median
)

# 3. Check for impossible values
print("Zero or negative incomes:", (clean["median_income"] <= 0).sum())

# 4. Add a helpful new column
clean["rooms_per_household"] = clean["total_rooms"] / clean["households"]

Common cleaning decisions and the question behind each one:




































Problem	Typical options	Question to ask first
Missing values	Drop the rows, fill with median or mean, or leave and note them	How many are missing, and does dropping them change the picture?
Duplicate rows	drop_duplicates()	Is a repeat a real second event, or a data-entry error?
Wrong data types	pd.to_numeric(), pd.to_datetime(), astype()	Will the chart or calculation treat this column the right way?
Impossible values	Remove, correct or flag them	Is it a typo, or a real but unusual case?
Outliers	Keep, cap, or analyse separately	Is it an error, or the most interesting row in the data?

Some datasets also contain capped values: a maximum that looks suspiciously common. In housing data you may see a tall pile-up of rows at the top house value in a histogram. That usually means values above a limit were all recorded as the limit. It is not an error to delete, but it is a caveat to mention in your findings.


Habit to build: Keep a short cleaning log in a text cell: "Dropped 0 duplicates. Filled 207 missing bedroom counts with the median. Noticed house values capped at the top." Anyone reading your notebook, including future you, should be able to see what changed and why.



Step 5: Summarise with Key Statistics

Statistics give you numbers to back up what charts will show. Three tools cover most needs:

# Overall picture of one column
clean["median_house_value"].describe()

# Compare groups: average house value by income band
clean["income_band"] = pd.cut(
    clean["median_income"],
    bins=[0, 2, 4, 6, 8, 20],
    labels=["Very low", "Low", "Middle", "High", "Very high"],
)
band_avg = clean.groupby("income_band", observed=True)["median_house_value"].mean()
print(band_avg)

# How strongly are columns related?
cols = ["median_income", "median_house_value", "housing_median_age", "rooms_per_household"]
clean[cols].corr()


describe() gives count, mean, spread (std), minimum, quartiles and maximum.

groupby() with mean() compares categories, exactly like the city-average example from the Pandas session. pd.cut() turns a numeric column into labelled bands so it can be grouped.

corr() returns correlation, a number from -1 to +1. Near +1 means two columns tend to rise together, near -1 means one rises as the other falls, and near 0 means no straight-line relationship.



Common misconception: Correlation is not causation. If income and house value move together, the data does not prove that income causes higher prices. Always say "is linked to" or "tends to go with", not "causes".



Step 6: Build at Least Three Charts

Choose each chart by the question it answers, as in the Matplotlib session. Here are three that fit this workflow:


























Question	Chart	Why
What does the spread of house values look like?	Histogram	One numeric column, shape of the distribution
Is income linked to house value?	Scatter plot	Two numeric columns, one point per row
Which income band has the highest average value?	Bar chart	Categories compared, built from your groupby()

A scatter plot (plt.scatter) is new: each row becomes a dot, with one column on the x-axis and another on the y-axis. It is the quickest way to see whether two numbers move together. With thousands of points, use alpha (transparency) and a small s (dot size) so overlapping dots stay readable.

Put the three charts side by side with plt.subplots(), the pattern from last session:

fig, axes = plt.subplots(1, 3, figsize=(16, 4))

axes[0].hist(clean["median_house_value"], bins=30, color="steelblue")
axes[0].set_title("Distribution of House Values")
axes[0].set_xlabel("Median house value ($)")
axes[0].set_ylabel("Number of areas")

axes[1].scatter(clean["median_income"], clean["median_house_value"], alpha=0.2, s=5, color="coral")
axes[1].set_title("Income vs House Value")
axes[1].set_xlabel("Median income (tens of thousands of $)")
axes[1].set_ylabel("Median house value ($)")

axes[2].bar(band_avg.index.astype(str), band_avg.values, color="seagreen")
axes[2].set_title("Average House Value by Income Band")
axes[2].set_xlabel("Income band")
axes[2].set_ylabel("Average house value ($)")
axes[2].tick_params(axis="x", rotation=30)

plt.tight_layout()
plt.savefig("housing_overview.png", dpi=150, bbox_inches="tight")
plt.show()

Every chart has a title and both axis labels, and plt.savefig() saves the figure as an image you can paste into a report or slide. An optional fourth view is a correlation heatmap, which shows the whole corr() table as colours:

corr = clean[cols].corr()
plt.imshow(corr, cmap="coolwarm", vmin=-1, vmax=1)
plt.xticks(range(len(cols)), cols, rotation=45, ha="right")
plt.yticks(range(len(cols)), cols)
plt.colorbar(label="Correlation")
plt.title("Correlation Between Key Columns")
plt.tight_layout()
plt.show()


Watch out: More charts are not better. Three charts that each answer a clear question beat ten charts that nobody can connect. If you cannot say in one sentence what a chart shows, it does not belong in your story yet.



Step 7: Communicate Findings in Plain Language

A chart is not a finding until you say what it means. A strong finding has four parts:

What you saw  +  the number  +  why it matters  +  a caveat


























Part	Example (fill in your own numbers)
What you saw	Areas with higher median income tend to have higher median house values
The number	The correlation is about <value from corr()>, and the highest income band averages <value> against <value> for the lowest
Why it matters	Income is one of the strongest single signals of price in this dataset, so it is a good candidate to use when predicting prices later
A caveat	This shows a link, not a cause, and house values are capped at the top, so the highest-priced areas are understated

Rules for writing it well:


Choose two or three findings. A list of ten tells the reader nothing is important.

Use everyday words and real numbers: "about twice as high", not "a statistically significant positive coefficient".

Link each finding to a chart so the reader can see it for themselves.

State one limitation honestly. It makes your work more trustworthy, not less.

Finish with a next step: a question the data raised, or what you would check next.



Habit to build: Read your finding out loud to someone who has never seen the data. If they cannot repeat it back to you, simplify it.



Putting It Together: A Notebook Skeleton

A well-organised notebook is a story in order. Use text cells for headings and your cleaning log, and code cells for the steps:

# 1. Question (text cell): What is most strongly linked to house prices?

# 2. Load
df = pd.read_csv("/content/sample_data/california_housing_train.csv")

# 3. Inspect
df.head(); df.shape; df.info(); df.describe(); df.isna().sum()

# 4. Clean (log every decision in a text cell)
clean = df.copy()
clean = clean.drop_duplicates()

# 5. Summarise
clean["median_house_value"].describe()
clean[cols].corr()

# 6. Chart (three or more, with titles and labels)
fig, axes = plt.subplots(1, 3, figsize=(16, 4))

# 7. Communicate (text cell): two or three findings in plain language

Run the notebook from top to bottom (Runtime → Restart and run all) before you share it. If it runs without errors, someone else can follow your work.


Common Pitfalls


Charting before inspecting. A wrong data type or a capped maximum can make a chart look fine and mean something else.

Editing the original DataFrame. Work on a copy so you can start over.

Cleaning silently. If you drop or fill values without noting it, nobody, including you, can trust the result later.

Reading cause into correlation. "Linked to" is the honest phrase.

Skipping the caveat. Every dataset has limits: who is included, what was capped, how old it is.



Mental Map

Here's how the pieces of today's session connect, and where they lead next in the course.



💡 Notice the shape: load and inspect tell you what you really have; cleaning makes it trustworthy; summaries give you numbers; charts let you see them; communication turns them into a message someone can act on; and the whole path is what every machine learning project starts from.



Practice Exercises

No pressure. These warm up your brain before class. Each takes 2 to 5 minutes.

1. Order the Workflow

These steps are out of order: draw a bar chart, check for missing values, write two findings, load the CSV, drop duplicate rows, decide what question to ask, compare group averages. Put them in the right order and say which of the seven workflow steps each belongs to.


💡 Hint: revisit the seven-step path at the top of the Detailed Explanation.



2. Inspect Like a Detective

You run df.describe() on a customer dataset and see: age minimum = -3, age maximum = 214, income count = 940 while other columns show 1,000. List three problems this output points to, and say how you would investigate each one before deciding what to do.


💡 Hint: look at the min, max and count rows, then revisit Step 3.



3. Make a Cleaning Decision

In a dataset of 2,000 rows, 12 rows are missing price and 600 rows are missing size_sqft. For each column, would you drop the rows, fill the gaps, or leave them? Justify each choice in two sentences, and write the one line you would add to your cleaning log.


💡 Hint: compare how many rows each choice affects, then revisit the cleaning table in Step 4.



4. Pick the Chart

For each question, name the best chart and the Pandas step you would run first:

A. "Are taller people in this dataset also heavier?"
B. "Which of five product categories sells the most on average?"
C. "How are customer ages spread out?"
D. "Did monthly sales rise or fall this year?"


💡 Hint: revisit the question-to-chart table in Step 6, and the chart types from the Matplotlib session.



5. Turn a Chart into a Finding

A scatter plot shows dots rising from bottom-left to top-right, and corr() gives 0.68 between hours studied and exam score. Write a four-part finding (what you saw, the number, why it matters, a caveat) in plain language for a teacher who has never opened a notebook.


💡 Hint: use the four-part table in Step 7, and avoid the word "causes".



6. Plan Your Own Mini-Project

Pick any small dataset you are curious about (cricket scores, a Kaggle file, a public data portal). Write your one-sentence question, the three charts you would make and what each would answer, and the two findings you would hope to be able to report.


💡 Hint: start from the question, then choose charts by the question each one answers.




You're all set! You now have a full path from a raw file to a finding you can explain: question, load, inspect, clean, summarise, chart, communicate. Walk into today's session ready to open real data, ask it questions and say what you found, because exploring data is a skill that grows with every dataset you try.
