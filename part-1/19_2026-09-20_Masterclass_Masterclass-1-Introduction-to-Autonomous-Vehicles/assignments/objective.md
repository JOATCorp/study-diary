# Masterclass 1 : Introduction to Autonomous Vehicles

- **Assignment ID:** `83789`
- **Lecture:** Masterclass 1 : Introduction to Autonomous Vehicles
- **LMS Status:** `overdue` (Practice Mode)
- **Total Questions Extracted:** 10

---

## Question 1 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A sensor-integration trainee needs to pick the sensor responsible for traffic sign recognition, lane departure warnings, and giving the vehicle a surround view. It is usually mounted at the front, back, left, and right of the car.

Which sensor is being described?
Camera — detects traffic signs, lane departure, park assistance, and surround views
Radar — identifies the velocity, distance, and height of objects
LiDAR — provides 360-degree coverage and is usually mounted on the roof
Ultrasonic sensor — detects very short-range obstacle distance

---

## Question 2 (`Multi-Select`)

Multi Select: Select all correct options
Which of the following statements about computer vision tasks are correct?
Object detection identifies what is in an image and where it is, by drawing a bounding box around it
Semantic segmentation classifies every pixel by class, masking two touching objects of the same class with one shared color
Instance segmentation always merges two objects of the same class into a single shared mask, even if they are two separate cars
Classification assigns a single label describing the overall content of an image, without locating any object in it

---

## Question 3 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A car can steer and control its speed by itself on the highway, but the driver must keep watching the road and stay ready to take back control at any moment.

Which SAE automation level does this describe?
L0 — No automation, the driver does everything and monitors the vehicle at all times
L2 — Partial automation, the system controls steering and speed while the driver still monitors the vehicle
L4 — High automation, the system handles driving with little to no human involvement
L5 — Full automation, the vehicle drives itself everywhere, in all conditions

---

## Question 4 (`Multi-Select`)

Multi Select: Select all correct options
Which of the following statements about how autonomous vehicles sense and understand their surroundings are correct?
The complete autonomous driving stack has four stages: perception, sensor fusion, decision, and action
Sensor fusion combines the outputs of different sensors, like camera and radar, into one time-aligned picture of the surroundings
Once sensors are combined through sensor fusion, no further calibration or synchronization between them is needed
Camera images need lens-distortion correction before being used for tasks like lane detection or sign recognition

---

## Question 5 (`Multi-Select`)

Multi Select: Select all correct options
Which of the following statements about ADAS features are correct?
Adaptive Cruise Control (ACC) automatically adjusts the vehicle's speed to keep a safe distance from the vehicle ahead
Blind Spot Detection (BSD) warns the driver when something enters a zone around the vehicle that is hard to see directly
Automatic Emergency Braking (AEB) only works above highway speeds and cannot help in city traffic
A Driver Monitoring System can detect driver drowsiness and, especially in trucks, help bring the vehicle to a safe stop

---

## Question 6 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A car is approaching the vehicle ahead too quickly. Even before the driver reacts, the car automatically applies the brakes to avoid or reduce the impact of a collision.

Which ADAS feature is being described?
Automatic Emergency Braking (AEB) — automatically brakes the vehicle to avoid or reduce a collision
Adaptive Cruise Control (ACC) — maintains a set speed while automatically keeping a safe following distance
Blind Spot Detection (BSD) — alerts the driver when something enters a zone around the vehicle they can't easily see
Lane Keep Assist — helps keep the vehicle positioned within its lane

---

## Question 7 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A model looks at a photo and outputs a single label describing the whole image: "the image contains a car." It does not say where in the image the car is.

Which computer vision task is this?
Classification — assigns a single label to the whole image
Object detection — identifies what is in the image and where it is, drawing a bounding box around it
Semantic segmentation — classifies every pixel in the image by class
Instance segmentation — separates each individual object with its own distinct mask

---

## Question 8 (`MCQ (Single-Select)`)

MCQ: Select one correct option
A robotics trainee is studying how a self-driving car processes information. The car's roof-mounted sensor detects an object ahead. Before the car can decide whether to brake or continue, another step has to figure out that the detected object is specifically a pedestrian, not a traffic sign or another vehicle.

Which stage of the autonomous vehicle pipeline does this describe?
Understand — AI and machine learning techniques interpret the sensor's data to identify what the object actually is
Perceive — a sensor sends signals around the vehicle and captures any objects or signs in range
Decide — based on traffic rules and lane position, the system decides what action to take
Act — the decided action, such as braking, is carried out

---

## Question 9 (`Multi-Select`)

Multi Select: Select all correct options
Which of the following statements about autonomous vehicle sensors are correct?
LiDAR provides 360-degree coverage around the vehicle and is usually mounted on the roof
Radar can identify the velocity, distance, and height of objects
Ultrasonic sensors are typically used for very long-range detection, such as spotting a vehicle several hundred meters away
GNSS combined with an IMU supplies motion information about the vehicle

---

## Question 10 (`MCQ (Single-Select)`)

MCQ: Select one correct option
On a day with heavy rain and poor visibility, even a human driver finds it harder to drive safely.

Why is this specifically difficult for a self-driving car's perception system?
Changing weather and illumination reduce how clearly the sensors and cameras can perceive the road
Imperfect road markings and maps make lane detection unreliable
Construction and manual traffic control require interpreting a human directing traffic instead of signals
Rare events are poorly represented in training data, so the model has not learned them

---
