# 15. Academic Session 7 - Probability Basics for Data Science

- **Session ID:** `165904`
- **Date & Time:** 13 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-13`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1Lf1vmQIm0w1rZs0bYBr0fL0eqWoH5onm?usp=sharing

---

## Official LMS AI Summary

### Understanding Probability: Fundamentals and Conditional Probability

## Overview

This lecture provides a comprehensive introduction to probability, covering foundational concepts, basic formulas, and advanced topics including conditional probability. The session progresses from simple probability definitions to complex scenarios involving multiple events and given conditions.

## Core Probability Concepts

### Definition and Range
- **Probability** is a number that represents the likelihood of an event occurring
- Probability values range from **0 to 1**:
  - **0** = Impossible (will never occur)
  - **1** = Certain (will definitely occur)
  - **0.5** = 50% chance (equal likelihood)
- Probabilities can be expressed as fractions, decimals, or percentages (multiply by 100 to convert to percentage)

### Basic Terminology

- **Experiment**: An action or process whose outcome we want to observe (e.g., tossing a coin, rolling a dice, drawing a card)
- **Outcome**: A specific, single result of an experiment (e.g., heads, tails for a coin)
- **Sample Space**: The collection of all possible outcomes of an experiment
- **Event**: An outcome or group of outcomes we are interested in (favorable outcomes)

### Probability Formula

**Probability = (Number of Favorable Outcomes) / (Total Number of Possible Outcomes)**

This can also be written as: **P(Event) = F / N**, where F is favorable outcomes and N is total possible outcomes (sample space size)

### Examples of Basic Probability
- **Fair coin toss** (probability of heads): 1 favorable outcome / 2 total outcomes = 1/2 = 0.5 = 50%
- **Dice roll** (probability of rolling a 3): 1/6 ≈ 0.167 = 16.7%
- **Dice roll** (probability of rolling an even number): 3 favorable outcomes (2,4,6) / 6 total = 3/6 = 1/2 = 50%

## Python Implementation

A reusable probability function can be created:

```python
def probability(favorable, total_outcomes):
    f = len(favorable)
    n = len(total_outcomes)
    return f / n
```

To convert to percentage: `probability(favorable, total_outcomes) * 100`

To round to 2 decimal places: `round(probability_value, 2)`

## Multiple Events and Ordering

### Ordering Matters
- When tossing two coins, the order of results matters (HT is different from TH)
- With two coins, there are 4 possible outcomes: HH, HT, TH, TT
- Probability of at least one head: 3 favorable outcomes / 4 total = 3/4 = 75%

### Complementary Probability
- When two outcomes are mutually exclusive (opposite), use: **P(A) + P(not A) = 1**
- Therefore: **P(not A) = 1 - P(A)**
- Example: If probability of spam email = 0.4, then probability of non-spam = 1 - 0.4 = 0.6
- **Important**: Only apply this to truly opposite/complementary events, not to independent events

## Solving "Either/Or" Questions

- When a question asks for probability of "A **or** B", check if events overlap:
  - **Non-overlapping (mutually exclusive)**: Can directly add probabilities P(A) + P(B)
  - **Overlapping events**: Find favorable outcomes first, then calculate probability
  - Example: "Probability of even number **or** greater than 4" on a dice
    - Don't calculate: 3/6 + 2/6 = 5/6 (wrong)
    - Instead: Identify favorable outcomes {2,4,5,6} = 4 outcomes, so 4/6 = 2/3

## Independent Events (Multiple Rolls)

- When an experiment is repeated, multiply the probabilities
- **Dice rolled twice, probability of 6 on both rolls**: 1/6 × 1/6 = 1/36
- Total possible combinations for two dice rolls: 6 × 6 = 36

## Conditional Probability

### Definition
- **P(A given B)** or **P(A|B)** = Probability of event A occurring given that event B has already occurred
- Formula: **P(A|B) = P(A ∩ B) / P(B)**
  - P(A ∩ B) = Probability of both A and B occurring together (joint probability)
  - P(B) = Probability of the condition B occurring

### Intuitive Understanding
- Once event B is known to have occurred, **B becomes the new sample space**
- Forget about everything outside of B; focus only on outcomes within B
- Count favorable outcomes within B and divide by total outcomes within B

### Practical Example
- **Question**: "Probability that a student knows Python, given they are from CSE"
- 40 students total from CSE, 30 students from CSE who know Python
- **Solution**: Among CSE students (condition met), 30 know Python out of 40 from CSE
- **Answer**: 30/40 = 3/4 = 75%

### Law of Total Probability
- To find P(B), consider all ways B can occur: P(B) = P(A ∩ B) + P(not A ∩ B)

### Examples of Conditional Probability

**Example 1: Card Selection**
- Standard deck has 52 cards, 26 red cards, 13 hearts
- Probability of selecting a heart **given the card is red**: 13/26 = 1/2 = 50%
- (Among the 26 red cards, 13 are hearts)

**Example 2: Coin Tosses**
- Two coins tossed with 4 possible outcomes: HH, HT, TH, TT
- Probability of getting two heads **given at least one head occurred**: 1/3
- (Given condition limits sample space to: HH, HT, TH; only HH is favorable)

**Example 3: Dice Roll**
- Probability of even number **given number is greater than 2**
- New sample space {3,4,5,6}, favorable even outcomes {4,6}
- Answer: 2/4 = 1/2 = 50%

## Key Learning Points

- **Always decode questions first**: Identify what is A, what is B, what is given, and what is asked
- **Be flexible**: Solve problems using common sense and logic; don't rigidly apply formulas
- **Your given condition is your universe**: Once a condition is given, it becomes the new sample space to work within
- **Don't memorize approaches**: Understand the logic behind each problem type
- **Practice is essential**: Revision and repetition solidify understanding of probability concepts
