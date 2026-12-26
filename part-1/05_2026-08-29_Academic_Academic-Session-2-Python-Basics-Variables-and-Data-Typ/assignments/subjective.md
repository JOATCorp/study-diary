# Python Basics - Variables and Data Types - Subjective

- **Assignment ID:** `82780`
- **Lecture:** Academic Session 2 - Python Basics - Variables and Data Types
- **LMS Status:** `overdue` (Practice Mode)

---

1. Problem Statement:

A backend engineer at a small e-commerce company is building a lightweight order-total checker for an internal admin tool. The tool receives a product's price and the quantity ordered as separate text values — exactly the way Python's input() naturally returns them — and must report the total cost and flag orders large enough to qualify for free shipping. Build a solve function that takes these two raw text values, converts them to the correct numeric types, computes the total cost, and determines whether a free-shipping message applies using a single conditional (if) statement with no else branch.

2. Approach:


Treat price_str and quantity_str as the raw text values input() would return.

Cast price_str to a floating-point number (it can include decimals) and quantity_str to an integer.

Compute total by multiplying the two casted values.

Using a single conditional (if) statement (the if condition: pattern, no else), set a message to "Free shipping applied" only when total is strictly greater than 500; otherwise leave the message empty.

Return both total and the message so the caller can print them.


3. Expected Output:

Sample input:

price_str = "150.5"
quantity_str = "4"

Expected output for that input:

602.0
Free shipping applied

4. Starter Code:

SAMPLE_PRICE = "150.5"
SAMPLE_QUANTITY = "4"

def solve(price_str, quantity_str):
    price = None      # TODO: cast price_str to a float
    quantity = None    # TODO: cast quantity_str to an int
    total = None         # TODO: compute total cost
    message = ""           # TODO: set to "Free shipping applied" using a single if statement (no else)
    return total, message

if __name__ == "__main__":
    total, message = solve(SAMPLE_PRICE, SAMPLE_QUANTITY)
    print(total)
    if message:
        print(message)

Bonus (Optional):

Extend solve to apply a 10% discount to total whenever quantity is greater than or equal to 10, using the comparison operators covered, before checking the free-shipping threshold. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
