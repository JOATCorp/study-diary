# Masterclass 4: Autonomous Navigation Technologies - Subjective

- **Assignment ID:** `86960`
- **Lecture:** Masterclass 4: Autonomous Navigation Technologies
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Draft a navigation design plan for a stadium delivery robot, choosing one method for each layer of its navigation stack.

You are a robotics engineer at a cricket stadium. The robot carries water to batsmen and bowlers, and supplies during medical emergencies. Your plan must name each choice and give one reason tied to the robot profile below.

2. Approach:

Read the robot profile and note which conditions affect each layer of the stack.

Pick the sensors for perception, including one for short-range detection near people.

Choose a map type and a localization filter, and say why the filter fits the profile.

Choose a global planner for the route and a local planner for avoiding moving people.

Describe what the robot should do when GNSS or a sensor stops working.

Write each choice as a labelled block with the method and one reason.

3. Expected Output:

Robot profile (your input):

Map: a LiDAR map of the playing field and the players' tunnels was built in advance.

GNSS (global navigation satellite system, which gives global position): works on the open field but drops inside the tunnels.

On board: wheel odometry, an IMU (inertial measurement unit), LiDAR, cameras and ultrasonic sensors.

Layout: two tunnel entrances on opposite sides look almost identical in LiDAR scans.

People: ground staff and players walk across the robot's path without warning.

Speed: the robot must reach a player quickly but pass people slowly and safely.

Requests: the start point and goal change with each request, but all stay inside the mapped stadium.

Expected output: one labelled block per layer, in plain lines and bullets. Here is the Control block, already filled to show the format:

Control
- Choice: Pure pursuit for steering, PID for speed
- Reason: Pure pursuit steers toward a look-ahead point on the path. PID tracks a lower target speed near people.

4. Starter Code:

Use this structure for your answer:

Stadium robot navigation plan

Sensors
- Choice: [sensors you will use]
- Reason: [what each one adds for this robot]

Map type
- Choice: [map type or types]
- Reason: [why it fits the stadium]

Localization filter
- Choice: [filter]
- Reason: [link it to the robot profile]

Global planner
- Choice: [algorithm]
- Reason: [why it suits the stadium route]

Local planner and obstacle avoidance
- Choice: [approach]
- Reason: [how it handles people crossing the path]

Control
- Choice: Pure pursuit for steering, PID for speed
- Reason: Pure pursuit steers toward a look-ahead point on the path. PID tracks a lower target speed near people.

Fallback when GNSS or a sensor fails
- Choice: [what the robot does]
- Reason: [why this keeps people safe]

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
