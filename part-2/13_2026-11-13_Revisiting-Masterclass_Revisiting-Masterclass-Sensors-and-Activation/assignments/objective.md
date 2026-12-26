# Revisiting Masterclass: Sensors and Activation - Objective

- **Assignment ID:** `86100`
- **Lecture:** Revisiting Masterclass: Sensors and Activation
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics hardware engineer is designing a gripper hand for an autonomous mobile robot. A hand with full human dexterity would need 27 motors. The engineer instead uses only three motors and moves the remaining joints through tendons and pulleys.

Which kind of design has the engineer chosen?
A fully actuated design
An under-actuated design
An open-loop control design
A differential drive design

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A firmware engineer is reading the three Hall sensors (H1, H2, H3) of a three-phase BLDC motor. Each bit of the signal (H1 H2 H3) reads 1 when the rotor is over or next to that sensor. Over H1 only gives 100, and between H1 and H2 gives 110. The engineer now reads the signal 011.

Where is the rotor at this moment?
The rotor is over Hall sensor H1 only
The rotor sits between sensors H1 and H2
The rotor is over Hall sensor H3 only
The rotor sits between sensors H2 and H3

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A warehouse robotics engineer has a robot with a depth camera. The team needs a map that includes the third dimension, such as shelf edges above and below a 2D LiDAR's scan height. The engineer wants an existing SLAM algorithm imported into ROS rather than one coded by hand.

Which algorithm should the engineer pick?
RTAB-Map, which outputs a 3D point cloud
SLAM Toolbox, which uses a 2D LiDAR
Cartographer, which outputs a 2D grid
Nav2, which publishes command velocity

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics software engineer is watching an autonomous Nav2 robot whose velocity smoother is active. The robot is moving at 12 cm/s, and the controller now asks for 16 cm/s.

How does the velocity change as the robot speeds up?
It jumps from 12 cm/s straight to 16 cm/s
It rises 12, 20, then settles at 16 cm/s
It steps through 13, 14 and 15 to 16 cm/s
It drops to 0 cm/s, then starts at 16 cm/s

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A product engineer is choosing drive motors for a small indoor restaurant robot. The chassis is tight and must leave room for batteries. Indoor floors rarely damage tires, and the team wants the most hassle-free build with motion feedback included.

Which motor option should the engineer choose?
Stepper motors with tires attached to each
Hub motors with built-in Hall sensors
BLDC motors with optical encoders and tires
Brushed DC motors driven by an L293D IC

---

## Question 6 (`MCQ`)

A firmware engineer is checking odometry on a delivery robot. The wheel encoder gives 12 counts per revolution. During one test run it records 84 counts. The wheel radius is 0.08 m. Use π = 3.14159.

Rounded to 2 decimal places, how far did the wheel travel in meters?
Section 01 - Revisiting Masterclass: Sensors and Activation - Objective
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
A junior electronics engineer is wiring the drive system of an autonomous mobile robot. A microcontroller sends speed commands, a motor controller sits in between, and the robot uses BLDC and hub motors.

Which two statements about this motor control setup are correct?
PWM sends the DC signal as pulses whose width sets motor speed
A microcontroller can drive the motor directly, as both use 5 V
A 15:1 gearbox reduces the BLDC motor's output speed 15 times
A hub motor can add a gearbox to raise its fixed torque further

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A field robotics engineer tests a robot in open-loop mode. It carries a 40 kg load and is commanded to move 200 cm. Under the load, the wheel actually covers only 70 cm. The engineer plans to add an encoder.

Which statements about this situation are correct?
The open-loop driver notices the shortfall and resends the command
An encoder report lets the controller command the remaining 130 cm
Widening the PWM pulses alone guarantees the full 200 cm is covered
Odometry, measuring how far the robot moved, needs this feedback

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A robotics integration engineer is reviewing a SLAM setup in ROS for an autonomous robot in a hotel hall about 25 m across. The robot's 2D LiDAR has a maximum range of 12 m. Two support pillars sit 15 cm from the LiDAR. A teammate proposes these values:

File	Parameter	Proposed value
slam_mapping.yaml	Resolution	0.1
slam_mapping.yaml	Maximum laser range	12 m
slam_mapping.yaml	Minimum laser range	20 cm
slam_toolbox.yaml (navigation)	Loop closing	true

Which statements about this proposal are correct?
A resolution of 0.1 means each map cell covers 10 cm
A 20 cm minimum range makes the 15 cm pillars show up as walls
Loop closing should stay true in the navigation file as well
A 12 m maximum range uses the LiDAR's full reach for the big hall

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A navigation engineer is tuning the MPPI controller and Nav2 stack of an autonomous restaurant robot with two driven wheels, each with its own motor. Staff report three problems. The robot reverses back to the kitchen, its shortest path looks zigzag and jerky, and it stops without facing the table.

Which two changes address these problems correctly?
Lower the prefer forward critic weight so the robot stops reversing
Rely on the smoother server to turn the zigzag path into a soft curve
Raise the goal angle critic weight, for example to 10, to face the table
Switch the motion model to rear drive, since each driven wheel has a motor

---
