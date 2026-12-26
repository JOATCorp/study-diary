# 13. Revisiting Masterclass: Sensors and Activation

- **Session ID:** `176228`
- **Date & Time:** 13 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-13`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.linkedin.com/in/amit-tiwari-0b1284227/

---

## Official LMS AI Summary

### Introduction to Robotics: Actuation, SLAM, and Autonomous Navigation

This session builds on foundational concepts of autonomous mobile robots, diving deeper into how robots physically move and navigate through their environments using advanced algorithms and controllers.

## Recap of Previous Session

- **Autonomous Robot Definition**: A robot that independently decides how to move from point A to point B
- **Three-Layer Architecture**: 
  - Perception (understanding the environment)
  - Decision Making (planning paths)
  - Navigation (executing movement)
- **Sensors Covered**: LIDAR (2D and 3D), RGB/depth cameras, ultrasonic sensors, IMUs, and wheel encoders
- **Key Concepts**: Localization and SLAM (Simultaneous Localization and Mapping)

## Live Demonstration of Autonomous Navigation

The instructor demonstrated a real robot in a lab environment performing autonomous navigation:
- **Dashboard System**: A mapped environment with marked locations (tables T1-T6)
- **Autonomous Movement**: Robot autonomously navigated from one table to another by receiving a goal coordinate
- **Path Planning**: The robot planned optimal routes and followed them while avoiding obstacles and people
- **Optimization**: Robot was optimized for minimum time navigation

## Actuation: How Robots Move

### Overview of Actuators
Actuators convert electrical signals into mechanical energy, enabling robot movement. Motors are the primary actuators in robotics.

### Types of Motors

**Brushed DC Motors**
- Simple, cheap, and easy to drive
- Disadvantages: brushes wear out, creates sparks, noisy
- Applications: Small toy robots, line followers, maze solvers

**BLDC Motors (Brushless DC Motors)**
- Highly efficient, durable, and power-dense
- Requires a controller and rotor position sensing
- Hall sensors provide feedback signals (100, 110, 010, etc.) to track motor rotation
- Applications: Drones, e-bikes, AMRs (Autonomous Mobile Robots)
- Three-phase windings (U, V, W) require three-phase electrical input

**Hub Motors**
- Motor integrated directly inside the wheel tire
- Advantages: Compact, everything self-contained, no separate tire attachment needed
- No gear reduction, so speed control is direct
- Cost-effective (₹2,000-4,000 for standard sizes)
- Best for AMRs with limited chassis space

**Servo Motors**
- Equipped with gears and precise angle control
- Limited range and torque
- Applications: Robotic arms, joint control, steering mechanisms, grippers

**Stepper Motors**
- Move in discrete steps rather than smoothly
- Require high precision
- Applications: 3D printers, CNC machines

**Linear Actuators**
- Push or pull in straight lines
- Can be screw-based or linear motor-based

### Motor Selection for Autonomous Vehicles

- **Heavy vehicles with precision requirements**: BLDC motors with optical encoders and separate tires
- **Compact AMRs**: Hub motors (self-contained, space-efficient)
- **Electric vehicles (EVs)**: Hub motors exclusively
- **Drones**: BLDC motors with very high speeds

### Motor Controllers and Drivers

- **Purpose**: Convert low-voltage control signals (5V) into high-voltage power (12-24V) needed by motors
- **Hub Motor Controller**: Manages three-phase power input and receives hall sensor feedback
- **DC Motor Controller**: Amplifies signals using pulse width modulation (PWM)

## Encoders and Feedback Systems

### Why Encoders Are Essential

**Open Loop Problem**: Without feedback, commands don't guarantee execution:
- Motor told to rotate 5 times but only rotates 3 times due to friction or load
- Robot has no knowledge of actual movement

**Feedback Solution**: Encoders provide real-time motor rotation data, enabling:
- Accurate odometry (distance traveled measurement)
- Load compensation
- Precision course correction
- Path accuracy for autonomous navigation

### Types of Encoders

**Incremental Optical Encoders**
- Uses IR sensors detecting light through slots
- High precision and accuracy
- Higher cost
- Minimal electromagnetic interference

**Incremental Magnetic Sensors**
- Counts magnet passes as wheel rotates
- Good accuracy at lower cost
- Sensitive to external magnetic fields

**Absolute/Gray Coded Motors**
- Per-angle movement measurement
- Very high accuracy
- Applications: Robotic arms requiring precise positioning

**Hall Effect Sensors**
- Built into BLDC motors
- Three sensors (H1, H2, H3) detect shaft position
- Signals: 100, 110, 010, 011, 001 represent rotation steps
- Affected by external magnetic interference

### Distance Calculation Formula

**Distance = (Number of Counts / Counts per Revolution) × 2πr**

Where r is the wheel radius. This calculation determines total distance traveled based on encoder feedback.

## SLAM: Simultaneous Localization and Mapping

### Definition and Purpose

SLAM enables robots to:
- **Localize**: Determine current position and orientation
- **Map**: Build environmental map simultaneously
- Create map without pre-existing knowledge of the space

### Two Navigation Approaches

**1. Pre-Built Map Method**
- Create and save a map during initial exploration
- Robot navigates using saved map
- Requires training/calibration phase

**2. Real-Time Mapping (Free Roam)**
- Simultaneously create map while navigating
- No pre-existing map required
- Cannot direct robot to specific locations (free movement only)

### SLAM Configuration Parameters

Essential sensor data for SLAM:
- **Odometry**: Robot movement distance (from wheel encoders)
- **Base Link**: Robot's central reference frame with all sensor connections
- **LIDAR Scan Data**: Environmental perception from laser scanner

Key configurable parameters:
- **Resolution**: Map grid size (e.g., 5cm = 0.05)
- **Maximum Laser Range**: 6-12 meters depending on environment size
- **Minimum Laser Range**: Typically 20cm to ignore nearby obstacles
- **Minimum Travel Distance**: Frequency of map updates (e.g., 10cm)
- **Loop Closing**: Corrects drift when robot returns to starting point

### SLAM Algorithms

**Slam Toolbox**
- Works with 2D LIDAR and odometry
- Produces 2D occupancy grid
- Best for standard indoor AMRs with Nav2
- Efficient pose estimation

**Cartographer**
- Supports larger environments and 3D LIDARs
- Suitable for extensive outdoor mapping
- Creates 2D grids with enhanced accuracy

**RTAB-Map (Appearance-based Loop Closure)**
- Uses RGB-D cameras or depth cameras
- Produces both 2D grids and 3D point clouds
- Enables full 3D environment mapping
- Applications: Complex indoor/outdoor environments

## NAV2: Navigation Stack

### Purpose and Architecture

NAV2 (Navigation 2) takes multiple inputs to produce autonomous navigation:

**Inputs:**
- Map (static environment)
- Current pose (robot position and orientation)
- Odometry (movement data)
- Sensor data (LIDAR scans)
- Goal coordinates (destination)

**Output:**
- Command velocity (linear velocity: V)
- Angular velocity (ω/omega)
- Motor commands for movement execution

### Key NAV2 Components

**Motion Planning**
- Computes optimal path from current position to goal
- Optimization options: minimum time, minimum distance, minimum energy
- Outputs velocity commands (V and ω pairs)

**Path Optimization**
- Plans route considering environmental constraints
- Can optimize for different objectives based on configuration

**Path Smoothing**
- Converts zigzag paths into smooth curves
- Reduces jerky movements
- Improves user experience

**Controllers**
- **MPPI Controller**: Can re-plan paths if robot gets stuck; uses MPC (Model Predictive Control) with custom cost functions
- **DWA Controller**: Dynamic Window Approach for obstacle avoidance

**Behavior Trees**
- Define robot behavior in various situations:
  - What to do when stuck
  - Recovery strategies (rotate, back up, replan)
  - Fallback procedures

**Velocity Smoother**
- Prevents abrupt acceleration changes
- Reduces mechanical stress
- Example: Smooth acceleration from 5 cm/s to 10 cm/s in increments

**Collision Monitor**
- Maintains safety distances
- Implements safety patterns
- Prevents collisions with obstacles

**Differential Drive Model**
- Each tire controlled independently
- Enables smooth turning and precise maneuvers
- Standard for most AMRs

### NAV2 Navigation Parameters

**Velocity Control**
- Minimum velocity: 1 cm/s
- Maximum velocity: Configurable (robot demo uses 0.5 m/s)
- Minimum acceleration: -0.4 m/s²
- Acceleration rate: 0.2 m/s²

**Goal Alignment Tuning**
- Weight parameters control precision
- Higher weight: strict goal adherence
- Lower weight: allows compromises for faster navigation
- Forward preference: Controls reverse movement tendency

### Navigation Framework Workflow

1. **Waypoint Follower**: Enables multi-point navigation to marked locations (tables, stations)
2. **Behavior Tree Navigator**: Plans paths between poses (x, y, θ coordinates)
3. **Path Smoother Server**: Smooths navigation paths
4. **Controller Server**: Manages velocity during movement
5. **Behavior Server**: Handles recovery and contingency situations

## Practical Implementation

### Configuration Files (YAML Format)

Robot parameters are configured in YAML files specifying:
- Hardware requirements (LIDAR type, motor specifications)
- Sensor topics (data streams from sensors)
- Navigation objectives (optimization criteria)
- Safety thresholds
- Plugin selections

### Software Stack Integration

- All components (SLAM, NAV2, controllers, behaviors) run in **Robot Operating System (ROS)**
- Pre-built libraries and plugins eliminate need for custom coding
- Parameters adjusted through configuration files for different hardware/environments
- Open-source community provides extensive documentation and examples

## Key Takeaways

- **Actuators**: Motors convert electrical to mechanical energy; BLDC and hub motors are industry standard for AMRs
- **Feedback**: Encoders enable precise movement tracking and autonomous control
- **SLAM**: Robots build maps while determining their position using LIDAR and odometry fusion
- **NAV2**: Comprehensive framework handling path planning, obstacle avoidance, velocity control, and behavior management
- **Integration**: Modern robotics leverages pre-built ROS libraries requiring parameter tuning rather than from-scratch development
- **Hardware-Software Balance**: Understanding both hardware capabilities and software configurations essential for effective autonomous navigation
