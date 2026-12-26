# What is Data Science? Structured Data and Descriptive Statistics (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

What is Data Science? Structured Data and Descriptive Statistics



What You'll Learn

In this pre-read, you'll discover:


What "data science" actually means as a job and a discipline — and two or three real fields where people practice it every day

The difference between structured data (the neat rows-and-columns kind) and unstructured data (text, images, audio) — and why that difference changes how you work with it

How to compute the mean, median, and mode of a dataset in Python, and when each one tells you something the others don't

What standard deviation actually measures, and why "the average is 50" is an incomplete sentence without it



Detailed Explanation

What Data Science Actually Is (and Where It Shows Up)

You've spent the last two sessions writing Python — functions, loops, files. Today the lens widens: what is all of that for?

Data science is the practice of extracting useful insight and predictions from data using a mix of programming, statistics, and domain knowledge. It's less a single skill and more a combination of three things working together: the coding you already know, the statistical thinking you start today, and enough context about a specific field (healthcare, retail, sports) to know which questions are worth asking.

A few concrete fields where this shows up daily:


Healthcare — predicting which patients are at risk of readmission from their medical history

E-commerce/Retail — recommending products, forecasting demand, and pricing dynamically based on past sales

Finance — flagging potentially fraudulent transactions in real time

Sports analytics — deciding player value and game strategy from performance data



Mental model: Data science is not "coding" and it is not "statistics" — it's the overlap. A brilliant statistician who can't code, and a brilliant coder who doesn't understand what a mean actually implies, both stall at the same wall. You're building both halves at once.



Structured vs. Unstructured Data

Not all data looks the same, and the shape of your data determines what tools you can use on it.

Structured data is data that fits neatly into rows and columns — a spreadsheet of orders, a table of student grades, a CSV of sensor readings. Each row is one record, each column is one attribute, and every cell has a predictable type (a number, a date, a short category).

Unstructured data is everything that doesn't fit that mold — a paragraph of customer reviews, a photo, an audio clip, a video. There's no fixed "column" for the third word of a sentence or the top-left pixel of an image; the information is there, but it isn't pre-organised into a table.

Structured                         Unstructured
-----------------------------      -----------------------------
order_id | amount | city           "Delivery was late but the
1001     | 450.00 | Pune           product quality was great!"
1002     | 220.50 | Delhi          [customer_review.txt]

→ Fixed columns, predictable       → Free-form, no fixed columns,
  types, easy to query directly      needs extra processing first

Most of what you'll do in this course's early modules — including today — works on structured data, because it's the easier starting point: you can jump straight to computing a mean or a median. Unstructured data (text, images) needs to be converted into a structured, numeric form before most of these same statistical tools apply — a topic later modules build toward.


Watch out: A spreadsheet full of free-text comments in one column is still, technically, "structured" as a file — but that one column is unstructured content. Structured vs. unstructured describes the data itself, not just the file format it's stored in.



Mean, Median, and Mode — Three Ways to Describe "Typical"

Once you have structured, numeric data, the first question is almost always: what does a "typical" value look like? There isn't one right answer — there are three common ones, and they can disagree.

Mean (average) is the sum of all values divided by how many values there are. It's the most familiar measure, and it's sensitive to every single value in the dataset — including extreme ones.

Median is the middle value when everything is sorted in order. If there's an even number of values, it's the average of the two middle ones. Unlike the mean, the median doesn't care how extreme the biggest or smallest value is — it only cares about position.

Mode is the value that appears most often. It's the only one of the three that also makes sense for non-numeric data (the most common city in a customer list, for instance).

sales = [220, 250, 240, 260, 235, 5000]   # one huge outlier: 5000

mean(sales)    # 1034.17 — pulled way up by the 5000
median(sales)  # 245.0 — barely moves, it just looks at the middle position
mode(sales)    # 220 — with no value repeating, mode just returns the first
               # value seen; mode is only meaningful when something repeats


Key habit: Whenever you see "the average," ask yourself whether an outlier could be dragging it around. If the mean and median are far apart, that gap itself is telling you something about your data's shape.



Standard Deviation — Measuring How Spread Out the Data Is

Knowing the "typical" value is only half the picture. Two datasets can have the exact same mean and look completely different — one tightly clustered, one wildly scattered.

Standard deviation is a number that measures, on average, how far each value in a dataset sits from the mean. A small standard deviation means most values sit close to the mean (consistent data); a large standard deviation means values are spread out widely (inconsistent data).

Dataset A: [48, 49, 50, 51, 52]     mean = 50, low spread
Dataset B: [10, 30, 50, 70, 90]     mean = 50, high spread

Both have the same mean — but Dataset B's standard deviation
is much larger, because its values swing much further from 50.

In Python, you'll typically compute this with the statistics module (statistics.stdev()) or, once you meet it later, NumPy's np.std(). Both walk through the same idea: find how far each value is from the mean, square those differences (so negatives don't cancel positives), average them, and take the square root.


Forward connection: Standard deviation is the concept you'll lean on constantly from here — in Probability Basics next session ("how likely is a value far from the average?"), and much later when judging whether a machine learning model's errors are small and consistent, or large and erratic.



Bringing It Together: From Raw Numbers to a First Read on Data

Put these ideas side by side and you have the beginning of a real analytical workflow: look at a table of structured data, decide whether the "typical" value is best described by the mean, median, or mode, and then check the standard deviation to see whether that typical value is actually representative or misleading.

1. Is the data structured (rows/columns) or unstructured (text/image)?
        ↓ (structured → proceed)
2. Compute mean, median, mode — do they roughly agree?
        ↓ (if not, investigate why — outliers? skew?)
3. Compute standard deviation — is the data tightly clustered or spread out?
        ↓
4. Now you can describe the dataset honestly, not just with one number

This four-step habit — structure check, central tendency, spread, honest description — is exactly what a data scientist does before touching any model. Next session, you'll extend this into probability: instead of just describing data you already have, you'll start reasoning about the likelihood of values you haven't seen yet.


Practice Exercises

1. Pattern Recognition — Structured or Unstructured?

For each of the following, decide whether it's structured or unstructured data, and explain the one detail that gave it away:

A. A spreadsheet of daily temperature readings by city
B. A folder of scanned handwritten doctor's notes
C. A table of student names, roll numbers, and exam scores
D. A collection of customer support call recordings


2. Spot The Error — The Misleading Average

A store manager says: "Our average order value is ₹2,500, so most of our customers are big spenters." Their actual order values for the week were: ₹300, ₹280, ₹310, ₹295, ₹320, ₹18,000.

What did the manager get wrong, and which measure (mean, median, or mode) would have given a more honest picture of a "typical" customer? Explain your reasoning.


3. Real-Life Application — Choosing the Right "Typical"

You're analysing three different datasets for a company:


Salaries at a company with a few very highly-paid executives

Shoe sizes sold in a single store on one day

Customer satisfaction ratings on a 1–5 scale, where "4" is by far the most common answer


For each, say whether mean, median, or mode would best describe the "typical" value, and why.


4. Concept Detective — Same Mean, Different Story

Two delivery services both report an average delivery time of 30 minutes. Service A's standard deviation is 2 minutes; Service B's is 25 minutes. Both numbers are technically true "on average." Explain in plain language why a customer might have a very different experience with each service, even though the headline number is identical.


5. Planning Ahead — Your First-Look Checklist

You've just been handed a new dataset for the first time. Build a short checklist (4–5 steps) of what you would check first, using this session's ideas (structured vs. unstructured, mean/median/mode, standard deviation) before you'd feel comfortable saying anything about what the data "typically" looks like.
