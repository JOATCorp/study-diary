# 23. Masterclass 4: Autonomous Navigation Technologies

- **Session ID:** `177540`
- **Date & Time:** 28 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-28`)
- **Type:** Masterclass — Exam-Tested (AVT Domain)
- **Instructor / Host:** Dr. Raja Sekhar Sankuri
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

Resources shared :-

1. https://docs.google.com/forms/d/e/1FAIpQLSeCGttlJiHRFKGXJgnm-WzgBiCNc6CdD4e9U5IpuJa5ok-1bg/viewform

---

## Official LMS AI Summary

### Autonomous Navigation Technology, Localization, SLAM, and Path Planning

## Overview
This lecture covers the fundamental concepts of autonomous navigation systems for vehicles, including how autonomous vehicles understand their surroundings, estimate their position, build maps, and plan safe paths. The session explores the complete navigation stack comprising perception, localization, mapping, path planning, and control systems.

## Core Navigation Stack

The autonomous navigation system operates through five interconnected layers:

- **Perception**: Answers "What is around me?" by detecting objects, free space, and lane information using sensors like cameras, LIDARs, and radars
- **Localization and Mapping**: Answers "Where am I?" by estimating vehicle position and building environmental maps
- **Path Planning**: Answers "Where should I go?" by generating trajectories from start to destination
- **Control**: Converts planned trajectories into steering, throttle, and braking commands
- **Vehicle Actuation**: Produces physical movement and provides feedback for continuous refinement

## Autonomous Vehicle Sensor Suite

Autonomous vehicles rely on multiple complementary sensors, each serving specific functions:

- **Camera**: Provides visual details and helps identify objects, lanes, and traffic signals
- **LiDAR**: Measures distances and generates 3D point clouds for obstacle detection
- **Radar**: Detects objects and measures relative motion, effective in poor weather
- **IMU (Inertial Measurement Unit)**: Measures acceleration and angular motion
- **GNSS (Global Navigation Satellite System)**: Provides global positioning
- **Wheel Odometry**: Estimates motion from wheel rotations
- **Ultrasonic Sensors**: Enable short-range detection for nearby obstacles

Proper sensor placement is critical to avoid blind spots and ensure complete environmental coverage.

## Perception and Object Detection

Perception algorithms process raw sensor data into actionable information:

- **Semantic Segmentation**: Algorithms like DeepLab classify pixels into categories (road, vegetation, obstacles)
- **3D Object Detection**: Methods such as Point Pillars, VoxelNet, and CenterPoint identify vehicles, pedestrians, and objects in 3D space
- **Sensor Fusion**: Combines data from multiple sensors (cameras, LiDAR, radar) to create a comprehensive environmental representation
- **Bird's Eye View**: Provides a top-down perspective of the environment for better planning

## Localization

Localization continuously estimates the vehicle's position and orientation, answering "Where am I?"

**Key Localization Methods:**

- **GNSS/RTK**: Provides absolute global position but can degrade in tunnels and urban canyons
- **IMU and Odometry**: Provide high-rate data but accumulate errors over time (dead reckoning)
- **Map Matching**: Uses LiDAR or camera data to match current observations against reference maps
- **Probability-Based Fusion**: Combines multiple sensor sources while representing uncertainty

Localization is not simply reading GPS coordinates; it continuously estimates the most likely vehicle state from imperfect measurements.

## Mapping and SLAM

Mapping creates environmental representations for navigation:

**Mapping Approaches:**

- **Occupancy Grid Maps**: Divide space into cells marked as free, occupied, or unknown with associated probability
- **Point Cloud/Feature Maps**: Store 3D points and visual landmarks, using ICP or NDT for registration
- **HD Vector Maps**: Represent lane geometry, boundaries, signals, and signs for high-level route planning

**SLAM (Simultaneous Localization and Mapping)**: Builds maps while estimating vehicle position within them, solving the circular dependency where maps help estimate position and position helps place new observations.

**Visual SLAM Types**: ORB-SLAM, MONO-SLAM, Leo-SLAM

**LiDAR SLAM Types**: Multiple variants optimized for point cloud processing

Loop closure detection identifies previously visited locations and reduces accumulated drift.

## Probabilistic Localization Filters

Three primary filtering approaches estimate vehicle position:

**Kalman Filter:**
- Maintains a Gaussian probability distribution over possible vehicle states
- Uses two-stage process: prediction (motion model) and measurement update
- Assumes linear systems and Gaussian noise
- Computationally efficient with low cost

**Extended Kalman Filter (EKF):**
- Extends Kalman filtering to nonlinear systems using Jacobian linearization
- Linearizes nonlinear functions around current state estimate
- Moderate computational cost but can struggle with strong nonlinearities

**Unscented Kalman Filter (UKF):**
- Handles nonlinear transformations using sigma points instead of linearization
- More accurate for highly nonlinear systems
- Higher computational cost than EKF due to multiple sigma point calculations

**Particle Filter:**
- Represents belief using weighted samples (particles) around initial estimates
- Particles move according to motion model, then weighted by measurement likelihood
- Can represent multiple hypotheses and arbitrary belief distributions
- Highest computational cost; scales with particle count

## Path Planning

Path planning operates at two levels:

**Global Path Planning**: Finds routes across road networks from start to destination

Global Planning Algorithms:
- **Dijkstra**: Expands lowest-cost nodes first; slower on large maps
- **A***: Adds heuristic estimates to reduce exploration; efficient for most cases
- **D* Lite**: Repairs previously planned paths when maps change; efficient replanning
- **Hybrid A***: Considers vehicle kinematics (x, y, theta); better for real vehicle constraints
- **RRT (Rapidly-exploring Random Tree)**: Effective in high-dimensional spaces; slower convergence

**Local Path Planning**: Generates feasible short-term motions around immediate vicinity

Local Planning Approaches:
- **Sampling-Based Methods**: Generate candidate trajectories using Frenet or lattice planners
- **Dynamic Window Approach (DWA)**: Searches feasible velocity pairs considering vehicle dynamics
- **Potential Field Methods**: Attract vehicle toward goal while repelling from obstacles; risk of local minima
- **Model Predictive Control (MPC)**: Optimizes trajectory over finite horizon while considering vehicle dynamics and constraints

## Model Predictive Control (MPC) for Local Planning

MPC repeatedly plans over a finite future horizon in a closed-loop manner:

1. **Measure**: Current vehicle speed, steering angle, and yaw rate
2. **Predict**: Future vehicle motions using vehicle dynamics model
3. **Optimize**: Cost function minimizing steering, acceleration, and obstacle proximity
4. **Execute**: Apply only first control action, then advance horizon
5. **Repeat**: Measure new state and replan

MPC handles constraints and predicts future motions but requires accurate models and real-time computation capability.

## Obstacle Avoidance in Trajectory Generation

Obstacle avoidance integrates seamlessly into trajectory generation:

1. **Detect and Track**: Identify obstacles and track their positions
2. **Predict Motion**: Estimate short-term obstacle trajectories
3. **Build Cost Map**: Create cost map with inflated obstacles and keep-out zones
4. **Generate and Score**: Produce candidate trajectories, reject collisions, rank by safety and comfort
5. **Select and Track**: Execute best trajectory and replan each cycle

The system evaluates both current obstacle positions and predicted future motions when planning safe trajectories.

## Vehicle Control

Control translates planned trajectories into vehicle commands:

**Lateral Control (Steering):**
- **Pure Pursuit**: Steers toward a look-ahead point; corrects heading and cross-track errors
- **Stanley Controller**: Uses heading error and cross-track error
- **LQR (Linear Quadratic Regulator)**: Optimizes steering using model and constraints
- **MPC**: Jointly considers speed and steering with model constraints

**Longitudinal Control (Speed):**
- **PID Control**: Tracks desired speed
- **Feed-forward + PID**: Smoother, more comfortable control
- **MPC**: Jointly optimizes speed and steering

Control systems continuously measure actual vehicle motion and adjust commands if deviations occur from reference path or speed.

## Planning and Control Interaction

Planning and control work in continuous feedback loop:

- **Planning** determines desired trajectory (where vehicle should be over time)
- **Control** generates commands making vehicle follow trajectory
- **Measurement** captures actual vehicle motion
- **Feedback** adjusts control if deviations occur

The planned path is only useful if control systems can track it safely and accurately.

## Autonomous Navigation Loop

The complete autonomous navigation operates as continuous cycle:

1. Perceive surroundings using sensors
2. Localize position in map
3. Plan path to destination
4. Execute control commands
5. Measure actual movement
6. Return to step 1

This loop continues until destination is reached, with error correction happening at every stage.

## Applications Beyond Vehicles

Autonomous navigation technologies extend to:

- **Delivery Robots**: Navigate campuses and urban areas using onboard perception and mapping
- **Autonomous Drones**: Enable package delivery without human joystick control
- **Planetary Rovers**: Adapt techniques for Mars exploration with challenges including no GPS, unknown terrain, loose sand, rocks, and steep slopes

## Mars Rover Navigation Challenges

Autonomous rover projects face unique constraints:

- **No GNSS**: Cannot rely on Earth-based GPS; must use alternative localization
- **Unknown Terrain**: Rocks, loose sand, and steep slopes require robust algorithms
- **Communication Delays**: Earth-based operators cannot control in real-time; rovers must operate autonomously
- **Algorithm Selection**: Must validate approaches in simulation before testing on physical rover
- **Landing Site Selection**: Critical for rover safety and mission success

## Key Takeaways

- Autonomous navigation is fundamentally a closed-loop control problem requiring continuous perception, estimation, planning, and control
- Localization methods range from GPS-based to probabilistic filtering, with particle filters handling complex multi-modal distributions
- SLAM enables mapping in unknown environments by simultaneously estimating vehicle position and building maps
- Path planning operates at multiple levels: global routing and local trajectory generation with obstacle consideration
- Control systems must accurately track planned trajectories using lateral and longitudinal controllers
- MPC-based approaches effectively handle constraints and predict future motions for safe autonomous operation
- Successful autonomous navigation requires integrated coordination of perception, localization, mapping, planning, and control layers operating at different update rates
