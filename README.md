# ROS 2 Jazzy – Python Publisher & Subscriber

This repository demonstrates a **basic ROS 2 publisher–subscriber communication**
implemented in **Python (`rclpy`)** using **ROS 2 Jazzy** on **Ubuntu 24.04 LTS**.

The project illustrates the core ROS 2 concept of **inter-node communication via topics**
and serves as a foundation for robotics applications involving sensors, actuators,
and distributed robotic systems.

---

## 📌 Overview

- **Publisher node (`talker`)**
  - Publishes string messages on the `chatter` topic
- **Subscriber node (`listener`)**
  - Subscribes to the `chatter` topic and logs received messages
- **Message type**
  - `std_msgs/String`

---

## 📁 Package Structure


