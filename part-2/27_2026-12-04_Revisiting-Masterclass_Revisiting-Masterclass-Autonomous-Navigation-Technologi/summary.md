# 27. Revisiting Masterclass: Autonomous Navigation Technologies

- **Session ID:** `179374`
- **Date & Time:** 4 Dec 2026, 8:00 pm – 10:00 pm (`2026-12-04`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://www.atsnrobotics.com/autonomy-lab

---

## Official LMS AI Summary

### Overview of Autonomous Vehicle Navigation and Control Systems

This lecture covered the foundational concepts of autonomous vehicle navigation, combining perception, localization, mapping, planning, and control systems to enable autonomous movement from point A to point B.

## Navigation Stack: From Sensors to Steering

The navigation process involves four main layers that work in sequence:

- **Localization Layer** (10-200 Hz): Consumes odometry, IMU data, GNSS signals, and LIDAR scans to produce pose, velocity, and covariance measurements
- **Perception/Mapping Layer** (10-30 Hz): Processes point clouds, images, and pose data to generate cost maps and track dynamic obstacles
- **Global Planning Layer** (Up to 1 Hz): Uses predefined static maps to generate reference paths from current position to goal, optimizing for distance, time, or energy
- **Local Planning Layer** (10-20 Hz): Makes real-time decisions using live cost maps and dynamic obstacle predictions to avoid collisions
- **Control Layer** (50-100 Hz): Translates planned trajectories into actual wheel acceleration, steering commands, and velocity adjustments

Each layer builds trust on the previous one, so errors propagate downstream through the system.

## Coordinate Frames and Transform Pipeline

Understanding spatial relationships requires transforming sensor data between multiple coordinate frames:

- **Map Frame**: Global reference of the environment with absolute coordinates
- **Base Link (Car Center)**: The reference point from which all robot measurements are calculated
- **Sensor Frames**: Individual coordinate systems for each sensor (LIDAR, camera, IMU)

Transformation is necessary because sensors are mounted at different locations relative to the car's center. For example, if a LIDAR mounted 1 meter ahead of the car's center detects an obstacle 4 meters away, the actual distance from the car's center is 5 meters. The URDF (Unified Robot Description Format) file defines the robot's physical structure and sensor positions, enabling proper coordinate frame transformations through ROS's TF (Transform Frame) system.

## Odometry and Drift Problems

Odometry estimates vehicle movement through wheel encoders and motion sensors:

- **Wheel Encoders**: Measure wheel rotations, converted to distance traveled using wheel radius and circumference
- **IMU (Inertial Measurement Unit)**: Provides pitch, roll, and yaw rotation data
- **Motion Estimation**: Combining these measurements estimates how far the vehicle has moved

**Critical Challenge - Odometry Drift**: 
- Wheel slipping on slippery surfaces causes false movement readings
- Small heading errors accumulate rapidly (1 degree error = 1.7 meters drift over 100 meters)
- Worn tires and sensor biases compound errors
- These errors "pile up" and cannot be corrected retroactively without additional sensor fusion

## Map Types for Autonomous Navigation

**Occupancy Grid Map**:
- 2D grid-based representation dividing space into cells
- Each cell marked as occupied, free, or unknown (50/50 probability)
- Confidence increases with repeated observations
- Best for 2D LIDAR and obstacle avoidance in indoor environments
- Grows with area and resolution

**Point Cloud Map**:
- 3D representation created by 3D LIDAR systems
- Dense point clusters represent buildings or obstacles
- Sparse point lines represent walls
- Upright point clusters represent people
- Can be remapped when environmental conditions change (seasons, weather)
- Best for comprehensive 3D environment mapping

**HD (High-Definition) Map**:
- Topological and rule-based map incorporating lane markings, traffic signs, speed limits
- Includes crosswalks, lane edges, traffic light positions
- Understands driving rules and constraints
- Created through surveys and satellite imagery (similar to Google Maps)
- Provides context beyond physical obstacles

## Probabilistic Localization and Sensor Fusion

Localization uses a predict-observe-correct cycle rather than claiming absolute position knowledge:

- **Prediction Phase**: Estimate new position based on motion model and previous state
- **Observation Phase**: Compare sensor readings against known map features
- **Correction Phase**: Update belief by blending multiple sensor inputs

**Kalman Filter Approach**: When multiple sensors provide conflicting information (wheels say 15 meters moved, GPS says 16 meters), the filter blends these inputs based on sensor reliability to produce optimal estimate (15.5 meters).

**Extended Kalman Filter (EKF)**: Handles curved paths by "zooming in" on curve sections until they appear linear, then estimating locally

**Unscented Kalman Filter (UKF)**: Sends "scout" particles ahead to predict outcomes on sharp curves; better for high-curvature paths

**Particle Filter**: Maintains crowd of position guesses that multiply when matching sensor observations and die off when inconsistent with measurements

## SLAM (Simultaneous Localization and Mapping)

SLAM combines localization with map building in real-time:

- Detects and remembers landmarks during exploration
- Closes loops by recognizing previously visited areas
- Corrects accumulated drift when loop closure occurs
- Different implementations: EKF-SLAM (classical), Particle SLAM, Graph SLAM (Cartographer, LeGO-LOAM, ORB-SLAM3)

## Route Planning Methods

**Global Planning Algorithms** (optimizing for shortest distance):

- **Dijkstra**: Explores all directions without heuristics; guaranteed shortest path but computationally expensive
- **A* (A-Star)**: Uses heuristic (straight-line distance to goal) to focus search; faster than Dijkstra while maintaining optimality
- **Hybrid A***: Combines A* heuristics with vehicle kinematic constraints
- **RRT (Rapidly Exploring Random Tree)**: Probabilistically builds tree of random branches; useful for complex environments

Global planners publish less frequently (1 Hz) because they work with static maps and don't need to remember dynamic obstacles.

## Model Predictive Control (MPC)

Control translates planned paths into actual vehicle motion:

- **Planning Phase**: Determines what path to follow from A to B
- **Control Phase**: Decides how fast to move and when to steer to stay on that path

**MPC Process**:
1. Look ahead a fixed distance and predict next actions
2. Evaluate trajectory against constraints (speed limits, lane boundaries, obstacle distances)
3. Apply best action and repeat
4. Correct continuously if drifting from planned path

Different control methods serve different purposes:
- **Pure Pursuit**: Steer toward a point ahead on the path
- **Stanley Method**: Correct both heading error and lateral offset from centerline
- **PID (Proportional-Integral-Derivative)**: React to gap between desired and actual position, adjusting proportionally to change rate

## Pedestrian-Aware Planning and Contingency Handling

Autonomous systems must predict multiple possible futures:

- **Multiple Future Prediction**: A pedestrian at a zebra crossing might walk straight or cross; vehicle must prepare for both scenarios
- **Contingency Planning**: Even if a ball can be easily avoided, predict that a child might run to retrieve it; therefore slow down preemptively
- **Uncertainty Management**: Lower visibility (fog) requires slower speeds and larger safety margins; higher visibility allows faster decision-making

## Comparison: Tesla vs. Waymo Approaches

**Waymo (LIDAR-based)**:
- Uses 3D LIDAR for 360-degree perception
- Requires less training data and GPU compute
- Easier design complexity with established algorithms
- Higher sensor cost due to expensive LIDAR systems

**Tesla (Camera-only)**:
- Four cameras (front, sides, back) provide redundant vision
- Mimics human perception more closely
- Requires massive training data and powerful GPU processing
- More complex machine learning but lower sensor cost
- Uses Vision-Language-Action models with large language models

## Key Challenges in Indian Roads

Autonomous navigation in India requires sophisticated uncertainty handling due to:

- Unpredictable driving behaviors
- Mixed vehicle types and non-standard road usage
- Inadequate road infrastructure
- Requires more advanced algorithms than developed nations with standardized driving patterns

## Practical Workshop Activities

The Autonomy Lab simulations provide hands-on learning:

- **Frame Detective**: Visualize coordinate frame transformations between map view (top-down) and car view (forward-looking perspective)
- **Drift Walker**: Simulate odometry drift by driving a 1-meter or 8-meter square; adjust wheel slip, wheel radius error, gyro bias, and sensor noise to observe cumulative drift effects

Understanding how errors compound helps designers implement robust sensor fusion and localization systems.
