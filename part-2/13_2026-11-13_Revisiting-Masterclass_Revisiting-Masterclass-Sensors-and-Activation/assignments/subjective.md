# Revisiting Masterclass: Sensors and Activation - Subjective

- **Assignment ID:** `86101`
- **Lecture:** Revisiting Masterclass: Sensors and Activation
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a SLAM and navigation tuning sheet that sets ten parameter values for a hotel delivery robot, with one reason each.

You are a robotics integration engineer preparing a new autonomous robot for a hotel banquet hall. SLAM (simultaneous localization and mapping) builds the map while the robot locates itself in it. Your sheet covers the mapping file, the navigation file and the MPPI controller in Nav2.

2. Approach:

Read the robot and site facts in Expected Output.

Set the six mapping-file values: mode, resolution, maximum laser range, minimum laser range, minimum travel distance and loop closing.

Set loop closing for the navigation file, thinking about what SLAM still does during navigation.

Choose the motion model that matches how the robot's wheels are driven.

Choose high or low weights for the prefer forward critic and the goal angle critic.

Give one short reason for every value, tied to a fact from the list.

3. Expected Output:

Robot and site facts (given):

Fact	Value
LiDAR type	2D LiDAR, maximum range 12 m
Site	Hotel banquet hall, about 25 m across
Nearest robot part to the LiDAR	Support pillars, 15 cm away
Map detail wanted	Each map cell 5 cm
Map density wanted	Add to the map every 10 cm of travel
Drive	Two driven wheels, each with its own hub motor
Guest request 1	The robot should not drive in reverse
Guest request 2	The robot must face the table exactly on arrival
Run plan	One mapping run first, then daily navigation

Example of one filled entry in the expected shape:

Resolution (slam_mapping.yaml)
- Value: 0.05
- Reason: each map cell is 5 cm, which is the detail the team asked for.

4. Starter Code:

Use this structure for your answer:

Mapping file (slam_mapping.yaml)

Mode
- Value: [value]
- Reason: [one line]

Resolution
- Value: [value]
- Reason: [one line]

Maximum laser range
- Value: [value]
- Reason: [one line]

Minimum laser range
- Value: [value]
- Reason: [one line]

Minimum travel distance
- Value: [value]
- Reason: [one line]

Loop closing
- Value: [true or false]
- Reason: [one line]

Navigation file (slam_toolbox.yaml)

Loop closing
- Value: [true or false]
- Reason: [one line]

MPPI controller

Motion model
- Value: [value]
- Reason: [one line]

Prefer forward critic weight
- Value: [high or low, with a number if you wish]
- Reason: [one line]

Goal angle critic weight
- Value: [high or low, with a number if you wish]
- Reason: [one line]

Bonus (Optional):

Add one line naming the Nav2 component that applies a safety distance before the command velocity reaches the motors, and say why a hotel hall with guests needs it. Not graded.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
