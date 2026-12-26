# Introduction to Pandas - Data Frames and Series - Subjective

- **Assignment ID:** `84114`
- **Lecture:** Academic Session 10 - Introduction to Pandas - Data Frames and Series
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

Your task: Write one Python function, build_store_report, that saves store sales text to a CSV file and prints a short exploration report.

You are a retail data analyst. Each month, the regional team sends store figures as comma-separated text. Your manager wants a quick first look at the data before any deeper analysis.

2. Approach:


Write the CSV text to a file named stores.csv, opened in write mode with the with open(...) syntax.

Load stores.csv into a DataFrame with pd.read_csv.

Print the dimensions of the DataFrame, then print its column names as a plain Python list.

Print the mean of the monthly_sales column, then print its median.

Use loc to print the city and monthly_sales columns for the rows labelled 1 and 3.

Use only Pandas and plain Python, and return the DataFrame at the end.


3. Expected Output:

Sample input (CSV text, with columns store_id text, city text, region text, monthly_sales decimal, returns integer):

store_id,city,region,monthly_sales,returns
S1,Pune,West,420.5,12
S2,Delhi,North,610.0,20
S3,Chennai,South,385.0,9
S4,Mumbai,West,712.5,25
S5,Kolkata,East,498.0,14

Expected output for that input:

(5, 5)
['store_id', 'city', 'region', 'monthly_sales', 'returns']
525.2
498.0
     city  monthly_sales
1   Delhi          610.0
3  Mumbai          712.5

4. Starter Code:

import pandas as pd

CSV_TEXT = """store_id,city,region,monthly_sales,returns
S1,Pune,West,420.5,12
S2,Delhi,North,610.0,20
S3,Chennai,South,385.0,9
S4,Mumbai,West,712.5,25
S5,Kolkata,East,498.0,14
"""


def build_store_report(csv_text):
    # TODO: write csv_text to "stores.csv" in write mode
    # TODO: load "stores.csv" into a DataFrame named stores
    # TODO: print the dimensions, then the column names as a list
    # TODO: print the mean, then the median, of monthly_sales
    # TODO: print city and monthly_sales for row labels 1 and 3
    pass


if __name__ == "__main__":
    build_store_report(CSV_TEXT)

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
