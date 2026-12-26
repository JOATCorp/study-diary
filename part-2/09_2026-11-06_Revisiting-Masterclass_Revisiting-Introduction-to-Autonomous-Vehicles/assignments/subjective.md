# Revisiting: Introduction to Autonomous Vehicles - Subjective

- **Assignment ID:** `86003`
- **Lecture:** Revisiting: Introduction to Autonomous Vehicles
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Draft a version-one sensor plan for a hotel delivery robot that stays within a 45,000-rupee sensor budget.

You are a systems engineer at a hospitality robotics startup. The robot must carry orders from the kitchen to guest rooms with no human driving it. Your plan decides what to buy, where to mount it and how the robot will navigate.

2. Approach:

Read each site risk in the brief and note which sensor can handle it.

Choose items from the supplier quote and keep the total at or under 45,000 rupees.

Give each chosen item a mount position and one clear job.

Name two items you are leaving out, with one reason for each.

Pick a pre-built map or an on-the-fly map, and name the one parameter the robot should minimize.

Write one line explaining why the robot needs sensor fusion instead of one best sensor.

3. Expected Output:

Site brief:

Glass doors stand at the lobby entrance.

Guests walk through the corridors unpredictably.

Shoes are sometimes left on the floor outside room doors.

Steel luggage racks line the service corridor.

The service corridor is dim at night.

The onboard computer is modest, and the floor layout rarely changes.

Staff can drive the robot around each floor once before launch.

The battery must last a full shift.

Supplier quote:

Item	Price in rupees
2D LIDAR	10,000
3D LIDAR	80,000
Depth camera	30,000
Ultrasonic sensor	50 each
6-axis IMU	1,500
9-axis IMU	2,000
Wheel motors with encoders	3,000

Expected output for that input: a plan in plain lines and bullets, with one labelled entry per chosen item. One entry looks like this:

2D LIDAR
- Mount: on top of the robot, for a clear 360-degree view
- Job: detect walls and obstacles at its own height, and feed SLAM
- Cost: 10,000 rupees

4. Starter Code:

Use this structure for your answer:

Budget: 45,000 rupees

Section 1 - Items to buy
[Item name]
- Mount: [where it goes]
- Job: [what it does for this hotel]
- Cost: [rupees]
(repeat for each item)
Total: [sum] rupees

Section 2 - Items left out
- [Item]: [reason]
- [Item]: [reason]

Section 3 - Site risks covered
- Glass doors: [sensor and why]
- Guests: [sensor and why]
- Shoes: [sensor and why]
- Steel racks: [choice and why]
- Dim corridor: [sensor and why]

Section 4 - Navigation
- Map approach: [pre-built or on-the-fly, and why]
- Parameter to minimize: [one parameter and why]

Section 5 - Sensor fusion
- [one line]

Bonus (Optional):

Name the Linux tools you would use to test this plan in a proper robotics simulation, and say which floor area you would test first. Not graded.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code above.
