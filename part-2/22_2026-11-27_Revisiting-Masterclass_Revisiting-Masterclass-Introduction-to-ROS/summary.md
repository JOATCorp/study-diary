# 22. Revisiting Masterclass: Introduction to ROS

- **Session ID:** `177781`
- **Date & Time:** 27 Nov 2026, 8:00 pm – 10:00 pm (`2026-11-27`)
- **Type:** Revisiting-Masterclass — Exam-Tested (AVT Domain Revision)
- **Instructor / Host:** Amit Tiwari
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Introduction to ROS 2 and Robot Operating System Framework

## Overview

ROS 2 (Robot Operating System 2) is a middleware framework built on top of Linux that enables communication between different layers of robotic systems. It provides tools, libraries, and conventions for building modular robot applications by connecting sensors, processors, and actuators through a standardized communication protocol.

## What is ROS 2?

- **Not an Operating System**: Despite its name, ROS 2 is a middleware framework, not a true operating system
- **Built on Linux**: Most robotic coding happens in Linux due to its superior hardware connectivity and abundant open-source resources
- **Communication Foundation**: Built on Data Distribution Service (DDS) for real-time, reliable communication between processes
- **Modularity**: Enables separation of concerns where each component operates independently

## Why ROS 2 Over ROS 1

| Feature | ROS 1 | ROS 2 |
|---------|-------|-------|
| Communication | Custom | Industry Standard (DDS) |
| Real-time Capabilities | Not supported | Fully supported |
| Multi-Robot Control | Not available | Supported |
| Security | Not built-in | Built-in DDS Security |
| Operating Systems | Linux only | Linux, macOS, Windows |
| Node Lifecycle | No managed states | Managed node lifecycle |
| Status | Ended (May 2025) | Active Development |

## Installation and Setup

### Installation Steps on Linux

1. **Add Repository**: Use `sudo` commands to add ROS software properties and repositories
2. **Fetch ROS Distro**: Use `curl` command to call GitHub repository containing ROS distribution
3. **Update System**: Run system update after adding repository
4. **Install ROS 2 Jazzy**: Execute `sudo apt install ros-jazzy-desktop`
5. **Source Setup Script**: Run `source /opt/ros/jazzy/setup.bash` each time, or add to shell permanently

### Recommended System
- **Ubuntu 24.04 LTS** for ROS 2 Jazzy (latest recommended distribution)
- Can be installed alongside existing operating system without deleting it

## Core Concepts of ROS 2

### 1. Nodes

- **Building Blocks**: Fundamental units of ROS 2 applications; every independent process is built as a node
- **Single Purpose Design**: Each node performs one specific task (e.g., camera node captures images, LIDAR node reads distance data)
- **Language Agnostic**: Can be written in Python or C++
- **Independent Operation**: If one node fails, others continue functioning, ensuring system resilience
- **Communication**: Nodes communicate with each other through topics by publishing and subscribing

### 2. Topics

- **Data Channels**: Nodes publish data through topics and subscribe to receive continuous data streams
- **Examples**:
  - Depth camera publishes: `image_raw`, `depth_points`, `camera_info`
  - LIDAR publishes: `scan`, `point_cloud`
  - IMU publishes: `imu_data`
  - Motors publish: `odom` (odometry)
- **Multiple Publishers/Subscribers**: One topic can have many publishers and subscribers simultaneously
- **Message Types**: Each topic carries specific message types with defined data structures
- **Publisher Anonymity**: Publishers don't know who subscribes to their data; subscribers don't know the origin

### 3. Services

- **Request-Response Pattern**: One-shot calls for short operations requiring immediate response
- **Client-Server Model**: Client sends request to service, server processes and replies
- **Use Cases**:
  - Toggle sensor on/off
  - Request map snapshot
  - Trigger calibration
  - Get or set parameters
- **Efficiency**: Better than creating separate nodes for simple, one-time operations

### 4. Actions

- **Long-Running Tasks**: For operations requiring sustained feedback and potentially cancellation
- **Goal-Based**: Client sends goal to action server, which provides feedback during execution
- **Components**:
  - **Goal**: Destination or objective
  - **Feedback**: Progress updates (e.g., "2.1 meters remaining to destination")
  - **Result**: Final outcome of the operation
- **Cancellation**: Can be cancelled if progress stalls or timeout occurs
- **Example**: Navigation action from point A to point B with real-time feedback

## Practical Implementation: Autonomous Mobile Robot Architecture

### Input Layer (Sensors)

**Depth Camera (Intel RealSense)**
- Publishes: `camera/color/image_raw`, `camera/depth/image_raw`, `camera/depth/points`
- Connected to: Jetson Nano or similar processor
- Purpose: RGB images and 3D point cloud data

**LIDAR (RP LIDAR)**
- Publishes: `scan`, `point_cloud`
- Purpose: 360-degree environmental mapping with distance calculations
- Frequency: Typically 20 Hz

**IMU (MPU 6050 or BNO 055)**
- Publishes: `imu/data`
- Provides: Roll, pitch, yaw angles; accelerometer readings; gyroscope readings
- Connection: ESP 32 or Arduino microcontroller

**Ultrasonic Sensor (Proximity Sensor)**
- Publishes: `ultrasonic/range`
- Purpose: Short-range obstacle detection

### Processing Layer

**SLAM Toolbox (Simultaneous Localization and Mapping)**
- Subscribes to: `scan` (from LIDAR), `odom` (from motors)
- Publishes: `map`, `transform`
- Purpose: Creates environmental map and estimates robot position within it
- Requires sensor fusion for accuracy

**Extended Kalman Filter (EKF) Localization**
- Subscribes to: `imu/data`, `odom`, IMU sensor data
- Purpose: Fuses multiple sensor inputs for accurate pose estimation
- Improves robot positioning accuracy

**Navigation Stack (Nav2)**
- Subscribes to: `map` (from SLAM), `scan` (from LIDAR), `odom` (from motors)
- Publishes: `cmd_vel` (velocity commands)
- Purpose: Path planning and autonomous navigation

**Object Detection Node**
- Subscribes to: `camera/color/image_raw`, `camera/depth/points`
- Purpose: Identifies obstacles and objects using computer vision

**Safety Shield Node**
- Subscribes to: `ultrasonic/range`
- Publishes: `cmd_vel` (emergency stop commands)
- Purpose: Prevents collisions by overriding navigation commands

### Output Layer (Actuators)

**Differential Drive Motors**
- Receives: `cmd_vel` (velocity commands from navigation)
- Publishes: `odom` (encoder feedback showing distance traveled)
- Purpose: Propels robot forward/backward and rotation

## Modular System Architecture

```
Sensors (Input)
    ↓
Topic Publishing (data streams)
    ↓
Processing Nodes (SLAM, Navigation, Detection)
    ↓
Topic Subscribing (data consumption)
    ↓
Actuators (Output)
    ↓
Feedback Loop (odometry back to sensors)
```

## Essential ROS 2 Command Line Tools

### Node Management

**List Active Nodes**
```bash
ros2 node list
```
- Displays all currently running nodes
- First diagnostic step when troubleshooting robot behavior

**Get Node Information**
```bash
ros2 node info /node_name
```
- Shows node details: processor, category, publishers, subscribers
- Reveals which topics node publishes and subscribes to

### Topic Management

**List All Topics**
```bash
ros2 topic list
```
- Shows all currently published topics in the system
- Essential for understanding data flow

**Get Topic Information**
```bash
ros2 topic info /topic_name
```
- Number of publishers and subscribers
- Message type information

**Echo Topic Data**
```bash
ros2 topic echo /topic_name
```
- Displays real-time data being published on a topic
- Useful for debugging sensor outputs
- Press Ctrl+C to stop

**Check Publication Frequency**
```bash
ros2 topic hz /topic_name
```
- Measures how frequently a topic publishes
- Helps identify performance bottlenecks

**Check Bandwidth**
```bash
ros2 topic bw /topic_name
```
- Displays data transmission rate
- Useful for optimization

### Service Management

**List Available Services**
```bash
ros2 service list
```
- Shows all callable services in the system

## Writing Custom Nodes

### Basic Publisher Node (Python)

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(0.5, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello ROS 2: {self.count}'
        self.publisher_.publish(msg)
        self.count += 1
```

### Basic Subscriber Node (Python)

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String, 'chatter', self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: {msg.data}')
```

## Launch Files

**Purpose**: Simultaneously start multiple nodes and configure their parameters

**Example Structure**:
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='realsense2_camera',
            executable='realsense2_camera_node',
            name='depth_camera'
        ),
        Node(
            package='rplidar_ros',
            executable='rplidar_node',
            name='lidar'
        )
    ])
```

**Execution**:
```bash
ros2 launch my_robot robot_launch.py
```

## Sensor Integration

### Depth Camera (RealSense)
- **Installation**: `sudo apt install ros-jazzy-realsense2-camera`
- **Launch**: `ros2 launch realsense2_camera rs_launch.py`
- **Topics Published**: Raw images, depth points, camera info

### LIDAR (RP LIDAR)
- **Installation**: `sudo apt install ros-jazzy-rplidar-ros`
- **Launch**: `ros2 launch rplidar_ros rplidar_a1_launch.py`
- **Topics Published**: Scan data, point clouds

### IMU Sensor
- **Hardware**: Connected to ESP 32 or Arduino
- **Process**: Read sensor via microcontroller firmware, publish via serial bridge
- **Library**: ADAFruit Libraries for sensor-specific readings

## Visualization and Simulation Tools

### RViz 2 (Robot Visualization)
- **Purpose**: Graphical visualization of robot state, sensor data, and navigation
- **Launch**: `rviz2`
- **Features**:
  - View robot in 3D space
  - Visualize LIDAR scans
  - Display maps
  - Publish goal poses
  - Monitor real-time robot movement

### Gazebo (Physics Simulation)
- **Purpose**: Realistic physics-based robot simulation
- **Use Cases**: Test robots in custom environments before hardware deployment
- **Features**:
  - Full robot model with physics
  - Environment design
  - Sensor simulation
  - Realistic behavior testing

## Debugging Workflow

1. **Check Active Nodes**: `ros2 node list`
2. **Verify Topic Publishing**: `ros2 topic list`
3. **Inspect Topic Data**: `ros2 topic echo /topic_name`
4. **Check Node Relationships**: `ros2 node info /node_name`
5. **Monitor Publication Rate**: `ros2 topic hz /topic_name`
6. **Visualize System**: Use RViz 2 for graphical debugging

## Key Principles for Robust Robot Design

- **Modularity**: Separate concerns into individual nodes
- **Fault Tolerance**: System continues if one node fails
- **Standard Communication**: Use DDS for industry-grade reliability
- **Sensor Fusion**: Combine multiple sensors for accurate perception
- **Feedback Loops**: Use odometry and sensor data to maintain state
- **Reusable Packages**: Leverage community packages instead of reinventing components

## Real-World Applications

ROS 2 enables development of:
- Autonomous Mobile Robots (AMRs)
- Robotic Arms and Manipulators
- Delivery Robots
- Warehouse Automation
- Perception Systems
- Multi-Robot Systems

## Next Steps

- Install Ubuntu 24.04 LTS on your system
- Install ROS 2 Jazzy using provided commands
- Practice with TurtleBot simulation
- Explore SLAM and Nav2 libraries for autonomous navigation
- Study MoveIt for robotic arm manipulation
- Experiment with custom node development
