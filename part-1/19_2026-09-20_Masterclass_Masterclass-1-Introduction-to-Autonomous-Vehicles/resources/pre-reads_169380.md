# Masterclass 1: Introduction to Autonomous Vehicles (pre-reads)

- **Author:** Chandramouli C
- **Module:** module-1

---

Masterclass 1: Introduction to Autonomous Vehicles



What You'll Learn

In this pre-read, you'll discover:


How today's driver-assist features (cruise control, lane-keeping) evolved into — and directly feed — full autonomous driving systems

The SAE Levels of Driving Automation (L0–L5), and why almost no commercial car on the road today is actually "self-driving" in the full sense

The five-stage pipeline every autonomous vehicle runs continuously: sensing, perception, localization, planning, and control

Why no single sensor is good enough on its own, and how AI, Machine Learning, and Computer Vision turn raw sensor data into driving decisions

Where autonomous vehicles are actually deployed today, and the safety and regulatory challenges still standing between a lab demo and a city street



Detailed Explanation

From Driver Assistance to Autonomy — How ADAS Became Self-Driving

Most modern cars already have some form of Advanced Driver Assistance Systems (ADAS) — features like cruise control, automatic emergency braking, and lane-keeping assist. These systems don't drive the car; they assist a human who is still fully in charge.

Autonomous vehicles (AVs) are the next step along the same line, not a separate invention. An AV takes the sensing and control technology ADAS pioneered and extends it to handle some or all of the actual driving task itself, without a human doing it in the moment.

Basic Cruise Control  →  Adaptive Cruise Control  →  Lane Centering + ACC  →  Full Autonomous Driving
(holds a fixed speed)    (adjusts speed to traffic)   (steers + speeds,        (handles the entire
                                                         human still drives)      driving task)

Each step in this evolution reuses the sensors and control logic of the step before it, adding more decision-making on top. That's why understanding ADAS is the natural entry point into understanding autonomy — you're not learning something unrelated, you're learning what ADAS grows into.


Key distinction: ADAS assists a driver; autonomy replaces one (for some or all of a trip). But every autonomous vehicle is built on the same sensor and control foundation ADAS established — it's an evolution, not two separate technologies.



The SAE Levels of Driving Automation — Decoding L0 to L5

The automotive industry uses a standard scale — the SAE Levels of Driving Automation — to describe exactly how much of the driving task a vehicle can handle without a human.

L0  No Automation        — Human does all driving, all the time.
L1  Driver Assistance    — One function is automated (e.g. cruise control OR lane-keeping, not both together).
L2  Partial Automation   — Steering AND acceleration are automated together, but the human must
                            keep watching the road and be ready to act immediately.
L3  Conditional Automation — The car handles most driving in defined conditions, but the human
                              must be ready to take over when asked.
L4  High Automation      — The car handles all driving within a defined area/condition (e.g. a
                            mapped city zone); no human attention is needed there at all.
L5  Full Automation      — The car handles all driving, everywhere, in all conditions. No steering
                            wheel required.

The jump from L2 to L3 is the biggest mental shift in the whole scale: below L3, the human is always the backup driver. At L3 and above, the car becomes the primary decision-maker, and the human's role shrinks or disappears.


Common misconception: Most commercial "self-driving" features advertised today — including many marketed as cutting-edge — are actually L2. True L4/L5 deployment (robotaxis in a mapped zone, for example) is still limited to specific pilot cities, not the norm.



The Autonomous Vehicle Pipeline — Sensing, Perception, Localization, Planning, Control

Every autonomous vehicle, regardless of its SAE level, runs the same five-stage loop, over and over, many times per second:

1. SENSING     →     2. PERCEPTION      →  3. LOCALIZATION    →  4. PLANNING        →  5. CONTROL
   Cameras, LiDAR,     "What is around      "Where exactly am     "What should I         Turn the plan
   radar, ultrasonic    me?" — detect        I, on the map?"       do next?" — choose     into action:
   collect raw data     objects, lanes,      Match sensor data     a path, speed,         steering,
   about the world      signs, pedestrians   to a known map        and maneuver           throttle, brakes


Sensing is pure data collection — no interpretation yet, just raw signals from the vehicle's sensors.

Perception turns that raw data into meaning: "that's a pedestrian," "that's a stop sign," "the lane curves left here."

Localization answers a different question than perception — not "what's around me" but "where am I, precisely, on a map" (this matters even with GPS, because GPS alone isn't precise enough for lane-level driving).

Planning decides what to do given everything perception and localization have established — the actual driving decision.

Control is the only stage that touches the physical car — everything before it is computation.



Forward connection: This loop doesn't run once per trip — it runs continuously, dozens of times per second, the entire time the vehicle is moving. A failure or delay at any single stage can cascade into the next one.



The AI Engine Behind the Wheel — AI, ML, Computer Vision and Sensor Technologies

The perception stage above doesn't happen by magic — it's powered by Artificial Intelligence, and specifically by Machine Learning models trained to recognise patterns in sensor data (a pedestrian's silhouette, a lane marking, a stop sign) far faster and more consistently than hand-written rules ever could.

Computer Vision is the specific branch of AI that interprets camera images — it's what performs object detection, lane detection, and traffic sign recognition inside the perception stage.

None of this works from a single sensor type alone:

Sensor        Strength                          Weakness
--------      --------                          --------
Camera        Rich detail, reads signs/colors    Struggles in fog, glare, darkness
LiDAR         Precise 3D distance, works at night Expensive, weaker on color/text
Radar         Sees through rain/fog, measures     Coarse resolution, poor at fine detail
              speed reliably
Ultrasonic    Great for very close range          Very short range only
              (parking, obstacles)
GPS / IMU     Global position, motion tracking    Not precise enough alone for lane-level driving

Because every sensor has a blind spot, real AV systems combine multiple sensor types — a practice called sensor fusion — so that one sensor's weakness is covered by another's strength.


Key mental model: There is no single "best" sensor. AI's job in an AV isn't just to interpret one sensor — it's to fuse multiple imperfect sensors into one trustworthy picture of the world.



From Lab to Road — Real-World Applications, Industry Trends, Safety and Deployment Challenges

Autonomous vehicle technology is already deployed in more places than most people realise — not just experimental robotaxis, but ADAS features in ordinary consumer cars, autonomous trucking on fixed highway routes, last-mile delivery robots, and pilot robotaxi fleets operating in specific, mapped cities.

Two industry trends are shaping where this goes next: Software-Defined Vehicles (SDVs), where a car's capabilities are increasingly defined and updated by software rather than fixed hardware, and connected mobility / Intelligent Transportation Systems (ITS), where vehicles communicate with infrastructure and each other, not just sense their immediate surroundings.

None of this scales without addressing serious safety and deployment challenges: rare "edge case" scenarios that training data rarely covers, ethical questions about how a vehicle should behave when every option carries some risk, the sheer cost and difficulty of validating a system that must be safe in effectively infinite real-world situations, and the regulatory and public-trust hurdles that come before any of it can be deployed at scale.

Sensing + Perception + Localization + Planning + Control   (the pipeline)
                    powered by
        AI + Machine Learning + Computer Vision + Sensor Fusion   (the engine)
                    evaluated against
   Safety validation + Regulation + Public trust + Edge cases    (before deployment)

Bringing it together: everything in this session — the ADAS-to-autonomy evolution, the SAE levels, the five-stage pipeline, and the AI powering it — exists to answer one practical question industry keeps asking: is this system safe and reliable enough to trust with real streets and real people? That question, and the modeling techniques used to answer it, is exactly where Module 2's work on Machine Learning and Predictive Modeling picks up.


Watch out: "The technology works in a demo" and "the technology is safe to deploy at scale" are very different claims — the gap between them is almost entirely safety validation, regulation, and edge-case testing, not raw AI capability.



Practice Exercises

1. Pattern Recognition — Which SAE Level Is This?

For each scenario below, identify the SAE Level (L0–L5) that best describes it, and explain why:

A. A car's cruise control holds a constant speed on the highway, but the driver must still steer and brake.
B. A car steers and adjusts its speed together on the highway, but the driver must keep their hands near the wheel and stay alert.
C. A robotaxi with no driver operates without any human oversight, but only within a specific, pre-mapped part of a city.
D. A car handles all driving during a specific traffic-jam scenario, letting the driver look away, as long as they're ready to retake control when the car asks.


2. Spot The Error — The "Basically Self-Driving" Claim

A colleague says: "My car has adaptive cruise control and lane-keeping assist working together, so it's basically self-driving, Level 5."

What's wrong with this claim? Identify the actual SAE Level this describes, and explain the specific gap between that level and true L5.


3. Real-Life Application — Tracing the Pipeline at a Pedestrian Crossing

A car is approaching a pedestrian crossing where someone has just stepped off the curb. Walk through what happens at each of the five pipeline stages — sensing, perception, localization, planning, control — for this exact moment, naming what each stage is doing.


4. Concept Detective — Why One Sensor Is Never Enough

Explain, in your own words, why a camera-only autonomous vehicle would struggle to drive safely at night or in heavy fog, and why combining radar and LiDAR with the camera (sensor fusion) reduces that risk. Use the sensor strengths/weaknesses table from this session to support your answer.


5. Planning Ahead — A Pre-Deployment Checklist

You're advising a company preparing to launch a new self-driving feature commercially. Build a short checklist (4–5 items) of what should be verified or in place before deployment — consider safety validation, regulatory approval, edge-case testing, sensor redundancy, and how the SAE level of the feature should be communicated to the public.
