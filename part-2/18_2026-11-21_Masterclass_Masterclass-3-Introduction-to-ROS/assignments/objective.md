# Masterclass 3: Introduction to ROS - Objective

- **Assignment ID:** `86544`
- **Lecture:** Masterclass 3: Introduction to ROS
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
During an introduction to ROS (Robot Operating System) for new hires, a robotics team lead says ROS is a "meta operating system". A new hire asks what that term means for the robot's laptop, which already runs Ubuntu.

Which statement correctly describes ROS as a meta operating system?
It replaces Linux on the robot's computer and boots directly on the hardware
It runs on top of an operating system such as Linux and adds robot services
It is the robot's brain that decides every action without any developer code
It is a runtime for one computer that cannot connect several machines together

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A perception engineer notices that the camera driver sends images to a named channel, and the object detector receives them without the driver knowing who is listening. The team never wrote any networking code to make this happen.

Which part of the ROS equation is doing this work?
Tools, the part used to configure, debug and visualise a system
Capabilities, the ready-made libraries for mobility and grasping
Plumbing, the messaging layer that moves data between programs
Ecosystem, the community, packages and tutorials around ROS

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A controls engineer is reviewing ROS for a motor controller loop that must meet strict timing deadlines on every cycle. The team lead asks which known ROS limitation matters most for this specific requirement.

Which ROS limitation should the engineer flag?
Lack of support for developing real-time applications
A steep learning curve for developers new to its concepts
Robot modelling with URDF tags that takes a lot of time
Complexity when building multi-robot distributed systems

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior robotics developer runs these commands in an Ubuntu terminal to set up a new workspace:

mkdir -p ~/amr_ws/src
cd ~/amr_ws/src
catkin_init_workspace
cd ..
catkin_make
source devel/setup.bash

Which folders will the developer see inside ~/amr_ws after these commands finish?
Only src/, since catkin_init_workspace creates no other folders
src/ and build/, since devel/ appears only after a package is added
build/ and devel/ only, since catkin_make replaces the src/ folder
src/, build/ and devel/, with the last two created by catkin_make

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A manipulation engineer is designing how a task node asks an arm node to move to a new pose. The move takes several seconds. The task node needs progress updates while the arm moves and a final outcome when it stops.

Which ROS communication channel should the engineer choose?
A topic, so the task node publishes the pose and the arm broadcasts state
A service, so the task node sends one request and waits for one response
An action, so the task node sends a goal and gets feedback plus a result
A parameter, so the pose is stored on the parameter server for the arm

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A field robotics technician connects a Velodyne LiDAR to a laptop over Ethernet. The driver package was built with catkin_make, the workspace was sourced, the LiDAR was launched, and the point cloud topic was added in RViz. RViz still shows no point cloud. The laptop's network settings were never changed from their defaults.

What is the most likely cause?
The LiDAR's IP address was never set in the laptop's network settings
RViz shows point clouds only after a SLAM map is saved as YAML and PGM
The driver had to be built with colcon build because this is ROS 1
Point clouds appear only once a camera is added alongside the LiDAR

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
A software lead is reviewing a new teammate's notes on how ROS organises software on disk and which packages cover which jobs.

Which two statements in the notes are correct?
Gazebo is the package for building a map and locating the robot within it
Message definitions live in the package's msg folder as .msg files
Service definitions live in the package's msg folder as .srv files
package.xml holds the package name, description, licence and dependencies

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A robotics team is porting a C++ node to Python with rospy. A code reviewer is checking the team's porting checklist before approving it.

Which statements on the checklist should the reviewer approve?
A rospy node needs no node handle, because rospy handles that internally
roscpp is the Python client library and is the best choice for prototyping
ROS_WARN logs a warning, while ROS_FATAL logs a fatal-level message
rospy.init_node takes the argument count, argument values and node name

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
A perception architect sketches the computation graph for a delivery robot. All nodes register with one ROS master:

Node	Publishes	Subscribes to
lidar_driver	/scan	none
camera_driver	/image	none
obstacle_detector	/obstacles	/scan, /image
planner	/path	/obstacles
rosbag recorder	none	/scan, /path

Which readings of this graph are correct?
obstacle_detector gets data from both drivers because the topic names match
/scan has one publisher and two subscribers, which a ROS topic allows
lidar_driver must know the recorder's address before it can publish /scan
The recorder writes incoming /scan and /path messages into one .bag file

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A navigation engineer runs a ROS 2 warehouse robot. The facts are:

Item	Detail
Map type	2D occupancy grid built with SLAM on Monday
Change since mapping	3 pallet stacks moved to new aisles on Wednesday
Symptom on relaunch	Robot seems unsure where it is on the same map
Sensors	One 2D LiDAR, no camera

Which conclusions are supported by these facts?
On ROS 2, move_base builds the local and global costmaps this robot uses
The local costmap tracks current position, the global one holds cell detail
Moved pallets can confuse localisation, and a camera or 3D map would help
The 2D grid keeps each pallet's height, so moved stacks are found by height

---
