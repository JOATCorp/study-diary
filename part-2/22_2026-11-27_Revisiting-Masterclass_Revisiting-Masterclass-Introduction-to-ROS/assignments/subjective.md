# Revisiting Masterclass: Introduction to ROS - Subjective

- **Assignment ID:** `86895`
- **Lecture:** Revisiting Masterclass: Introduction to ROS
- **LMS Status:** `Continue practice` (Practice Mode)

---

1. Problem Statement:

Your task: Write a Python function that counts the publishers and subscribers of every topic in a robot's planned node list.

You are a robotics engineer reviewing an AI-generated ROS 2 architecture before it runs on a real robot. On the robot you would run ros2 topic info for each topic. Here you rebuild that same report from the planned node list, so duplicate nodes show up early.

2. Approach:

Read each node's publishes and subscribes lists from the sample input.

Keep a running publisher count and subscriber count for every topic name.

Count a node that appears twice as two separate publishers, just as ros2 node list would show it twice.

Sort the topics by name and build one line per topic in the format shown below.

Add "(check for duplicate nodes)" to any topic that has more than one publisher.

Use plain Python only, with no external libraries and no rclpy.

3. Expected Output:

Sample input (the planned node list):

SAMPLE_NODES = [
    {"name": "/depth_camera", "publishes": ["/camera/depth/image_raw", "/camera/depth/points"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/imu", "publishes": ["/imu/data"], "subscribes": []},
    {"name": "/object_detection", "publishes": [], "subscribes": ["/camera/depth/image_raw", "/camera/depth/points"]},
    {"name": "/ekf_localisation", "publishes": [], "subscribes": ["/imu/data"]},
]

Expected output for that input:

/camera/depth/image_raw: publishers=1, subscribers=1
/camera/depth/points: publishers=1, subscribers=1
/imu/data: publishers=1, subscribers=1
/scan: publishers=2, subscribers=0 (check for duplicate nodes)

4. Starter Code:

SAMPLE_NODES = [
    {"name": "/depth_camera", "publishes": ["/camera/depth/image_raw", "/camera/depth/points"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/lidar", "publishes": ["/scan"], "subscribes": []},
    {"name": "/imu", "publishes": ["/imu/data"], "subscribes": []},
    {"name": "/object_detection", "publishes": [], "subscribes": ["/camera/depth/image_raw", "/camera/depth/points"]},
    {"name": "/ekf_localisation", "publishes": [], "subscribes": ["/imu/data"]},
]

def topic_report(nodes):
    """Return one report line per topic, sorted by topic name."""
    # TODO: count publishers and subscribers for each topic
    # TODO: build the sorted report lines, flagging topics with more than one publisher
    lines = []
    return lines

if __name__ == "__main__":
    for line in topic_report(SAMPLE_NODES):
        print(line)

Submission Format:

Paste your complete answer (including code, if applicable) into the text box on the platform, following the structure shown in the Starter Code above.
