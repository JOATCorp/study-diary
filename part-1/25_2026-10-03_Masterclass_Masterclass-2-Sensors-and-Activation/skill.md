# Skill Analysis (`skill.md`) — 25. Masterclass 2: Sensors and Activation

- **Date:** 3 Oct 2026, 2:00 pm – 4:00 pm (`2026-10-03`)
- **Session Type:** `Masterclass` (Exam-Tested (AVT Domain))
- **Instructor / Host:** Dr Siva Ranjani C K
- **Transcript Coverage:** 88,434 characters

## 1. Core Topics & Concepts Covered
- ### Sensors, Data Preprocessing, and Activation Functions in AI Systems
- Overview of the Session
- Learning Outcomes
- Part 1: Sensor Data and Real-World AI Applications
- What is Sensor Data?
- Types of Sensors
- Sensor Data Characteristics and Problems
- Sampling and Quantization
- Real-World Applications of Sensor Data
- Smart Devices
- Smart Home and IoT Devices
- Healthcare Applications
- Autonomous Vehicles
- Part 2: Data Preprocessing and Visualization in Python

## 2. Notebook Structure & Code Patterns Practiced
### `notebook_170448_1_SfoKEnGlz1Ee0qWDsiGESjo8Ebp9ko6.ipynb` (15 cells)
**Notebook Sections:** `1. Sensor Data Simulation and Preprocessing` · `2. Sensor Data Visualization` · `3. Activation Functions in AI Systems` · `Comparison Table` · `4. Live Working Application: Smart Activity Tracker` · `5. Copy-Pasteable Standalone Live Application (For a New Colab)` · `6. ADAS Application: LiDAR Proximity & Emergency Braking Decision`
**Libraries / Imports:** `from IPython.display import clear_output`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import pandas as pd`, `import time`

**Sample Code Block from Class Notebook:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Set random seed for reproducibility
np.random.seed(42)
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- AV loop: Sense → Estimate/Understand → Decide → Act; SAE Levels L0–L2 (human supervises) vs L3–L5 (system drives).
- Sensor complementary strengths: Cameras (color/signs), LiDAR (3D point cloud), Radar (velocity & bad weather), Ultrasonic (short-range parking).
- Check domain definitions (Sensor Fusion, ISO 26262 / ASIL, CNN/YOLO perception, ODD).

## 4. Key Session Takeaways
- **Sensors convert physical quantities** (temperature, vibration, light) into digital signals
- **Preprocessing is critical:** Removes noise, fills gaps, scales values—poor preprocessing means garbage in, garbage out
- **Visualization confirms each step:** Plot before and after filtering, scaling, windowing
- **Activation functions enable learning:** Without them, networks remain linear and useless for real-world nonlinear problems
- **Match activation to task:** Sigmoid for binary, softmax for multi-class, linear for regression, tanh for bounded output
- **Integrate intelligently:** Right sensors + proper preprocessing + correct activations = reliable intelligent systems
- **Consider deployment early:** Edge devices and real-time systems have constraints on computation, memory, and power

## 5. Chronological Study Flow
- **Before This:** [← 24. Tutorial Session](../24_2026-09-29_Tutorial_Tutorial-Session/links.md)
- **After This:** [26. Program Coordinator Connect →](../26_2026-10-03_Connect_Program-Coordinator-Connect/links.md)
