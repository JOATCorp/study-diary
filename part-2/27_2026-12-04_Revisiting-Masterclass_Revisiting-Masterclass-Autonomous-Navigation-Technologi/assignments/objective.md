# Revisiting Masterclass: Autonomous Navigation Technologies - Objective

- **Assignment ID:** `87407`
- **Lecture:** Revisiting Masterclass: Autonomous Navigation Technologies
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
Speed of light c, travel time t:

Which expression gives the LiDAR distance to the reflecting surface?
2 × c × t
2 × t / c
c × t / 2
c / (2 × t)

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A mapping engineer is choosing a map for an autonomous car in a city. The car must know where the stop lines and crosswalks are, and that it should give way to pedestrians first.

Which kind of map gives the car this information?
An HD map, which records lanes, signs and rules
An occupancy grid built with a 2D LiDAR
A point cloud map built with a 3D LiDAR
The odom frame, which tracks distance travelled

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A sensor integration engineer mounts a LiDAR 1.5 meters ahead of a delivery robot's center, on its forward axis. The LiDAR reports an obstacle 6 meters straight ahead of the LiDAR.

How far ahead of the robot's center is the obstacle?
4.5 meters
6.0 meters
9.0 meters
7.5 meters

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An A* search runs with its heuristic removed.

Which search method does it turn into?
RRT, a tree that sprouts random branches
Dijkstra, spreading out in every direction
Hybrid A*, the variant used in most robots
DWA, a method used by local planners

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics team lead at a small autonomous shuttle startup is choosing how the shuttle will sense its surroundings. The team has a modest compute budget, no powerful GPU and very little recorded driving video.

Which sensing approach fits this team best?
Camera-only, training a model on driving video so it learns to drive
Camera-only, because fewer complex sensors make it easier to implement
A roof-mounted 3D LiDAR with traditional robot-style navigation
A vision-language-action model that turns video into driving actions

---

## Question 6 (`MCQ`)

A field robotics technician is checking the odometry that feeds a warehouse robot's navigation. The wheel encoder shows one wheel turning at 120 RPM (rotations per minute). The wheel radius is 0.15 meters, and the team uses π = 3.14.

Rounded to 2 decimal places, how many meters does the wheel roll in one minute?
Section 01 - Revisiting Masterclass: Autonomous Navigation Technologies - Objective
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
A navigation engineer is reviewing the publish rates set for a delivery robot's navigation stack. The configured rate for each layer is shown below.

Layer	Configured rate
Localization	100 Hz
Global planner	20 Hz
Local planner	15 Hz
Controller	5 Hz

Select all that apply: which configured rates fall outside the typical range for that layer?
Localization at 100 Hz
Global planner at 20 Hz
Local planner at 15 Hz
Controller at 5 Hz

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A localization engineer is tuning how an autonomous test car keeps track of its position. The route has a sharp hairpin bend and a long tunnel with no GPS signal. In one test the car is also picked up and placed elsewhere on the map.

Select all that apply: which statements about the filters on this route are correct?
A UKF suits the hairpin bend better than an EKF
Fewer particles help the car find itself faster after it is moved
A basic Kalman filter alone handles the hairpin bend well
Inside the tunnel, uncertainty grows until GPS returns

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A sensor fusion engineer is checking one update of an autonomous delivery van's Kalman filter. The van starts at the 40-meter mark on a straight road with fair confidence. The wheel encoders then say it drove 8 meters, and GPS now reports 50 meters.

Select all that apply: which statements about this update are correct?
The blended estimate lands somewhere between 48 m and 50 m
After the 8-meter drive, the filter is more confident than at the start
On a slippery road, the blend should lean toward the 50 m GPS value
Among tall buildings, the filter should drop the wheels and use only GPS

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
An autonomous navigation engineer is reviewing an autonomous car's test drive. The car must pass a parked van, then approach a zebra crossing where a person stands at the edge. The test settings are shown below.

Setting	Value
Local planner horizon	6 seconds
Planner safety margin	lowered from 1.0 m to 0.2 m

Select all that apply: which conclusions about this test drive are correct?
The car can hold its speed at the crossing until the person steps onto it
The 0.2 m margin can make the car pass very close to the van, or even hit it
A 6-second horizon sits within the local planner's usual 2 to 8 second window
MPC should predict the whole route at once, so it never has to correct its path

---
