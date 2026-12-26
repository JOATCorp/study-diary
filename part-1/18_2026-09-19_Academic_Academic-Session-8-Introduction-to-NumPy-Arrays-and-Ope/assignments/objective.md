# Introduction to NumPy - Arrays and Operations - Objective

- **Assignment ID:** `83723`
- **Lecture:** Academic Session 8 - Introduction to NumPy - Arrays and Operations
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A machine learning engineer needs to create a placeholder feature array with 4 rows and 2 columns, filled entirely with ones, before real data is loaded.

Which function call should the engineer use?
`np.ones(4, 2)` — passes the dimensions as two separate arguments instead of a tuple.
`np.zeros((4, 2))` — creates a 4x2 array of zeros instead of ones.
`np.ones((4, 2))` — passes the shape as a single tuple with 4 rows and 2 columns.
`np.ones([4, 2], fill=1)` — uses a keyword argument that `np.ones()` does not accept.

---

## Question 2 (`Multi-Select`)

Multi Select: Select all correct options
A business intelligence analyst builds a 2D NumPy array from quarterly regional sales figures (rows = regions, columns = quarters):

sales_data = [
    [45, 60, 55],
    [72, 68, 90],
    [30, 25, 40]
]
sales_arr = np.array(sales_data)

Which statements correctly describe this array and its indexing?
`sales_arr[1]` returns the entire second row, `[72, 68, 90]`, since index 1 selects the second inner list.
`sales_arr[2][0]` returns `40`, the first value found in the third row of the sales matrix, at column index 0.
`sales_arr[0][1]` returns `45`, found by selecting row index 0 and then column index 1 within that row.
`type(sales_arr)` confirms a 2D NumPy array, built using the same `np.array()` syntax as a 1D list.

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager needs an array of order-processing checkpoint days, starting at day 3 and stepping every 3 days, generated with a single NumPy call:

np.arange(3, 15, 3)

What does this call produce?
`[3, 6, 9, 12, 15]` — includes 15 because it is reachable by the step size from the start value.
`[3, 6, 9, 12, 15, 18]` — continues one step past 15 to stay symmetric with the range.
`[0, 3, 6, 9, 12]` — starts counting from 0 instead of the given start value of 3.
`[3, 6, 9, 12]` — stops before reaching 15, since the stop value is always excluded.

---

## Question 4 (`Multi-Select`)

Multi Select: Select all correct options
A data engineer needs to generate two report sequences and must pick the right NumPy function for each task.

Which of the following statements about np.arange() and np.linspace() are correct?
`np.arange()` always includes the stop value in its output, the same way `np.linspace()` does.
`np.linspace(0, 20, 5)` produces `[0, 5, 10, 15, 20]`, five equally spaced values including both endpoints.
The third argument of `np.linspace()` specifies a step size, exactly like `np.arange()`'s third argument.
`np.arange(1, 10, 2)` produces `[1, 3, 5, 7, 9]`, stopping before the given stop value is reached.

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A college administrator adjusts exam marks in two steps and wants to know which array holds which values afterward:

npm = np.array([55, 68, 72, 40, 90])
a = npm + 8
npm += 12
print(a)
print(npm)

What does this code print?
`a = [63 76 80 48 98]`, `npm = [67 80 84 52 102]` — `a` keeps its own values, unaffected by the later change to `npm`.
`a = [67 80 84 52 102]`, `npm = [67 80 84 52 102]` — treats `a` as if it always mirrors `npm`'s current values.
`a = [75 88 92 60 110]`, `npm = [75 88 92 60 110]` — assumes both steps add cumulatively to the same array.
`a = [55 68 72 40 90]`, `npm = [67 80 84 52 102]` — assumes `a` stores the unmodified original values, before either step ran.

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A senior data analyst runs the following code while exploring how NumPy handles mixed data:

arr = np.array([3, 5, 'A'])
print(arr)

What does this code print?
`[3 5 'A']` — every element keeps its own original data type, with no conversion applied to any of the values.
A `TypeError` is raised because `np.array()` cannot combine numbers and strings in one array.
`['3' '5' 'A']` — every element becomes a string, the one type that can represent all three values.
`[3.0 5.0 nan]` — the numbers are converted to floats and the string becomes `NaN`.

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A DevOps engineer tracks weekly deployment counts: deployments = [12, 19, 7, 25, 14, 30, 9] (7 values, one per day). The engineer wants the last value, 9, without first counting how many elements the list holds.

Which expression correctly retrieves the last value using negative indexing?
`deployments[len(deployments)]` — uses the list length directly as the index, one step past the end.
`deployments[-1]` — counts one position from the right end of the list, without needing its length.
`deployments[7]` — uses the total number of elements as a positive index into the list.
`deployments[-0]` — uses negative zero as the index, which Python treats as equal to positive zero.

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A backend engineer is starting a new numeric-computation module and wants to follow the standard convention so any teammate reading the code immediately recognizes the library being used.

Which import statement should the engineer write?
`import numpy as np`
`import numpy as npy`
`from numpy import *`
`import Numpy as NP`

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
An inventory analyst tracks two products' weekly stock counts as NumPy arrays: p = np.array([10, 20, 30]) for product P and q = np.array([2, 4, 5]) for product Q.

Which statements about these operations are correct?
`p + q` returns `[12, 24, 35]`, adding each pair of elements position by position.
`p - q` returns `[12, 16, 25]`, subtracting each pair of elements position by position.
`p * q` returns `[20, 80, 150]`, multiplying each pair of elements position by position.
`p + q` concatenates the arrays into `[10, 20, 30, 2, 4, 5]`, the same way `+` joins two Python lists.

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A quality assurance analyst cleans a small transaction dataset and separately recomputes prices after a bulk discount:

transaction_data = [101, 102.5, 'invalid']
tx_arr = np.array(transaction_data)

prices = np.array([200, 350, 500])
updated_prices = prices / 10

Which of these statements are correct?
`type(tx_arr)` is `list`, since `np.array()` only changes how elements print, not the container type.
`tx_arr` converts every element to a string, since numbers can always become strings but `'invalid'` cannot become a number.
`updated_prices` returns `[20.0, 35.0, 50.0]`, since NumPy division always returns floats, even for evenly divisible values.
Because every value divides evenly, NumPy returns integers `[20, 35, 50]` instead of floats for `updated_prices`.

---
