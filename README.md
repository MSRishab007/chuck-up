# chuck-up

## Wearable Smart Cricket Bowling Action Analyzer Using ESP32-S3 and Dual IMU Sensors

### Overview

**chuck-up** is a wearable analysis system for cricket bowling action. It uses two IMU sensors (accelerometer + gyroscope), mounted on the upper arm and forearm, with an ESP32-S3 to collect synchronized motion data and transmit it wirelessly to a laptop.

At the same time, the laptop camera records the bowling action for visualization and optional pose-estimation overlays. By combining upper-arm and forearm motion, the system estimates relative elbow extension during delivery and flags deliveries that exceed a configurable threshold for review.

The platform is designed to support coaching feedback with delivery-level metrics and session summaries.

---

### Objectives

- Measure elbow flexion and extension using dual IMU sensors.
- Detect potentially illegal bowling actions based on elbow extension.
- Record and analyze bowling motion in real time.
- Generate performance statistics for every delivery.
- Provide a user-friendly dashboard for visualization and coaching feedback.

---

### Hardware

- ESP32-S3 development board
- Two IMU sensors (e.g., MPU6050 or ICM-20948)
- Laptop with webcam
- Wi-Fi or Bluetooth communication

---

### Software

- ESP-IDF or Arduino IDE (firmware)
- Python application (data ingestion + analysis)
- OpenCV and MediaPipe (optional pose visualization)
- Data visualization dashboard
- Database for storing session history

---

### Key Features

- Wireless collection of synchronized IMU data.
- Real-time elbow angle estimation.
- Automatic detection of deliveries requiring review.
- Bowling statistics including:
  - Peak arm acceleration
  - Angular velocity
  - Elbow extension angle
  - Release timing
  - Delivery consistency
  - Session summaries
- Video synchronization with sensor data for replay and analysis.
- Historical comparison of bowling sessions.

---

### Expected Outcome

This project delivers a low-cost, portable bowling analysis system that combines wearable sensing with computer vision. It helps players and coaches evaluate technique, monitor consistency, and identify deliveries that may require further biomechanical review.

> **Note:** This system is intended as a training and performance analysis tool, not a replacement for official biomechanical testing used in professional cricket.

---

### Future Enhancements

- Ball speed estimation
- Automatic bowling type classification (fast, swing, spin)
- Injury risk assessment
- Mobile application for live monitoring
- Cloud-based analytics and player performance tracking
- AI-based personalized coaching recommendations
