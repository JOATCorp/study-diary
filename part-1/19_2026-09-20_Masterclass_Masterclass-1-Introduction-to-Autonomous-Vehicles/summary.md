# 19. Masterclass 1 : Introduction to Autonomous Vehicles

- **Session ID:** `168684`
- **Date & Time:** 20 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-20`)
- **Type:** Masterclass — Exam-Tested (AVT Domain)
- **Instructor / Host:** Dr. Raja Sekhar Sankuri
- **Tags:** Live, Academic Session, Module-1 (`mandatory`)

---

## Shared Session Notes & Links

[ADAS_AI_Workshop_Colab file](https://coding-platform.s3.amazonaws.com/dev/lms/tickets/e547970e-9e48-403e-be42-6c56216febf8/q0UMDNahCAJCDEuf.ipynb)

[Masterclass on Autonomous vehicles - Core Robotics-Lab PPT](https://coding-platform.s3.amazonaws.com/dev/lms/tickets/d43646e1-f205-493e-b116-979a7a7bce67/mp2jF3pofGwwYoAR.pptx)

---

## Official LMS AI Summary

### Introduction to Autonomous Vehicles: Perception, Decision, and Control

## Overview
This lecture covers the comprehensive framework of autonomous vehicles, focusing on how vehicles sense their environment, make decisions, and execute actions. The discussion progresses from sensor technology through object detection to vehicle control mechanisms, with practical demonstrations using real-world datasets and machine learning models.

## Understanding Autonomous Vehicles

**What is an Autonomous Vehicle?**
- A cyber system that senses its environment, estimates its own state, reasons about possible actions, and commands the vehicle without requiring continuous human control
- The essential operating loop consists of: Sense → Estimate → Decide → Act → Environment feedback

**Key Questions for Autonomous Driving:**
- What is around the vehicle?
- Where is the vehicle located?
- What might other road users do next?
- Which action is safe?
- How does the vehicle know if an action works?

## SAE Automation Levels (L0-L5)

- **L0 (No Automation):** Driver controls and monitors vehicle
- **L1 (Driver Assistance):** Driver remains in control; systems like AEB assist driver
- **L2 (Partial Automation):** System handles steering and speed; driver monitors
- **L3 (Conditional Automation):** System drives upon request; driver ready to intervene
- **L4-L5 (High Automation):** System fully autonomous; human not required

**Human Role:**
- L0-L2: Human remains active supervisor of driving
- L3+: Minimal to no human involvement needed

## Challenges in Autonomous Driving

- **Weather and Illumination:** Changing weather conditions, fog, rain, and night driving significantly affect sensor accuracy
- **Imperfect Road Markings:** Many Indian roads lack proper lane markings
- **Construction and Temporary Traffic Control:** Manual traffic signals instead of automated systems
- **Rare Events:** Poorly represented scenarios in training data
- **Uncertainty Management:** Must reliably estimate world state and choose safe actions despite measurement uncertainty
- **Real-Time Performance:** Actions must occur in real-time, not just in controlled conditions

## Autonomous Driving Technology Stack

**Four Core Components:**
1. **Perceive:** Detect and understand environment
2. **Understand:** Process sensor data and extract features
3. **Decide:** Determine appropriate action based on safety rules
4. **Act:** Execute vehicle control (acceleration, braking, steering)

## Sensor Technology

**Primary Sensors in Autonomous Vehicles:**
- **LiDAR (Laser Scanner):** 360-degree detection; identifies objects and distance
- **Cameras:** Traffic sign recognition, lane detection, obstacle detection, surroundings view
- **Radar (Short and Long Range):** Measures velocity and distance; recognizes traffic signals and speed limits
- **GNSS/IMU:** Provides motion information and vehicle positioning
- **Ultrasonic Sensors:** Short-range obstacle detection; primarily for parking assistance

**Sensor Distribution:**
- LiDAR: 360-degree coverage around vehicle
- Cameras: Front, rear, left, right sides
- Radar: Strategic positions for forward and rear detection
- Ultrasonic: Front and rear for close-range detection

## Sensor Fusion

**Process:**
- Combines data from multiple sensors for unified environmental understanding
- Requires calibration and synchronization to prevent detection delays
- Calibration methods include checkerboard patterns for accuracy

**Importance:**
- Eliminates timing gaps between sensors
- Prevents delayed object detection that could cause accidents
- Uses tools like ROS (Robotic Operating System) for data integration

## Image Processing Fundamentals

**Key Concepts:**
- Images are represented as matrices with pixel values ranging from 0-255
- **Filtering/Smoothing:** Reduces noise using Gaussian blur and other kernels
- **Edge Detection:** Uses Sobel and Canny filters
- **Color Space Conversion:** Converts between RGB, HSV, and grayscale
- **Feature Extraction:** Applies multiple filters to capture different image characteristics

**Kernel/Filter Application:**
- Small 3×3 or 2×2 matrices applied across entire image
- Each filter extracts different features (edges, brightness, shapes, corners)
- More filters = more information extraction = better model training

## Convolutional Neural Networks (CNN)

**Architecture Flow:**
1. Input image (e.g., 224×224×3 for RGB)
2. Multiple convolution blocks with kernels and filters
3. ReLU activation function (converts negative values to zero)
4. Max/average pooling for size reduction
5. Feature extraction with progressively higher-level representations
6. Flattening to vector format
7. Fully connected layers for classification
8. Output with confidence scores

**Key Principle:**
- Low-level features (edges, shapes) combine into high-level features (objects)
- Accurate object detection depends on quality of feature extraction during training
- More convolutional layers = better feature learning

## Common Perception Tasks

**Classification:**
- Identifies what object is in image (e.g., car, pedestrian, traffic light)

**Object Detection:**
- Identifies what objects are present and their locations using bounding boxes
- Critical for autonomous driving decision-making

**Semantic Segmentation:**
- Pixel-wise classification; adjacent objects of same class appear as one segment
- Useful for road and sky identification

**Instance Segmentation:**
- Separates individual objects even when adjacent
- Provides more precise object differentiation
- Uses techniques like Mask R-CNN and YOLOv8

## Object Detection Implementation

**YOLO (You Only Look Once) Models:**
- Real-time object detection framework
- Multiple versions available (v3, v5, v8, etc.)
- YOLOv8 preferred for autonomous vehicles (lightweight, real-time performance)

**Detection Pipeline:**
- Preprocessing: Image resizing, normalization
- Feature extraction via backbone network
- Feature fusion in neck layer
- Bounding box drawing in head layer
- Post-processing and confidence thresholding

**Feature Extraction:**
- Raw pixels → edges and textures → shapes → complete objects
- Progressive abstraction leads to accurate classification

## Computer Vision Challenges in Autonomous Driving

**Environmental Factors:**
- **Rainy/Foggy Conditions:** Reduced visibility and sensor accuracy
- **Shadows:** Can be misidentified as objects
- **Motion Blur:** Caused by uneven roads and vehicle movement
- **Small Objects:** Tiny traffic signs on Indian roads difficult to detect
- **Occlusion:** Objects partially hidden behind other vehicles

## Practical Implementation: Collab Demonstration

**Key Cells Covered:**
1. Library installation (UltraLytics, Gradcam, Torch, OpenCV)
2. Library imports and setup
3. Image upload and display
4. Image preprocessing (resizing, grayscale conversion, normalization)
5. Convolution operation demonstrations
6. ReLU activation function application
7. Max pooling demonstration
8. ResNet-18/50 classifier for image classification
9. Grad-CAM visualization showing model focus areas
10. YOLOv8 object detection with confidence scores
11. DeepLabV3 semantic segmentation
12. YOLOv8 instance segmentation
13. Mask-based object highlighting
14. Combined results visualization

## Popular Autonomous Driving Datasets

**Key Datasets:**
- **KITTI:** Camera and radar data; vehicle and pedestrian detection
- **Nuenes:** Camera, radar, LiDAR; multi-modal sensor fusion
- **Argoverse:** Sensor vision and object detection
- **A2D2:** Camera, radar, sensor combinations
- **BDD100K:** Large-scale video dataset; excellent for lane detection

**Dataset Characteristics:**
- Multiple sensor types and combinations
- Diverse weather conditions and scenarios
- Support for various tasks (detection, segmentation, 3D detection)
- Large annotated datasets for training robust models

## ADAS Features (Advanced Driver Assistance Systems)

**Automatic Emergency Braking (AEB):**
- Monitors front collision risk
- Warning stage → Brake assistance → Automatic braking
- Works on vehicles up to 200 km/h; cyclists up to 80 km/h
- Uses forward radar (76 GHz frequency)
- Reduces collision severity by automatic intervention during driver reaction time

**Adaptive Cruise Control (ACC):**
- Maintains set speed while automatically adjusting to preceding vehicles
- Increases speed when safe gap increases
- Standard range: 32-200 km/h
- Full speed ACC includes stop-and-go functionality
- Requires target detection, tracking, path prediction, and gap control logic

**Blind Spot Detection (BSD):**
- Monitors 32-50 meters behind vehicle; ±3 meters from sides
- Alerts when vehicles in blind spots
- Rear Corner Radar (24 GHz)
- Activates above 10 km/h speed threshold

**Extended BSD Features:**
- Rear Cross Traffic Alert (RCTA)
- Lane Change Assistance with alerts
- Based on radar-based detection

**Additional Features:**
- Lane Keeping Assistance
- Lane Departure Warning
- Traffic Sign Recognition
- Parking Assistance
- Driver Monitoring System (drowsiness detection)

## Control and Actuation

**Decision to Action Pipeline:**
- Camera captures frame
- CNN feature extraction
- Vehicle/pedestrian detection
- Lane boundary identification
- Scene understanding
- Decision algorithm determines action
- Domain controller receives decision
- Brake/acceleration control units execute action

**Key Components:**
- Electronic Stability Control (ESC)
- Anti-lock Braking System (ABS)
- Electro-hydraulic braking boosters
- Model Predictive Control algorithms

**Braking Stages:**
- Forward Collision Warning
- Partial braking
- Full braking
- Complete vehicle stop

## Safety Standards

**Critical Safety Standards:**
- **ISO 26262 (Functional Safety):** Electrical/electronic system safety on roads
- **ISO/SAE 21434 (Cybersecurity):** Security guidelines for automotive systems
- **ASIL Levels (A-D):** Automotive Safety Integrity Levels determining risk mitigation requirements

**Safety Considerations:**
- Hardware and software failure modes
- System integration and redundancy
- Safety mechanism effectiveness

## Indian ADAS Implementation Status

**OEM Deployment by Level:**

- **Tata:** Harrier, Safari, Punch, Punch EV (L1-L2)
  - Features: AEB, Traffic sign recognition, Lane detection warning

- **Mahindra:** XUV 700, HV 300, HV 3XO (L2)
  - Features: ACC, AEB

- **Honda:** City Lineup 5 (L2)

- **Kia:** Seltos, Nios, Carens, Sonet (L2)
  - Features: Rare cross traffic assistance, Smart stop-and-go

- **MG:** Astor, Gloster, Windsor (L2)

## Important Insights

**Model Training Criticality:**
- Accuracy above 95-97% essential for reliable object detection
- Poor training results in failed detection and inability to apply brakes
- Must account for background diversity and varying conditions

**Dataset Selection:**
- Image size must match training dataset specifications
- Resizing/zooming necessary for mismatched input sizes
- Dataset diversity critical for robust performance

**Real-World Implementation Challenges:**
- Indian roads lack consistent lane markings
- Traffic signals often manual rather than automated
- Sudden obstacles and unpredictable behavior common
- Requires L2-capable systems for practical Indian conditions

**Future Developments:**
- Driver monitoring systems mandatory from 2027 in commercial vehicles
- Gradual implementation of higher automation levels
- Increasing focus on robustness in diverse weather conditions
