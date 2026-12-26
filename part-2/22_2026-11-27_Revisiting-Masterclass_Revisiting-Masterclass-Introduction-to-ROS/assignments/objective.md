# Revisiting Masterclass: Introduction to ROS - Objective

- **Assignment ID:** `86894`
- **Lecture:** Revisiting Masterclass: Introduction to ROS
- **LMS Status:** `Continue practice` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics engineer has started a physical robot from a launch file. There is no graphical canvas, so the engineer opens a terminal to see which processes are running. The first goal is to print every node that is active in the robot system right now, including each sensor node.

Which command should the engineer run?
ros2 topic list
ros2 node list
ros2 topic echo
ros2 service list

---

## Question 2 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A field technician echoes the scan topic of a 2D LiDAR on a warehouse robot. Part of the ranges array reads:

ranges: [0.62, 0.58, Infinity, 1.75, Infinity, 3.10]

The technician needs to explain the Infinity entries to a new team member.

Which statement reads this output correctly?
The Infinity entries mark the directions where an obstacle is closest
Each value is how often the LiDAR publishes in that direction
The Infinity entries mark directions with no obstacle detected
The Infinity entries mean the LiDAR failed and must be restarted

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics developer suspects that no node is using the LiDAR data yet. The developer wants a single command that reports how many publishers and how many subscribers the /scan topic has.

Which command gives the developer exactly this information?
ros2 topic info /scan
ros2 topic hz /scan
ros2 node info /scan
ros2 topic echo /scan

---

## Question 4 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A junior robotics engineer runs two Python nodes, each in its own terminal. The key lines are:

# publisher.py
self.pub = self.create_publisher(String, 'chatter', 10)
self.timer = self.create_timer(0.5, self.timer_callback)
# timer_callback sets msg.data = 'Hello ROS 2' and calls self.pub.publish(msg)

# subscriber.py
self.sub = self.create_subscription(String, 'chatter', self.listener_callback, 10)
# listener_callback logs 'I heard: ' + msg.data

Both nodes are running, and the engineer watches the subscriber terminal for 2 seconds.

What does the subscriber terminal show in that time?
A single line, since a subscriber reads a topic only once
About two lines, one for each second the nodes run
No lines, because the subscriber never names MinimalPublisher
About four lines, each reading "I heard: Hello ROS 2"

---

## Question 5 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics startup is adding an Intel RealSense depth camera to a robot that runs ROS 2 Jazzy on a Jetson Nano. The team lead wants the camera to publish its raw image, rectified image, depth points and camera information topics with the least custom work, using a sensor package if one exists.

Which approach should the team take?
Write a new rclpy node from scratch that defines every camera topic
Flash firmware onto an ESP32 and pass the frames over a serial bridge
Install the vendor's camera package with apt, then run its launch file
Open RViz2 and add the camera topics to the display so the camera starts

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A simulation engineer adds the sensor nodes for a robot in the browser simulator. Afterwards, ros2 node list shows the LiDAR node twice, and ros2 topic info /scan reports two publishers. The engineer wants the scan data to be clean.

What should the engineer do?
Add a second subscriber to /scan so the two counts are balanced
Delete the duplicate LiDAR node so only one publisher remains
Run ros2 topic hz on /scan to halve the publishing rate
Rename the topic in the subscriber so it picks one publisher

---

## Question 7 (`Multi-Select`)

Multi Select: Select all correct options
An embedded systems engineer is adding an MPU6050 IMU to an autonomous mobile robot (AMR) whose main computer is a Raspberry Pi. The engineer drafts four statements for the build notes.

Which two statements about this IMU setup are correct?
The IMU connects to a microcontroller such as an ESP32 that runs firmware to read it
The MPU6050 is the Bosch-made IMU that costs more and gives the most sophisticated data
The developer must write the node that publishes the IMU readings as imu/data
The micro-ROS agent is a microprocessor that takes the place of the ESP32 board

---

## Question 8 (`Multi-Select`)

Multi Select: Select all correct options
A software engineer reviews this subscriber node before it is merged:

import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.sub = self.create_subscription(String, 'chatter', self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info('I heard: ' + msg.data)

Which statements about this subscriber code hold true?
The subscriber must import MinimalPublisher before it can receive chatter messages
The subscriber needs only the topic name chatter, not the publisher's identity
The subscriber only receives messages if both nodes run in the same terminal
Importing Node directly lets the code write Node instead of rclpy.node.Node

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
An integration engineer checks a delivery robot before a test run and captures this terminal output:

$ ros2 topic info /scan
Publisher count: 1
Subscription count: 0

$ ros2 topic info /camera/depth/points
Publisher count: 1
Subscription count: 2

$ ros2 topic hz /scan
average rate: 7.5

$ ros2 topic bw /camera/depth/image_raw
2.15 MB/s

Which readings of this output are correct?
No node is consuming the LiDAR scan data at the moment
Two nodes subscribe to the depth points topic, which has one publisher
The depth image topic is being published 2.15 times every second
The LiDAR publishes its scan topic about 7.5 times each second

---

## Question 10 (`Multi-Select`)

Multi Select: Select all correct options
A robotics lead is planning a wheeled AMR project in ROS 2 Jazzy. The robot has no arm. Most node code will be generated with AI tools. One team member has an Intel-chip laptop running Windows, and another has an Apple M2 MacBook. Both need Ubuntu 24.04 LTS.

Which two plans should the lead approve?
Run the introspection commands to confirm AI-written nodes publish the expected topics
Install Ubuntu side by side with macOS on the M2 MacBook to get full driver support
Give the M2 MacBook user a virtual machine such as VMware to run Ubuntu instead
Use MoveIt 2 to code the wheeled base's movement, since it is the robot movement library

---
