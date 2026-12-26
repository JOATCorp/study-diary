# 31. Academic Session 13 - Data Visualisation with Matplotlib

- **Session ID:** `171851`
- **Date & Time:** 11 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-11`)
- **Type:** Academic — Exam-Tested (Core)
- **Instructor / Host:** Aditya Jain
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://colab.research.google.com/drive/1Yi0jqb2hYyD6eQwOnp7V10HeQbWOs4cz?usp=sharing

---

## Official LMS AI Summary

### Data Visualization Techniques and Implementation

## Overview
This lecture focuses on data visualization techniques using Python's Matplotlib library. The session covers the importance of representing data visually, followed by practical implementations of various chart types including line plots, bar plots, and scatter plots.

## What is Data Visualization?

Data visualization is the graphical representation of information using charts, graphs, and plots to present data in a visually appealing and easy-to-understand manner. Rather than analyzing raw tables of numbers, visualization helps identify patterns and trends that may not be immediately obvious from raw data alone.

**Key Benefits:**
- Makes data comparison easier and faster
- Helps discover patterns and trends
- Allows quick answers to analytical questions
- Enables viewers to understand information at a glance

## Introduction to Matplotlib

**Import Statement:**
```python
from matplotlib import pyplot as plt
```

This is the standard library import for creating visualizations in Python. The alias `plt` is conventionally used for all plotting functions.

## Line Plot

**Purpose:** Line plots are most useful for showing trends over time or continuous data.

**Use Cases:**
- Stock market analysis and trend identification
- Time-series data visualization
- Displaying moving averages and uptrends/downtrends

**Basic Implementation:**
- Use `plt.plot()` function with data lists
- Add labels using `plt.xlabel()`, `plt.ylabel()`, and `plt.title()`
- Display the plot using `plt.show()`

**Customization Features:**
- **Markers:** Add visual points to data points using the `marker` parameter (e.g., 'o' for circle, 's' for square, 'D' for diamond, '^' for triangle)
- **Colors:** Change line color with `color` parameter
- **Line Style:** Modify line appearance with `linestyle` parameter (e.g., dotted lines)
- **Grid:** Add gridlines using `plt.grid(True)`
- **Legend:** Use `plt.legend()` with labels to distinguish multiple plots on the same chart

**Multiple Line Plots:**
- Plot multiple datasets on the same chart for comparison
- Each line requires its own `plt.plot()` statement
- Labels identify each line in the legend

## Bar Plot

**Purpose:** Bar plots are ideal for comparing values across different categories or groups.

**Key Advantages:**
- Easy side-by-side comparison of values
- No need for connecting lines between categories
- Quick identification of highest and lowest values
- Clear visualization of categorical data

**Basic Implementation:**
- Use `plt.bar()` for vertical bars
- Use `plt.barh()` for horizontal bars
- Provide category names and values as parameters

**Customization Features:**
- **Colors:** Apply uniform or multiple colors to bars using the `color` parameter
- **Bar Labels:** Display values on top of bars using `bar_label()` for better readability
- **Labels and Titles:** Add axis labels and chart title for context

**Horizontal Bar Plots:**
- Use `plt.barh()` instead of `plt.bar()`
- Swap xlabel and ylabel to maintain logical accuracy

## Scatter Plot

**Purpose:** Scatter plots are used to display relationships between two numerical variables and identify correlations or outliers.

**Key Applications:**
- Analyzing relationships between two numerical datasets
- Detecting outliers in data
- Visualizing height versus weight relationships
- Studying the impact of one variable on another (e.g., study hours versus marks)

**Basic Implementation:**
- Use `plt.scatter()` function with two numerical data lists (x-coordinates and y-coordinates)
- Points are plotted as individual dots without connecting lines

**Relationship Analysis:**
- Diagonal scatter patterns indicate positive relationships (both variables move in the same direction)
- Assess correlation strength by observing the density and direction of plotted points

**Multiple Groups on One Scatter Plot:**
- Plot multiple groups by calling `plt.scatter()` multiple times
- Use different colors and labels to distinguish between groups
- Apply `plt.legend()` to identify each group

**Representing Additional Dimensions:**
- Use different colors to represent categorical data (e.g., gender in height vs. weight plot)
- Combine numerical (height, weight) and categorical (male/female) data in a single visualization
- Each color group represents a different category while maintaining the scatter relationship

## Essential Features for All Charts

- **Titles:** Use `plt.title()` to add descriptive titles
- **Axis Labels:** Use `plt.xlabel()` and `plt.ylabel()` to label axes
- **Show Function:** Always use `plt.show()` to display the plot
- **Grid:** Enable grids with `plt.grid(True)` for easier value reading
- **Legend:** Use `plt.legend()` when displaying multiple datasets to avoid confusion

## Summary of Chart Types

| Chart Type | Best For | Key Features |
|-----------|----------|--------------|
| Line Plot | Trends over time | Shows progression, patterns, and trends |
| Bar Plot | Category comparison | Easy comparison of discrete values |
| Scatter Plot | Relationship analysis | Shows correlation between two variables |

## Learning Progression

The session demonstrated how to build increasingly complex visualizations step-by-step, starting from a basic line plot and progressively adding markers, colors, multiple datasets, legends, labels, and grid features. This gradual approach shows how basic plotting concepts can be enhanced to create informative and professional-looking data visualizations.
