# Revisiting Masterclass: Autonomous Navigation Technologies - Subjective

- **Assignment ID:** `87408`
- **Lecture:** Revisiting Masterclass: Autonomous Navigation Technologies
- **LMS Status:** `Continue practice` (Practice Mode)

---

Problem Statement:

You are a perception engineer on an autonomous car team. A new LiDAR has just been mounted ahead of the car's center. Before the planner trusts it, you check a few readings by hand against obstacles whose map positions were surveyed. A wrong transform would put every obstacle in the wrong spot, and that error would travel down into planning and control.

Your task: Write a transform check sheet that converts three LiDAR readings into map coordinates and flags any that miss the surveyed position.

Show the working for every step. Use only the values given below.

Car pose and sensor setup:

The car center sits at (12, 8) in the map, in meters.

The heading θ is 90 degrees, so the car faces north. Angles are measured from the map's x-axis, which points east.

The LiDAR sits 0.5 meters ahead of the car center, on the car's forward axis.

In a LiDAR reading (lx, ly), lx is meters ahead and ly is meters to the side. Left is positive and right is negative.

For θ = 90 degrees, cos θ = 0 and sin θ = 1.

Transform steps for this LiDAR (all lengths in meters):

Car frame:   cx = lx + 0.5
             cy = ly
Rotation:    rx = cx·cos θ − cy·sin θ
             ry = cx·sin θ + cy·cos θ
Map frame:   mapX = carX + rx
             mapY = carY + ry

LiDAR readings with their surveyed map positions:

Reading	lx	ly	Surveyed map position
R1	4.0	0.0	(12.0, 12.5)
R2	2.5	1.0	(11.0, 11.0)
R3	6.0	-2.0	(10.0, 14.5)

Tasks:

Task 1: Move each reading into the car frame. Add the LiDAR offset to find cx and cy for R1, R2 and R3.

Task 2: Rotate by the heading. Work out rx and ry for each reading using θ = 90 degrees.

Task 3: Place each reading on the map. Add the car's map position to get mapX and mapY for each reading.

Task 4: Compare with the survey. Mark a reading PASS when both coordinates are within 0.5 meters of its surveyed position. Otherwise mark it FLAG.

Task 5: Explain any flag. In one or two sentences, name the likely cause of each flagged reading and why it matters for planning.

Bonus (Optional): Turn the car around. Redo R1 with the car facing west instead, where θ = 180 degrees, cos θ = −1 and sin θ = 0.

Output:

Your answer is one check sheet. It has a block of labelled lines for each reading, then one line explaining any flag.

Shape only, for a different situation:

Setup: car at (0, 0), heading 0 degrees (cos 0 = 1, sin 0 = 0), LiDAR 1 m ahead of center

R1 (lx = 3.0, ly = 1.0)
- Car frame: cx = 3.0 + 1 = 4.0, cy = 1.0
- Rotation: rx = 4.0 × 1 − 1.0 × 0 = 4.0, ry = 4.0 × 0 + 1.0 × 1 = 1.0
- Map position: (0 + 4.0, 0 + 1.0) = (4.0, 1.0)
- Surveyed: (4.0, 1.0)
- Check: PASS

Flag explanation: No reading was flagged.

Submission Format:

Paste your complete answer into the text box on the platform, following the structure shown in the Starter Code below.

Starter Code:

Setup: car at (12, 8), heading 90 degrees (cos 90 = 0, sin 90 = 1), LiDAR 0.5 m ahead of center

R1 (lx = 4.0, ly = 0.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (12.0, 12.5)
- Check: TODO

R2 (lx = 2.5, ly = 1.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (11.0, 11.0)
- Check: TODO

R3 (lx = 6.0, ly = -2.0)
- Car frame: cx = TODO, cy = TODO
- Rotation: rx = TODO, ry = TODO
- Map position: (TODO, TODO)
- Surveyed: (10.0, 14.5)
- Check: TODO

Flag explanation: TODO
