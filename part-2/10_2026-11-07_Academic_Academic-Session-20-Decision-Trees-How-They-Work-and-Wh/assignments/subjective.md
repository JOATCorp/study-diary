# Decision Trees - How They Work and When to Use Them - Subjective

- **Assignment ID:** `86006`
- **Lecture:** Academic Session 20 - Decision Trees - How They Work and When to Use Them
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python program that finds the best study-hours threshold for a decision tree split using weighted Gini.

You are a junior ML engineer at a placement-training company. Your lead wants you to check by hand how a tree picks its first split. The tree should pick the threshold whose two groups are cleanest, meaning the lowest weighted Gini.

2. Approach:

Write gini(labels): count each class, turn the counts into proportions, and return 1 minus the sum of squared proportions.

Return 0 for an empty group, so a split with nothing on one side does not crash.

Write gini_split: put a label in the left group when its hours are at most the threshold, otherwise in the right group.

Weight each group's Gini by its share of all samples, then add the two weighted values.

In best_threshold, print each threshold's weighted Gini to 3 decimal places, in the format shown below.

Return the threshold with the lowest weighted Gini. Use plain Python only, with no external libraries.

3. Expected Output:

Sample input (10 students, already filled in the Starter Code):

Student	Hours studied	Placed
1	1	no
2	2	no
3	2	no
4	3	yes
5	4	no
6	5	yes
7	5	yes
8	6	yes
9	7	yes
10	8	yes

Candidate thresholds: 1.5, 2.5, 3.5, 4.5 and 5.5.

Formulas to use:

Gini       = 1 - Σ (p_i)^2
Gini_split = (n_L / n) * Gini_L + (n_R / n) * Gini_R

Expected output for that input:

hours <= 1.5 -> weighted Gini 0.400
hours <= 2.5 -> weighted Gini 0.171
hours <= 3.5 -> weighted Gini 0.317
hours <= 4.5 -> weighted Gini 0.160
hours <= 5.5 -> weighted Gini 0.343
Best split: hours <= 4.5

4. Starter Code:

HOURS = [1, 2, 2, 3, 4, 5, 5, 6, 7, 8]
PLACED = ["no", "no", "no", "yes", "no", "yes", "yes", "yes", "yes", "yes"]
THRESHOLDS = [1.5, 2.5, 3.5, 4.5, 5.5]

def gini(labels):
    # TODO: return 1 minus the sum of squared class proportions (0 for an empty list)
    pass

def gini_split(hours, labels, threshold):
    # TODO: build the left group (hours <= threshold) and the right group,
    # then return the size-weighted Gini of the two groups
    pass

def best_threshold(hours, labels, thresholds):
    # TODO: print one line per threshold, then return the threshold
    # with the lowest weighted Gini
    pass

if __name__ == "__main__":
    best = best_threshold(HOURS, PLACED, THRESHOLDS)
    print(f"Best split: hours <= {best}")

Bonus (Optional):

Instead of a fixed list, build the candidate thresholds yourself as the midpoints between each pair of neighbouring distinct hour values after sorting. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
