# Data Cleaning with Pandas (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Data Cleaning with Pandas



What You'll Learn

In this pre-read, you'll discover:


Why a DataFrame that loads without any error can still be quietly full of missing or broken values

How Pandas actually represents "missing" under the hood, and the methods that find it in seconds

The real difference between filling a missing value and dropping it entirely — and how to decide which one a situation actually calls for

How apply() lets you run your own custom rule across an entire column in a single line, turning raw numbers into meaningful categories

A repeatable workflow for taking any dataset from "it loaded" to "it's actually clean"



Detailed Explanation

Why a Clean-Looking DataFrame Can Still Be Broken

Last session's four checks — .shape, .columns, .dtypes, .head() — confirm a DataFrame loaded correctly. They do not confirm every value inside it is actually usable. A missing value is a gap in the data where a reading was never recorded, lost, or left blank, and Pandas represents it internally as NaN ("Not a Number") so it can be detected and handled deliberately — rather than silently treated as a zero or an empty string.

.shape says:    (500, 6)   -> looks like a complete dataset
.dtypes says:   age: float64  -> looks like a normal numeric column

...but inside that column:
age
24.0
NaN      <- a missing reading, invisible until you look for it
31.0
NaN


Key mental model: "The file loaded" and "the data is complete" are two different claims — last session's checks confirm the first one, today's checks confirm the second.



Finding Missing Values — A Missing-Value Census

Before deciding what to do about missing data, you first have to know exactly where it is and how much of it there is. .isna() returns True/False for every single cell, and .isna().sum() adds those up per column to give an exact count of how many values are missing in each one.

df.isna()            -> a full grid of True/False, cell by cell
df.isna().sum()      -> one number per column:

age        12
city        0
income      47
signup_dt    3

A useful analogy: .isna() is like going through every row of a form with a highlighter, marking each blank field — .isna().sum() is just counting the highlighted marks per column afterward.


Common misconception: A missing value is not the same as a zero, an empty string "", or the text "N/A" typed into a cell — those are real stored values that happen to look empty. .isna() only catches Pandas' own internal NaN marker, which is exactly why messy real-world data sometimes needs a cleanup pass (like replacing the literal text "N/A" with real NaN) before .isna() can see it at all.



Deciding What to Do — Fill or Drop

Finding missing values is only half the job; the next decision is what happens to them. df.fillna(value) replaces every missing value in a column with a value you choose (like a column's mean or a sensible default), while df.dropna() removes entire rows (or columns) that contain any missing value at all.

fillna example:                      dropna example:
income                                income
24000                                 24000
NaN   -> fillna(mean) -> 31500        NaN   -> dropna() -> (row removed entirely)
39000                                 39000

A useful analogy: fillna() is like a teacher writing in a reasonable estimated score for a student who missed one quiz, so the student's average can still be calculated — dropna() is deciding that student's record is too incomplete to include in the class average at all.


Habit worth building: Before calling either one, ask "how much of this column is missing, and does a filled-in guess make the analysis more honest or less?" — a column that's 2% missing is usually safe to fill; a column that's 80% missing is often more honest to drop (or investigate) than to guess at.



Pandas apply() — Running Your Own Rule Across a Column

Once a column is clean, you often want to turn its raw values into something more meaningful than a number. df["column"].apply(function) runs a function of your own choosing against every value in a column, one at a time, and returns a new column built from whatever that function returns — letting you encode a custom business rule, not just a built-in Pandas operation.

def age_group(age):
    if age < 30:
        return "young"
    elif age < 60:
        return "middle"
    else:
        return "senior"

df["age_category"] = df["age"].apply(age_group)

Expected:

age   age_category
24    young
45    middle
67    senior


Forward connection: This exact pattern — writing a small function and running it across every row — is the same instinct behind feature engineering in Module 2, where raw columns get transformed into new ones a model can actually learn from.



Bringing It Together — A Repeatable Data-Cleaning Workflow

Every idea in this session chains into one repeatable sequence: take a freshly loaded DataFrame, run .isna().sum() to get an exact missing-value census, decide per column whether to fillna() or dropna() based on how much is missing and why, then use apply() to turn any clean raw column into a more meaningful category where useful. Confirm the result with another .isna().sum() — every count should now read 0 for the columns you've handled.

Loaded DataFrame
     |
     v  .isna().sum()
Missing-value census, column by column
     |
     v  fillna() or dropna(), decided per column
A dataset with no unresolved gaps
     |
     v  .apply() where a raw value needs a custom rule
A dataset with meaningful derived columns
     |
     v  .isna().sum() again -> confirm 0 across the board
Ready for next session's exploration


Watch out: Calling fillna() or dropna() without first running .isna().sum() means you're guessing at a problem you haven't actually measured — always find out how much is missing, and in which columns, before deciding what to do about it.



Practice Exercises

1. Pattern Recognition — Missing, Present, or Transformed?

For each situation below, say whether it describes a missing value, a present-but-unclean value, or a value created by apply():

A. A signup_date cell that shows NaN
B. An income cell that shows the text "N/A" (not Pandas' internal missing marker)
C. A new age_category column showing "middle" for a row where age was 42
D. A rating cell that was filled in using the column's average after being missing


2. Spot The Error — Filling Before Counting

A student runs df["income"].fillna(df["income"].mean()) on a dataset, then is surprised when a teammate points out that income still shows 15 missing values after this ran.

Explain the most likely reason fillna() didn't fix all 15 missing values in that column, and what step the student skipped before running it.


3. Real-Life Application — Cleaning a Messy Signup Dataset

You're handed a signups DataFrame with columns name, age, email, and referral_source. age is missing for about 5% of rows, and referral_source is missing for about 70% of rows. Decide what you'd do with each column and justify both decisions in one sentence each.


4. Concept Detective — Why the Census Comes First

A classmate says, "I'll just fill every missing value with 0 so the dataset is clean." Explain what's risky about that blanket approach, using a concrete column (like age or rating) where a 0 would quietly distort the data rather than fix it.


5. Planning Ahead — A Data-Cleaning Checklist

Build a short checklist (4-5 questions) you'd run through on any newly loaded DataFrame before trusting it enough to explore or model — covering how to find missing values, how to decide between filling and dropping, and when apply() is the right tool to reach for.
