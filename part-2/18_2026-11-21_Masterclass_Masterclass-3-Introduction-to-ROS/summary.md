# 18. Masterclass 3: Introduction to ROS

- **Session ID:** `177047`
- **Date & Time:** 21 Nov 2026, 2:00 pm – 4:00 pm (`2026-11-21`)
- **Type:** Masterclass — Exam-Tested (AVT Domain)
- **Instructor / Host:** Ms. G. Sakthipriya
- **Tags:** Live, Academic Session, Module-2 (`mandatory`)

---

## Shared Session Notes & Links

_None provided in lecture Description._

---

## Official LMS AI Summary

### Introduction to Robot Operating System (ROS)

## Overview

This lecture provides a comprehensive introduction to Robot Operating System (ROS), covering its core advantages, computational graph architecture, applications in autonomous mobile robots, and practical workspace setup and development. ROS is presented as a meta-operating system that runs on top of standard operating systems and provides essential services for robotic applications through a distributed computing framework.

---

## Core Concepts and Advantages of ROS

### What is ROS?

- **Meta Operating System**: ROS is an open-source meta-operating system for robots that runs on top of Linux or Windows, adding robot-specific services rather than replacing the host OS
- **Key Services Provided**:
  - Hardware abstraction
  - Low-level device control
  - Message passing between processes
  - Package management
  - Tools for building and testing across multiple computers

### Primary Advantages

- **Free and Open Source**: No licensing fees; source code is accessible, modifiable, and shareable
- **Hardware Abstraction**: Enables code reusability across different robot platforms
- **Distributed Architecture**: Allows multiple programs (sensor drivers, perception, planning, control) to run on separate computers while functioning as a unified system
- **Extensive Tooling**: Provides command-line tools, graph viewers, and 3D visualizers (RViz) for debugging and visualization
- **Community Support**: Large global community with extensive documentation, tutorials, and thousands of available packages on Ross.org
- **Third-party Libraries**: Integration with computer vision, point cloud processing, and other specialized libraries
- **Ready-Made Functionality**: Pre-built packages for navigation, mapping, localization, and motion planning
- **Easy Prototyping**: Quickly assemble systems from existing components and refine only unique aspects
- **Simulation Support**: Tools like Gazebo enable software testing before deployment on real robots

### ROS Ecosystem Components

**Plumbing**: Publish-subscribe messaging infrastructure where publishers send data on named topics (e.g., camera images, LIDAR scans) and subscribers receive data without needing to know the publisher's identity

**Tools**: Configuration, launching, introspecting, debugging, visualizing, logging, and testing tools including ROS topic commands, ROS node commands, graph viewers, and RViz for 3D visualization

**Capabilities**: Ready-made robot functionality including:
  - Mobility: Navigation and path planning
  - Manipulation: Robot arm control
  - Perception: Object detection and map building from sensor data

**Community**: Global network of users and developers providing continuous improvement, integration, and documentation support

---

## ROS History and Evolution

### Development Timeline

- **2007**: ROS prototype created by Morgan at Stanford AI Lab as a research project to better connect robot software components
- **2010**: Official ROS 1.0 release (January), followed by distributions named alphabetically (Box Turtle, C Turtle, Diamond Back, Electric, Fuerte, Groovy, Hydro, Indigo, Jade, Kinetic)
- **2012-2015**: Community growth marked by RossCon annual developer conferences
- **2013**: ROS transitioned to Open Robotics Foundation (non-profit organization) to ensure long-term development independent of single companies
- **Community-Driven Development**: Each distribution maintains regular updates and improvements

### Motivation for ROS

ROS was created to break a problematic cycle in robotics research where:
1. Researchers publish papers with proof-of-concept robots
2. Code is written quickly but with poor quality prioritization
3. Subsequent labs attempt to build on previous work but struggle with messy, poorly documented code
4. Each lab rewrites software from scratch, creating redundancy and wasting research effort
5. The cycle repeats with no code reuse

ROS enables code sharing, reusability, and collaborative development across institutions.

---

## ROS Computational Graph

### Key Components

The computational graph is a network of ROS processes that process data together, consisting of:

**Nodes**: Executable programs within ROS packages that use client libraries to communicate with other nodes. Nodes can be:
  - Publishers (send data)
  - Subscribers (receive data)
  - Service servers (provide functionality)
  - Action servers (handle goal-based requests)

**Topics**: Named buses/channels where ROS nodes send messages. Any number of publishers and subscribers can connect to the same topic using standard message formats.

**Messages**: Data structures sent through topics, defined in `.msg` files. Messages can contain standard types (integers, floats, strings) or custom combinations.

**Services**: Request-reply communication mechanism where a client node sends a request to a service node, which responds. Used for one-time operations rather than continuous data flow.

**Actions**: Goal-based communication with feedback and results, suitable for long-running tasks.

**Parameters**: Configuration values stored on the ROS Master accessible to all nodes. Can be set as public (accessible by all nodes) or private (accessible only by specific nodes).

**ROS Master**: Central registry and coordinator that:
  - Connects all ROS nodes
  - Acts as DNS for nodes to locate one another
  - Handles parameter service management
  - Enables nodes to establish direct communication

**ROS Bag**: Data logging tool that records data from any ROS topics into `.bag` files for later analysis and playback, enabling data-driven debugging and testing.

### Communication Architecture

- Publishers inform the ROS Master when publishing to a topic
- Subscribers request the ROS Master to identify where to receive data
- Once connected, nodes communicate directly with each other
- Parameter server provides centralized configuration management

---

## ROS Applications: Autonomous Mobile Robots

### Workflow for Autonomous Navigation

The autonomous mobile robot system integrates environmental perception, mapping, and navigation:

1. **LIDAR Point Cloud Collection**: 3D point clouds with X (forward/backward), Y (left/right), and Z (vertical) coordinates capture spatial information about the environment and surrounding obstacles
2. **Floor Map Generation**: 2D reference layout of the environment (rooms, walls, grid) serves as input for mapping processes
3. **SLAM (Simultaneous Localization and Mapping)**: Algorithms combine point cloud data and floor maps to generate environmental representations
4. **Occupancy Grid Mapping**: Environment divided into individual cells, each marked as free (0), occupied (100), or unknown (-1)
5. **Autonomous Navigation**: Robot uses local and global cost maps to determine position and plan obstacle-free paths from point A to destination point B

### Map Types and Comparison

**2D Occupancy Grid Map**:
  - Top-down representation with cells indicating free/occupied space
  - Smaller data size and lower processing cost
  - Limited height information
  - Localization challenges if environment changes between mapping and navigation
  - Suitable for structured indoor environments

**3D SLAM Map**:
  - Complete spatial representation including height information (buildings, trees, overhead structures)
  - Larger data requirements and higher processing cost
  - Better obstacle detection and representation
  - Improved localization accuracy
  - Essential for autonomous vehicles navigating real-world environments

### LIDAR Sensor Specifications

- **2D LIDAR**: Lower point cloud density
- **3D LIDAR**: Point clouds at 50+ per second with detailed obstacle features
- **4D LIDAR**: Advanced systems providing 100-150 point clouds per second over extended ranges (up to 1000 meters), enabling detection of small objects at high vehicle speeds

### Path Planning and Navigation

- Robots use cost maps to identify safe routes
- Distance-based algorithms (e.g., A* algorithm) calculate optimal paths
- Real-time path adjustment when obstacles are encountered
- Visualization in RViz shows navigation stack, robot planning, and movement

---

## ROS Packages and Available Libraries

### Common ROS Packages by Functionality

**Motion Planning**: Computing collision-free paths or trajectories (e.g., MoveIt)

**Mapping and Localization**: Building maps and determining robot position (e.g., GMapping, AMCL)

**Navigation**: Moving robots from point A to point B while avoiding obstacles (e.g., move_base)

**Perception**: Processing sensor data from cameras and LIDAR for image processing and point cloud analysis (e.g., OpenCV, PCL)

**Coordinate Frame Representation**: Tracking relationships between coordinate frames over time (e.g., TF, TF2)

**Simulation**: Virtual environment testing before real-world deployment (e.g., Gazebo)

---

## Robots Using ROS

- **Boxer Mini 2.0**: Inspection and terrain measurement robot
- **RPA Carry Orders**: Autonomous mobile manipulator for indoor payload transport
- **Farm NG**: Autonomous electric micro tractor for agricultural applications
- **RoboVi**: Customizable humanoid platform for human-robot interaction research

---

## When to Use and When Not to Use ROS

### Beneficial Applications

- Multi-sensor, multi-actuator systems requiring distributed architecture
- Educational purposes for comprehensive robotics understanding
- Research projects seeking to avoid reinventing wheels and enable faster prototyping
- Long-term projects benefiting from community support and stability

### Limitations and Challenges

- **Steep Learning Curve**: Complex new concepts unfamiliar to many developers
- **Robot Modeling Difficulty**: Time-consuming URDF file creation for robot representation
- **Simulation Learning**: Gazebo integration with ROS requires significant effort
- **Multi-robot Complexity**: Challenges implementing distributed multi-robot applications
- **Real-time Limitations**: Limited support for real-time application development

---

## ROS File System and Package Structure

### File System Hierarchy

**Metapackages**: Collections of related packages

**Packages**: Primary ROS software units containing:
  - **Package Manifest** (`package.xml`): File format with package details including name, description, license, and dependencies
  - **Message Types** (`.msg` files): Data structure definitions for ROS messages stored in `msg/` folders
  - **Service Types** (`.srv` files): Request-response data structure definitions stored in `srv/` folders
  - Configuration files, documentation, and executable code

---

## ROS Workspace Creation and Development

### Workspace Structure

A standard ROS workspace contains three main directories:

- **src/**: Source code folder containing packages
- **build/**: Automatically generated by build tools, contains CMake and intermediate build files
- **devel/**: Automatically generated folder containing usable files from package builds and shell scripts to add workspace to ROS_PACKAGE_PATH

### Creating a ROS Workspace

**Step-by-step process**:

1. Create workspace directory: `mkdir -p <workspace_name>`
2. Create src subdirectory inside workspace
3. Navigate to src: `cd <workspace_name>/src`
4. Initialize workspace: `catkin_init_workspace`
5. Navigate to workspace root: `cd ..`
6. Build workspace: `catkin_make`
7. Source workspace environment: `source devel/setup.bash`

### Workspace Contents

Inside the src folder:
- `CMakeLists.txt`: Top-level build configuration
- Individual package folders, each containing:
  - `CMakeLists.txt`: Build instructions
  - `package.xml`: Package information
  - `src/`: Source code files
  - `include/`: Header files

### Creating ROS Packages

Packages can be created using `catkin_create_pkg` command and cloned from GitHub repositories containing pre-configured packages and dependencies.

---

## ROS Node Development

### ROS Client Libraries

**ROS C++ (roscpp)**:
  - Recommended for high-performance applications
  - Requires inclusion of header files and node initialization
  - More complex implementation

**ROS Python (rospy)**:
  - Ideal for quick prototyping
  - Simpler syntax and faster development
  - Lower performance compared to C++
  - Automatic node handling without explicit node handle creation

**ROS Lisp (rosdll)**: Primarily used for motion libraries, less popular than C++ and Python

### Node Implementation Steps

1. **Include Header Files/Modules**:
   - C++: `#include <ros/ros.h>` for ROS functionality and `#include <std_msgs/String.h>` for message types
   - Python: `import rospy` and import specific message types

2. **Initialize ROS Node**:
   - C++: `ros::init(argc, argv, "node_name");` followed by node handle creation `ros::NodeHandle nh;`
   - Python: `rospy.init_node('node_name')`

3. **Create Node Handling**:
   - C++: Requires explicit node handle for all operations (publishing, subscribing)
   - Python: Automatic handling through rospy module

4. **Logging Messages**:
   - Multiple severity levels available: `ROS_INFO`, `ROS_WARN`, `ROS_ERROR`, `ROS_DEBUG`, `ROS_FATAL`
   - Used for monitoring and debugging node execution

### Launch Files and Topics

Launch files enable launching multiple nodes together, and topics facilitate inter-node communication with published and subscribed data.

---

## Practical Implementation Tips

### LIDAR Integration and Mapping

- Identify LIDAR model and obtain driver packages from manufacturer or open-source repositories
- Connect LIDAR via Ethernet (preferred) or Wi-Fi using network settings
- Configure IP addresses correctly
- Launch LIDAR drivers before point cloud visualization
- Use RViz to add LIDAR point cloud topics and verify data
- Install mapping packages (e.g., GMapping) for SLAM operations

### Development Workflow

1. Create and source ROS workspace
2. Install required driver and navigation packages
3. Configure IP settings for hardware connections
4. Launch sensor drivers and nodes
5. Visualize in RViz to verify correct data flow
6. Test navigation stack with recorded data
7. Deploy on real robot platform

### Learning Resources

- **Ross.org**: Primary resource for packages, documentation, and tutorials
- **GitHub**: Source repositories for pre-trained models and driver implementations
- **Community Forums**: Support for troubleshooting and best practices
