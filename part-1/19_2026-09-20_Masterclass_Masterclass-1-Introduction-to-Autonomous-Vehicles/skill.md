# Skill Analysis (`skill.md`) — 19. Masterclass 1 : Introduction to Autonomous Vehicles

- **Date:** 20 Sept 2026, 2:00 pm – 4:00 pm (`2026-09-20`)
- **Session Type:** `Masterclass` (Exam-Tested (AVT Domain))
- **Instructor / Host:** Dr. Raja Sekhar Sankuri
- **Transcript Coverage:** 83,343 characters

## 1. Core Topics & Concepts Covered
- Introduction to Autonomous Vehicles: Perception, Decision, and Control
- Overview
- Understanding Autonomous Vehicles
- SAE Automation Levels (L0-L5)
- Challenges in Autonomous Driving
- Autonomous Driving Technology Stack
- Sensor Technology
- Sensor Fusion
- Image Processing Fundamentals
- Convolutional Neural Networks (CNN)
- Common Perception Tasks
- Object Detection Implementation
- Computer Vision Challenges in Autonomous Driving
- Practical Implementation: Collab Demonstration

## 2. Notebook Structure & Code Patterns Practiced
### `168684_Masterclass1_ADAS_AI_Workshop.ipynb` (36 cells)
**Libraries / Imports:** `from PIL import Image`, `from collections import Counter`, `from google.colab import files`, `from pytorch_grad_cam import GradCAM`, `from pytorch_grad_cam.utils.image import show_cam_on_image`, `from pytorch_grad_cam.utils.model_targets import ClassifierOutputTarget`, `from torchvision import transforms`, `from torchvision.models import resnet18, resnet50`, `from torchvision.models.segmentation import DeepLabV3_ResNet50_Weights`, `from torchvision.models.segmentation import deeplabv3_resnet50`, `from ultralytics import YOLO`, `import cv2`, `import matplotlib.pyplot as plt`, `import numpy as np`, `import torch`, `import torch.nn as nn`, `import torchvision`, `import torchvision.models as models`

**Sample Code Block from Class Notebook:**
```python
#Cell 1 : Install libraries
#Cell 2 : Import libraries
#Cell 3 : Upload Image
#Cell 4 : Display Image
#Cell 5 : Image Preprocessing
#Cell 6 : Convolution Demo
#Cell 7 : ReLU Demo
#Cell 8 : Max Pooling Demo
#Cell 9 : CNN Feature Maps (ResNet18)
#Cell10 : Image Classification (ResNet50)
#Cell11 : Grad
```

## 3. Exam Relevance & Negative-Marking Traps (`+4 / -1 / 0`)
- AV loop: Sense → Estimate/Understand → Decide → Act; SAE Levels L0–L2 (human supervises) vs L3–L5 (system drives).
- Sensor complementary strengths: Cameras (color/signs), LiDAR (3D point cloud), Radar (velocity & bad weather), Ultrasonic (short-range parking).
- Check domain definitions (Sensor Fusion, ISO 26262 / ASIL, CNN/YOLO perception, ODD).

## 5. Chronological Study Flow
- **Before This:** [← 18. Academic Session 8 - Introduction to NumPy - Arrays and Operations](../18_2026-09-19_Academic_Academic-Session-8-Introduction-to-NumPy-Arrays-and-Ope/links.md)
- **After This:** [20. Tutorial Session →](../20_2026-09-22_Tutorial_Tutorial-Session/links.md)
