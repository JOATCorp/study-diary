# Python Functions and File Handling - Objective

- **Assignment ID:** `83361`
- **Lecture:** Academic Session 5 - Python Functions and File Handling
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`Multi-Select`)

Multi Select: Select all correct options
A senior data analyst writes a function to compute tax and net pay for employee salaries, applying a flat 12% deduction rate:

def compute_payroll(salary):
    tax = 0.12 * salary
    net = salary - tax
    return tax, net

Which of the following are correct about calling compute_payroll(50000)?
Calling compute_payroll(50000) prints 6000 44000 to the screen automatically because the function uses return.
The function returns the tuple (6000.0, 44000.0), combining both the tax and the net pay in one return value.
Storing the result in a variable lets the calling code later access both values using `result[0]` and `result[1]`.
If the function used `print(tax, net)` instead of `return tax, net`, then result would store None instead of the two computed values.

---

## Question 2 (`Multi-Select`)

Multi Select: Select all correct options
A product manager reviews the following function used to classify a lead score:

def classify(score):
    if score >= 80:
        return "hot"
    return "cold"

Which statements correctly describe how this function behaves?
The function needs an explicit else block, otherwise it raises an error when score is below 80.
When score is 80 or higher, the function returns "hot" and the second return line never executes.
Calling classify(50) prints "cold" to the screen, because return also prints the value it sends back.
The missing else block works correctly here, because a return statement ends the function immediately.

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A backend engineer refactors five separate blocks of code that each calculate a shipping cost (weight multiplied by rate) into a single function: def shipping_cost(weight, rate): return weight * rate.

Which statements correctly describe the benefit and mechanics of this refactor?
The function can be reused for any weight and rate combination by simply passing different arguments, avoiding duplicated code.
Because weight and rate are function parameters, their values are automatically shared with every other function in the script.
Calling shipping_cost(20, 5) and shipping_cost(8, 12) reuses the same code template with different arguments, producing different results.
The function only works for one specific weight and rate combination, since parameters are fixed once the function is defined.

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager is reviewing the following loop that a teammate wrote to summarize weekly check-in days:

for i in range(1, 8):
    if i == 4:
        continue
    print(i, end=" ")

What gets printed when this code runs?
The loop prints 1 2 3 4 5 6 7, treating continue as if it does nothing at all here.
The loop prints 1 2 3, since it stops running entirely once i reaches the value 4.
The loop prints 1 2 3 5 6 7, skipping only the value 4 while continuing every other pass.
The loop prints 5 6 7 only, as if continue skips every value up to and including 4.

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
A DevOps engineer writes the following function to scan a list of health-check response codes and return the first code that indicates failure, skipping any code equal to 0 (treated as "no data"):

def find_failure(codes):
    for code in codes:
        if code == 0:
            continue
        if code >= 500:
            return code
    return None

Given codes = [0, 200, 0, 503, 404, 500]:

Select all statements that correctly explain what happens when find_failure(codes) runs?
The function returns 503, because that is the first nonzero code encountered that is 500 or greater.
The function returns 500, because it is the last value in the list and the loop finishes before returning.
The continue statement on code == 0 ends the function immediately, so the function returns None for this input.
The return statement ends the function as soon as 503 is found, so 404 and the final 500 are never examined.

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer notices that the same block of code that computes an order total is repeated in five different places in a script. A colleague suggests wrapping that block in a function instead.

Which statement best defines what a function is in this context?
A function is a one-time script that runs automatically when the program starts and can never be called again.
A function is a reusable block of code that performs a dedicated task and runs whenever it is called.
A function is a variable that stores a single value which never changes once it is created.
A function is a shortcut for writing loops so that break and continue are no longer needed.

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A DevOps engineer needs to log every deployment event to a file named deploy_log.txt without erasing the events already recorded from earlier deployments.

Which file mode should the engineer use when opening the file?
Open the file in append mode ('a'), so new log lines are added after the existing content.
Open the file in write mode ('w'), so the file is refreshed with only the latest log line.
Open the file in read mode ('r'), so the new deployment event can be written directly.
Open the file in append mode ('a'), but only after deleting the file so it starts out empty.

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A data analyst defines a function def convert_currency(amount, rate): and later calls it in the script using convert_currency(500, 82).

Which statement correctly identifies the parameters and the arguments here?
`amount` and `rate` are parameters; `500` and `82` are the arguments passed when the function is called.
`500` and `82` are parameters; `amount` and `rate` are the arguments passed when the function is called.
`amount` and `rate` are both arguments, and `500` and `82` are both return values.
`convert_currency` itself is the only parameter; `amount` and `rate` are the arguments.

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst runs the following code:

def show_total(a, b):
    print(a + b)

result = show_total(10, 15)
print(result)

What does the final print(result) line output?
25, because the function returns the sum of a and b to the caller.
10 15, because both parameters get printed separately by the function.
An error, because a function without a return statement cannot be assigned to a variable.
None, because the function only prints the sum and never returns a value.

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst runs the following code and then immediately opens report.txt in a text editor, without running any further code:

file = open("report.txt", "w")
file.write("Quarterly summary")

What will the analyst most likely observe in the text editor?
The file will contain "Quarterly summary" exactly as written, since write() commits changes instantly.
Python will raise an error, because a file cannot be written to without first being read.
The file may appear empty, because changes are not made permanent until the file is closed.
The file will contain "Quarterly summary" written twice, since write() always duplicates its input.

---
