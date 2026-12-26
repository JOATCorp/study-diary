# Revisiting: Introduction to Autonomous Vehicles - Objective

- **Assignment ID:** `86004`
- **Lecture:** Revisiting: Introduction to Autonomous Vehicles
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`Multi-Select`)

Multi Select: Select all correct options
A perception engineer who works on autonomous vehicles is checking a test log from a warehouse robot. Take pi as 3.14.

Source	Logged values
LIDAR	pulse return time = 40 nanoseconds, c = 3 x 10^8 m/s
Stereo depth camera	f = 4 mm, B = 100 mm, d = 0.2 mm
Wheel encoder	r = 10 cm, 2000 counts per revolution, 5000 ticks counted

Which conclusions hold up when the numbers are worked out?
The LIDAR reading places the obstacle 6 m away, inside a typical 12 m range
The stereo reading places the pallet 2 m away, using focal length and baseline
If disparity doubles to 0.4 mm, the computed distance doubles to 4 m as well
The 5000 ticks show that the robot's wheel has travelled about 1.57 m so far

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
An operations lead at a factory watches a robot travel along a fixed line on the floor. A worker leaves a pallet on that line, and the robot collides with it because it cannot decide to pass around it.

How should the operations lead classify this robot's movement?
Programmed movement, since it follows a path set in advance
Semi-autonomous movement, since a human is driving it here
Intelligent movement, since it senses the pallet in its way
Autonomous movement, since no joystick is guiding the robot

---

## Question 3 (`Multi-Select`)

Multi Select: Select all correct options
A navigation engineer is bringing a mobile robot into an unmapped warehouse. The robot carries a 2D LIDAR and wheel encoders, and the team is settling how its mapping will work.

Which two mapping claims should the team accept?
The LIDAR alone can build the map, since its scans show everything beyond the robot
Once a map exists, the robot localizes by fitting its current view onto the map
An occupancy grid records only the robot's own path and leaves the walls unmarked
The 2D SLAM map from this setup holds only the obstacles at the LIDAR's height

---

## Question 4 (`MCQ`)

A QA engineer is testing the close-range safety ring on a delivery robot. An ultrasonic sensor sends a burst of sound at 343 m/s, and the echo from a nearby trolley returns after 20 milliseconds.

Rounded to 2 decimal places, what is the distance to the trolley in meters?
Section 01 - Revisiting: Introduction to Autonomous Vehicles -Objective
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

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics engineer is checking a differential drive robot. The controller sends these velocity commands: left wheel 0.4 m/s and right wheel 0.7 m/s.

Which way will the robot move?
Straight ahead, because both wheels are still moving forward
To the right, because the right wheel is the faster of the two
Backward, because unequal wheel speeds reverse the direction
To the left, because the right wheel is faster than the left

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product manager is writing an introduction to autonomous robots and vehicles for new hires. The glossary needs the most precise definition of a robot, one that also holds for a car with no driver or a ball-shaped machine with no arms or legs.

Which definition should the product manager use?
A programmable machine that performs its given tasks automatically
A machine with two arms and two legs that can act on its own
A machine that can sense, compute and act on the physical world
An AI model that can see, speak and reason about any question

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A startup founder is reviewing a design note for a cafe delivery robot before the first version is built. The note contains four statements from the team.

Which statements reflect sound robot design thinking?
Motion should be predictable, smooth and intentional, so people feel comfortable near it
A robot that wanders randomly and finally reaches the table has made an intelligent decision
An under-actuated design does the same work as a fully actuated one with fewer resources
A robot with motors, a battery and a controller is autonomous once it can reach the table

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A hardware engineer at a maker of autonomous vehicles reviews a small test robot with a 2D LIDAR mounted 40 cm above the floor and a front depth camera angled upward to detect people. Test runs show that it misses low objects such as a shoe. A teammate proposes a second, downward-facing depth camera costing 60,000 rupees.

What should the engineer do instead?
Move the 2D LIDAR down to the floor, below the robot's chassis
Add a rear depth camera so low objects are seen during reverse
Add cheap ultrasonic sensors to detect what falls below both
Add a 9-axis IMU at the center to sense low objects by itself

---

## Question 9 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior robotics developer is building a virtual robot in a browser-based simulation lab, one component at a time. So far the robot has a chassis, wheels, drive motors, a 24-volt battery, a controller and a 2D LIDAR. It has no wheel encoders.

Which statement about this build is accurate?
The SLAM map builds fully, because a LIDAR alone can produce a full map
The SLAM map stays locked, as the robot cannot tell how far it moves
The SLAM map builds in 3D, because the sensor view now shows every wall
The Go to Goal command charts a path at once, with no map being needed

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A field service engineer who supports autonomous vehicles is reviewing incident logs from a robot that uses a 2D LIDAR, a stereo depth camera, side ultrasonic sensors and a 9-axis IMU.

Incident	Location	Log observation
1	Mirror-clad corridor	LIDAR gets no proper return from a mirror panel
2	Plain white wall	Stereo depth readings are unreliable
3	Aisle of steel racks	IMU magnetometer readings are disturbed
4	Narrow aisle	An ultrasonic sensor reports a wall that does not exist

Which diagnoses of these incidents are correct?
Incident 1 is expected, since a mirror reflects LIDAR light away from the detector
Incident 2 is best fixed with a rear depth camera, which adds the missing disparity
Incident 3 is expected, since steel disturbs a magnetometer, so keep the unit away
Incident 4 is fixed by using twenty ultrasonic sensors alone, which can map the site

---
