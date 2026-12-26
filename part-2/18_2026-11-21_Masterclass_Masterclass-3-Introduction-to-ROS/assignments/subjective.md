# Masterclass 3: Introduction to ROS - Subjective

- **Assignment ID:** `86545`
- **Lecture:** Masterclass 3: Introduction to ROS
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function grid_report(grid) that summarises a 2D occupancy grid and lists every obstacle cell.

You are a robotics software engineer preparing an autonomous mobile robot (AMR) for navigation. A SLAM (simultaneous localisation and mapping) run produced the grid below. Before setting a 2D Nav Goal in RViz, the team wants a quick check of how much of the map is free, blocked or unknown.

2. Approach:

Start four counters at zero and an empty list for obstacle positions.

Walk through every row and every column, keeping both index numbers.

Add 1 to the free, occupied or unknown counter when a cell holds 0, 100 or -1.

Count any other value as invalid instead of guessing its state.

Record the (row, column) position of each occupied cell, in reading order.

Return a dictionary with the keys free, occupied, unknown, invalid and obstacles. Use plain Python only, with no external libraries.

3. Expected Output:

Cell values in an occupancy grid: 0 means free space (white), 100 means occupied by an obstacle (black), and -1 means unknown (gray, not observed while mapping). Rows and columns are numbered from 0.

Sample input:

[0,   0,   100, -1]
[0,   100, 100, -1]
[0,   0,   0,   0]
[-1,  0,   100, 0]
[0,   0,   7,   0]

Expected output for that input:

free: 12
occupied: 4
unknown: 3
invalid: 1
obstacles: [(0, 2), (1, 1), (1, 2), (3, 2)]

4. Starter Code:

# Sample grid - already filled in for you.
GRID = [
    [0, 0, 100, -1],
    [0, 100, 100, -1],
    [0, 0, 0, 0],
    [-1, 0, 100, 0],
    [0, 0, 7, 0],
]

FREE, OCCUPIED, UNKNOWN = 0, 100, -1

def grid_report(grid):
    report = {"free": 0, "occupied": 0, "unknown": 0, "invalid": 0, "obstacles": []}
    # TODO: walk every cell, update the counters and record obstacle positions
    return report

if __name__ == "__main__":
    result = grid_report(GRID)
    for key in ["free", "occupied", "unknown", "invalid", "obstacles"]:
        print(f"{key}: {result[key]}")

Bonus (Optional):

Add a function goal_is_free(grid, goal) that returns True only when the goal cell holds 0. A 2D Nav Goal should never point at an obstacle, an unknown cell or a position outside the grid. Not graded.

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
