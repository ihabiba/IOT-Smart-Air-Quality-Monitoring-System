# Smart Air Quality Monitoring System

An IoT-based environmental monitoring system designed to detect unsafe indoor air conditions and trigger automated safety responses in real time.

The system uses an **ESP32 microcontroller** connected to environmental sensors to continuously monitor **temperature, humidity, and gas concentration**. Sensor readings are processed locally and transmitted to cloud platforms using **HTTP and MQTT protocols**, enabling real-time dashboards, alerts, and automated responses.

When unsafe conditions are detected, the system automatically triggers **visual and audible alerts**, activates a **ventilation fan**, and sends **remote notifications via a Telegram bot**. Data is also logged to cloud dashboards for monitoring and analysis.

This project demonstrates how **IoT sensing, cloud communication, and data visualization** can be integrated to create a scalable environmental monitoring solution for homes, workplaces, and industrial environments.

---

## Problem Statement

Indoor air pollution, gas leaks, and poor environmental conditions pose serious health and safety risks. Many traditional monitoring systems lack:

- real-time alerts  
- remote monitoring capabilities  
- automated response mechanisms  

A low-cost IoT-based system is required to continuously monitor air quality and notify users immediately when unsafe conditions occur. :contentReference[oaicite:1]{index=1}

---

## Project Objectives

The system is designed to:

- Monitor **temperature, humidity, and gas levels in real time**
- Classify air quality into **SAFE, WARNING, or UNSAFE**
- Automatically control actuators such as **ventilation fans**
- Send alerts and visualize environmental data on **cloud dashboards** :contentReference[oaicite:2]{index=2}

---

## Key Features

- **Real-Time Environmental Monitoring**  
  Continuous sensing of temperature, humidity, and gas concentration using connected environmental sensors.

- **Air Quality Classification**  
  Threshold-based decision logic classifies conditions into:
  - SAFE
  - WARNING
  - UNSAFE

- **Automated Response System**  
  When unsafe thresholds are exceeded, the system automatically activates the **ventilation fan** and triggers alarms.

- **Multi-Channel Alerts**  
  Users receive alerts through:
  - LED and buzzer alarms
  - Telegram bot notifications
  - cloud dashboard alerts

- **Cloud Data Visualization**  
  Sensor data is transmitted to **ThingsBoard and Firebase** dashboards for real-time monitoring and historical analysis.

---

## 🔗 Project Links
* **Live Dashboard**: [Thingsboard Dashboard](https://thingsboard.cloud/dashboard/ac03abb0f935-11f0-9817-8bc7e0ad4d62?publicId=6cf08b80ff22-11f0-8287-999f1041c10d)
* **Simulation**: [Wokwi Virtual Prototype](https://wokwi.com/projects/454227171978886145)

---

## Tech Stack

**Hardware**
- ESP32 DevKit
- DHT22 temperature & humidity sensor
- Gas sensor (analog input)
- Relay-controlled ventilation fan
- LED indicators
- Active buzzer
- LCD (20×4) and OLED displays

**Software & Cloud**
- C++ (Arduino framework)
- MQTT / HTTP communication
- ThingsBoard dashboard
- Firebase realtime database
- Telegram Bot API

---

## 📁 Project Visuals

### 🏗️ System Architecture Diagram

![System Architecture Diagram](Images/SAD.png)

### 💻 Wokwi Simulation
![Wokwi Simulation](Images/Wokwi1.png)

---
## Team Members:

* **Abdulrahman  Alamodi**
* **Habiba Hassan Nur Hassan**
* **Mohanad Dalol**
---
