# Data Exploration with Pandas - Subjective

- **Assignment ID:** `84745`
- **Lecture:** Academic Session 12 - Data Exploration with Pandas
- **LMS Status:** `overdue` (Practice Mode)
- **Downloaded Dataset(s):** [products.csv](./products.csv)

---

1. Problem Statement:

Your task: Write a Python function search_catalog() that returns the name and price of products matching a keyword within a price range.

You are a backend engineer building the search box for an electronics store. Shoppers type a word in any letter case. Some catalog rows have no product name. Shoppers also set a minimum and a maximum price, and both limits count as matches.

2. Approach:


Build a text mask on the Product column with str.contains() that ignores letter case and skips missing names.

Build a price mask on the Price column with between(), using the low and high limits.

Combine the two masks with &, keeping each condition in its own parentheses.

Use loc to apply the combined mask and keep only the Product and Price columns.

Return the result, then print it for the sample call shown below.

Use pandas only, with no other libraries.


3. Expected Output:

Sample input (a products DataFrame with columns Product as text and Price as a whole number):

   Product          Price
0  Laptop Pro       85000
1  laptop sleeve     1500
2  Wireless Mouse     900
3  (missing name)    1200
4  Gaming Laptop    62000
5  Laptop Stand      2500

Sample call: search_catalog(products, "LAPTOP", 1000, 70000)

Expected output for that input:

         Product  Price
1  laptop sleeve   1500
4  Gaming Laptop  62000
5   Laptop Stand   2500

4. Starter Code:

import pandas as pd

products = pd.DataFrame({
    "Product": ["Laptop Pro", "laptop sleeve", "Wireless Mouse", None, "Gaming Laptop", "Laptop Stand"],
    "Price": [85000, 1500, 900, 1200, 62000, 2500],
})


def search_catalog(products, keyword, low, high):
    # TODO: build the text mask on "Product" (ignore case, skip missing names)
    # TODO: build the price mask on "Price" (low and high are both included)
    # TODO: combine the masks and return only the "Product" and "Price" columns
    pass


if __name__ == "__main__":
    print(search_catalog(products, "LAPTOP", 1000, 70000))

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.

Resources (Optional Practice)


The required portion of this question is fully completable from the inlined sample
data above. The resources below are provided for ambitious learners who want to
practice against a realistic-scale dataset locally.


resources:
  - filename: products.csv
    type: csv
    rows: 2000
    seed: 17
    schema:
      - {name: Product, type: str, faker: product}
      - {name: Price, type: int, range: [500, 90000]}

Download links:


products.csv — https://s13n-curr-images-bucket.s3.ap-south-1.amazonaws.com/q11-resources/171870/products.csv
