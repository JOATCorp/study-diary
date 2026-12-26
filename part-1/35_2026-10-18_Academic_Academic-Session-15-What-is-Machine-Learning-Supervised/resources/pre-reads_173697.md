# Academic Session 15 - What is Machine Learning? Supervised vs Unsupervised Learning (pre-reads)

- **Author:** Vinod Jantikar
- **Module:** module-1

---

Pre-Read: What is Machine Learning? Supervised vs Unsupervised Learning

This diagram shows how today's session builds on your Pandas, Matplotlib and end-to-end data exploration sessions, why it matters for the course path and real-world work, and where it leads next.



Notes


Previous sessions shown: Data Exploration with Pandas and Matplotlib, and Exploring a Real Dataset End-to-End. (The exact topics listed are a reasonable summary; your instructor may adjust them.)

Today's session: What is Machine Learning? Supervised vs Unsupervised Learning. You will learn what machine learning is, how it differs from writing explicit rules, how supervised and unsupervised learning differ, and how to identify the input features and the target label in a dataset using Python in Google Colab.

Upcoming session (tentative): Building a First Model with Scikit-learn. (Exact title and topics may be adjusted by your instructor.)

About the examples: The code in this pre-read uses the small housing dataset that ships with Google Colab (california_housing_train.csv) and the built-in Iris flower dataset from Scikit-learn, so you can try everything with no downloads. It is illustrative: your instructor may use different datasets in class, and file names, column names and results can differ. The ideas stay the same.

No maths needed today. You will see a few lines of model code so the idea feels real, but you do not need to understand how the models work inside yet. Today is about the concepts and the vocabulary.



Before you begin: This pre-read takes about 12 to 15 minutes. Colab is optional but recommended: you can paste any code block into a cell and run it. Read through once; the live session will make everything click even deeper.



What You'll Learn

In this pre-read, you'll discover:


What machine learning (ML) is, and how learning from examples differs from writing explicit rules in code

What features, a label (target) and training data mean

The difference between supervised learning (data with labels) and unsupervised learning (data without labels), with real-world examples of each

The two main kinds of supervised problems: classification (predict a category) and regression (predict a number)

How to identify the input features and the target label in a dataset using Pandas in Google Colab

A simple checklist for deciding which type of learning a problem needs



Detailed Explanation

The Big Idea: Learning from Examples Instead of Writing Rules

Until now, when you wanted a program to do something, you wrote the rules yourself. This is traditional programming:

Rules + Data  →  Program  →  Answers

Machine learning flips this around. You give the computer data and the answers, and it works out the rules itself:

Data + Answers  →  Machine Learning  →  Rules (a model)

The set of rules the computer finds is called a model. Once you have a model, you can give it new data and it produces answers for cases it has never seen.

Think of teaching a child to recognise mangoes. You could hand over a rulebook ("yellow-orange skin, oval, sweet smell, one large seed..."), but that rulebook will never cover every mango. Or you could show the child hundreds of mangoes and say "mango" or "not a mango" each time. After enough examples, the child can recognise a mango they have never seen. Machine learning works like the second approach.


Simple definition: Machine learning is a way of building programs that learn patterns from data instead of following rules written by a person.



Why Not Just Write Rules?

Rules work well when the logic is simple, fixed and fully known. For example, converting Celsius to Fahrenheit:

def to_fahrenheit(celsius):
    return celsius * 9 / 5 + 32   # a rule we already know

But some problems are too messy for hand-written rules. Consider a spam filter. You might start with rules like this:

def is_spam(message):
    if "lottery" in message.lower():
        return True
    if "free money" in message.lower():
        return True
    return False

This breaks quickly. Spammers change their wording, and new tricks appear every week. You would never finish writing rules.




































Explicit rules	Machine learning
Who writes the logic?	A person	The computer finds it from data
Works best when	Logic is simple, fixed and known	Logic is complex, hidden or keeps changing
What you provide	Rules	Examples (data, often with answers)
When things change	Rewrite the rules by hand	Retrain on new data
Example	Tax calculation, unit conversion	Spam detection, price prediction

Here is a tiny taste of learning from examples. Instead of telling the computer the Celsius-to-Fahrenheit rule, we show it five examples and let it find the pattern:

import pandas as pd
from sklearn.linear_model import LinearRegression

data = pd.DataFrame({
    "celsius":    [0, 10, 20, 30, 40],
    "fahrenheit": [32, 50, 68, 86, 104],
})

model = LinearRegression()
model.fit(data[["celsius"]], data["fahrenheit"])   # learn from the examples

new_value = pd.DataFrame({"celsius": [25]})
print(model.predict(new_value))                    # about 77

The computer was never told "multiply by 9/5 and add 32". It found that pattern from the examples. The call to fit() is the learning step, and predict() uses what was learned. You will build models like this yourself in the next session.


Common misconception: Machine learning is not magic and it does not "think". It finds patterns in the data it was given. If the data is poor or unrepresentative, the model will be poor too.



The Vocabulary: Features, Label and Training Data

Every machine learning dataset can be described with three ideas.


Features are the input columns: the facts the model looks at. They are also called inputs, predictors or independent variables. By convention they are called X.

Label (or target) is the answer you want the model to predict. It is also called the output or dependent variable. By convention it is called y.

Training data is the set of rows the model learns from.


Here is a small example, a table of houses:






























size_sqft	bedrooms	city	price
900	2	Pune	45 lakh
1,400	3	Mysuru	62 lakh
1,100	2	Pune	52 lakh


Features (X): size_sqft, bedrooms, city

Target (y): price


One row is one example. The model studies many rows to learn how the features relate to the target. Then, given the features of a new house, it can estimate the price.


Habit to build: For any dataset, ask two questions straight away: "What does one row represent?" and "What am I trying to predict?" The second answer is your target. Everything else you decide to use is a feature.



Supervised Learning: Learning with Labels

In supervised learning, every training row comes with the correct answer. The word "supervised" means a teacher has already marked the answers, like a student practising with an answer key.

Features (X)  +  Label (y)   →   Model learns the link   →   Predicts y for new rows

Real-world examples:




































Problem	Features (X)	Label (y)
Is this email spam?	Words in the email, sender, links	spam / not spam
How much will this house cost?	Size, location, age, rooms	Price in rupees
Will this customer leave next month?	Usage, complaints, plan type	will leave / will stay
Which flower is this?	Petal and sepal measurements	Species name
How many units will we sell tomorrow?	Day, festival, past sales	Number of units

Supervised learning has two main flavours, depending on what kind of answer the label is:


Classification: the label is a category. Examples: spam or not spam, flower species, will leave or stay.

Regression: the label is a number. Examples: house price, units sold, tomorrow's temperature.


A quick test: if the answer is a name or a group, it is classification. If the answer is an amount you could do arithmetic on, it is regression.


Watch out: Numbers can hide categories. A column of 0s and 1s meaning "no" and "yes" is still a classification label, because 1 is not "more" than 0 in any useful sense.



Unsupervised Learning: Finding Patterns Without Labels

In unsupervised learning, the data has no label column. There is no answer key. The computer is asked to look for structure on its own, such as natural groups.

Features (X) only   →   Model finds structure   →   Groups, patterns or unusual rows

Real-world examples:































Problem	Data available	What the model finds
Customer segmentation	Purchase history, age, spending	Groups of similar customers
Grouping news articles	Text of articles	Clusters of articles on the same topic
Spotting unusual transactions	Transaction details	Rows that look different from the rest
Organising a photo library	Image features	Photos that look alike

The most common unsupervised task you will meet first is clustering: putting similar rows into the same group.

Because there is no answer key, there is also no "right answer" to check against. The model might split customers into three groups, but you decide what those groups mean and whether they are useful. Group numbers like 0, 1 and 2 are just names; they carry no meaning by themselves.


Supervised vs Unsupervised at a Glance




































Supervised learning	Unsupervised learning
Data has labels?	Yes	No
Goal	Predict a known kind of answer	Discover structure in the data
Common tasks	Classification, regression	Clustering, finding unusual rows
Example question	"What will this house sell for?"	"What natural groups of customers do we have?"
How do we know it worked?	Compare predictions with the true labels	Judge whether the groups are useful and make sense

A handy trick to tell them apart: look for the answer column. If the dataset contains the thing you want to predict, it is supervised. If there is no such column and you only want to explore the structure, it is unsupervised.


Identifying Features and Target in Google Colab

Now let's do it in code. Open a Colab notebook and load the housing dataset, just as you did in the last session:

import pandas as pd

df = pd.read_csv("/content/sample_data/california_housing_train.csv")
print(df.columns.tolist())

You should see columns such as longitude, latitude, housing_median_age, total_rooms, total_bedrooms, population, households, median_income and median_house_value.

Suppose our goal is to predict the median house value of an area. Then:


The target is median_house_value, because it is the answer we want.

The features are all the other columns.


In Pandas, we split them like this:

y = df["median_house_value"]                 # target: one column
X = df.drop(columns="median_house_value")    # features: everything else

print("Features:", X.columns.tolist())
print("Target:", y.name)
print("X shape:", X.shape)
print("y shape:", y.shape)

Two things to notice:


X is a table (a DataFrame) and y is a single column (a Series). Capital X, lowercase y is a common convention.

X and y have the same number of rows. Each row of X lines up with one value in y.


This is supervised learning, because the target column exists. It is specifically regression, because the target is a number.

You can also choose only some columns as features:

X = df[["median_income", "housing_median_age", "total_rooms"]]

Choosing features is a decision you make. More columns are not always better, and some columns should be left out. For example, an ID or serial-number column carries no useful meaning, and a column that is just a copy of the answer in another form would let the model "cheat".

A classification example

The Iris dataset is a classic. Each row describes one flower, and the label is its species.

from sklearn.datasets import load_iris

iris = load_iris(as_frame=True)
X = iris.data          # features: measurements
y = iris.target        # target: species coded as 0, 1, 2

print(X.head())
print(y.value_counts())
print(iris.target_names)   # which number means which species

Here the target is a category (three species), so this is classification. The numbers 0, 1 and 2 are just codes for the species names.

The same data as an unsupervised problem

Now imagine you have the housing data but you do not use a target. You only want to know whether areas fall into natural geographic groups. You keep features only and let a clustering model look for structure:

from sklearn.cluster import KMeans

features = df[["latitude", "longitude"]]

kmeans = KMeans(n_clusters=4, n_init=10, random_state=42)
df["cluster"] = kmeans.fit_predict(features)

print(df["cluster"].value_counts())

Notice what is different: we never passed a median_house_value or any answer. The model grouped the areas using location alone. The numbers 0 to 3 are only group names. It is your job to look at each group, for example by plotting latitude against longitude coloured by cluster, and decide what it means.


Same dataset, different question. Whether a problem is supervised or unsupervised depends on what you are asking, not just on the data. If you want to predict house values, it is supervised. If you want to discover natural groups of areas, it is unsupervised.



A Simple Checklist for Any New Problem

When you meet a new ML problem, work through these questions in order:


What does one row represent? (A house, a customer, an email, a flower?)

What do I want to predict or discover?

Is there a column that holds the answer? If yes, it is the target, and the problem is supervised. If no, it is unsupervised.

If supervised, is the target a category or a number? Category means classification, number means regression.

Which other columns can I use as features? Leave out IDs and anything that gives the answer away.


Is there a target column?
   ├── Yes → Supervised
   │          ├── Target is a category → Classification
   │          └── Target is a number   → Regression
   └── No  → Unsupervised (for example, clustering)


Common Pitfalls


Confusing features with the target. The target is what you predict. Everything you feed in to predict it is a feature.

Including the answer as a feature. If X still contains the target (or a near-copy of it), the model looks brilliant but is useless on real data.

Using ID columns as features. A row number or customer ID carries no real pattern.

Treating cluster numbers as meaningful. Cluster 0 is not "better" or "first". It is only a label you must interpret.

Assuming ML is always the answer. If a short, known rule solves the problem, write the rule. Use ML when the rules are too complex or keep changing.

Forgetting that data quality matters. A model learns whatever is in the data, including its mistakes and biases. The cleaning habits from the last session still apply.



Mental Map

Here's how the pieces of today's session connect, and where they lead next in the course.



💡 Notice the shape: machine learning means learning rules from data; features and a target are how we describe any dataset; supervised learning uses labels to predict, unsupervised learning finds structure without them; and splitting X and y in Colab is the first step of every model you will build next.



Practice Exercises

No pressure. These warm up your brain before class. Each takes 2 to 5 minutes.

1. Rules or Learning?

For each task, say whether you would write explicit rules or use machine learning, and give one reason: (A) calculating GST on a bill, (B) recognising handwritten digits on cheques, (C) deciding whether a number is even or odd, (D) recommending songs a listener might enjoy.


💡 Hint: ask whether the logic is simple, fixed and fully known, or complex and hidden.



2. Spot the Features and the Target

A dataset has these columns: student_id, hours_studied, attendance_percent, sleep_hours, final_exam_score. You want to predict the final exam score. Name the target, choose the features you would use, and say which column you would leave out and why.


💡 Hint: revisit the vocabulary section, and the pitfall about ID columns.



3. Supervised or Unsupervised?

Label each problem as supervised or unsupervised: (A) predicting whether a loan will be repaid, using past loans with outcomes, (B) grouping shoppers by buying habits when no groups are defined, (C) predicting tomorrow's rainfall in millimetres, (D) finding which articles on a news site cover similar topics.


💡 Hint: look for an answer column in each case.



4. Classification or Regression?

For each supervised problem, say whether it is classification or regression: (A) predicting a taxi fare, (B) predicting whether a tumour image is benign or malignant, (C) predicting how many runs a batter will score, (D) predicting which of five product categories a review is about.


💡 Hint: is the label a category or a number you could do arithmetic on?



5. Split a Dataset in Colab

Load california_housing_train.csv in Colab. Crea
te y from median_house_value and X from every other column. Print the column names of X, then check that X and y have the same number of rows. Then try making X from only three columns of your choice, and say why you chose them.


💡 Hint: use df.drop(columns=...) for all-but-one, or a list of names for chosen columns.



6. One Dataset, Two Questions

Pick any dataset you are curious about (customers, cricket matches, a Kaggle file). Write one question that makes it a supervised problem, naming the target and features, and one question that makes it an unsupervised problem. What would you learn from each?


💡 Hint: the type of learning depends on the question you ask, not only on the data.




You're all set! You now know what machine learning is, how it differs from writing rules, how supervised and unsupervised learning differ, and how to pick out features and a target in a dataset. Walk into today's session ready to look at any table and ask: "What is the answer column, and does it exist?" Every model you build from here begins with that question.
