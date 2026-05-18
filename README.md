# ROS 2 Battery Management System (BMS)

## 📌 Overview
A foundational ROS 2 (Humble) project demonstrating inter-node communication. The system consists of a Publisher node that generates simulated battery telemetry (voltage, temperature) and a Subscriber node that processes the data to trigger diagnostic warnings if thermal thresholds are exceeded.

## 🚀 Key Technologies
- ROS 2 Python Nodes (`rclpy`)
- Standard Message Types (`std_msgs/Float32`)
- Node callbacks and Timers

## ⚙️ How to Run
```bash
cd src/
colcon build
source install/setup.bash

# Run Publisher in Terminal 1
ros2 run bms_pkg battery_node

# Run Subscriber in Terminal 2
ros2 run bms_pkg monitor_node
```
