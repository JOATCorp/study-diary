# Masterclass 4: Autonomous Navigation Technologies - Objective

- **Assignment ID:** `86959`
- **Lecture:** Masterclass 4: Autonomous Navigation Technologies
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics software engineer is wiring together the autonomous navigation layers of a vehicle. Perception publishes at 20 Hz, localization at 80 Hz, planning at 5 Hz and control at 60 Hz. A teammate worries that the layers are out of step with each other.

Which requirement follows from the layers running at different rates?
All layers must be slowed to match the 5 Hz planning rate
Layers must exchange correctly timestamped information
Control must run slower than planning to stay stable
All four layers must share one universal update rate

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A perception engineer building an autonomous navigation system must detect cars and pedestrians as 3D objects directly from LiDAR point clouds. The output will be placed into a bird's-eye view around the vehicle.

Which algorithm should the engineer pick for this task?
Faster R-CNN, built for 2D object detection
U-Net, built for semantic segmentation
DeepLab, built for semantic segmentation
CenterPoint, built for 3D object detection

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A mobile-robot engineer runs LiDAR SLAM (simultaneous localization and mapping) while an autonomous robot explores a new building with no prior map. After a long loop the map shows visible drift. When the robot returns to its entry hall, the system recognizes the place and adds a constraint that pulls the map and trajectory back into shape.

What is this SLAM event called?
Loop closure
Dead reckoning
Data association
Map matching

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A path-planning engineer is tracing an A* search on a grid from start node S to goal node G. Four open nodes are waiting to be explored:

Node	g (cost from S)	h (heuristic to G)
P	4	6
Q	5	4
R	3	8
T	9	1

Which node will the search explore next?
Node R, since it has the smallest g value
Node T, since it has the smallest h value
Node Q, since it has the smallest g + h total
Node P, since its g and h values are most balanced

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A localization engineer is setting up a warehouse robot that has a LiDAR map of the building collected earlier. Several aisles look identical. When the robot powers on, its LiDAR scan matches two aisles equally well, so it could be in either one. The engineer needs a filter that keeps both possibilities alive until more evidence arrives.

Which localization filter should the engineer use?
An extended Kalman filter with Jacobian linearization
A particle filter, such as AMCL, using the known map
A standard Kalman filter with linear Gaussian models
An unscented Kalman filter that propagates sigma points

---

## Question 6 (`MCQ`)

A state estimation engineer is configuring an unscented Kalman filter (UKF) for a delivery robot. The state vector holds six values: x position, y position, heading, speed, yaw rate and acceleration.

As a whole number, how many sigma points must the UKF select around the current mean?
Section 01 - Masterclass 4: Autonomous Navigation Technologies - Objective
1
2
3
4
5
6
7
8
9
10
Skipped Question
Attempted Question
Help
PreviousSkipSubmit

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A sensor-fusion engineer is reviewing a design note for the Kalman-family filter that fuses GNSS, IMU and wheel odometry on an autonomous car. The note contains four statements.

Which statements in the design note are correct?
The measurement residual is the gap between the measurement and the prediction
The Kalman gain sets how strongly a new measurement changes the estimate
The EKF passes sigma points through the nonlinear function to handle it
The standard Kalman filter suits strongly nonlinear models with no extra step

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A route-planning engineer is choosing global planners for a fleet of autonomous delivery cars. The road map changes often because of closures, and every planned path must be one a car can actually drive.

Which planner choices fit these two needs?
Dijkstra, since its heuristic estimate reduces exploration on large maps
RRT*, since its random tree converges quickly to the optimum path
D* Lite, since it repairs the previous plan when the map changes
Hybrid A*, since its motion primitives over (x, y, θ) give drivable paths

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A motion-planning engineer is tuning an MPC-based local planner in an autonomous shuttle's navigation stack. In one cycle a pedestrian steps into the lane. The planner has already predicted the pedestrian's short-term motion and built a cost map. MPC enforces a hard keep-out distance d_safe = 1.2 m. A higher score means better safety, comfort and progress.

Candidate	Collides with predicted pedestrian path?	Minimum clearance (m)	Score
T1	Yes	0.0	91
T2	No	0.8	86
T3	No	1.5	74

Which conclusions about this planning cycle are correct?
The controller runs all of T3's horizon before measuring and planning again
T1 is rejected despite its top score, since colliding paths are dropped first
If no candidate met the 1.2 m keep-out, soft costs alone would still guarantee clearance
T3 is selected, since T2's 0.8 m clearance breaks the 1.2 m hard keep-out

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A localization engineer is reviewing a log from an autonomous vehicle that drives through a long tunnel. The vehicle carries a prior LiDAR map of the route.

Time	GNSS / RTK	IMU + wheel odometry	LiDAR map matching
08:00, open road	Healthy	Running	Match found
08:02, inside tunnel	Degraded	Running	Match found
08:06, inside tunnel	Degraded	Running	Match found

Which conclusions can the engineer correctly draw from this log?
Between 08:02 and 08:06, dead reckoning still gives high-rate estimates, but its error grows over time
The vehicle should hold its 08:00 GNSS fix, since localization means reading GPS coordinates
Aligning live LiDAR scans against the map can correct the drift that builds up in the tunnel
If two tunnel bays matched the scan equally well, an EKF could carry both position hypotheses at once

---
