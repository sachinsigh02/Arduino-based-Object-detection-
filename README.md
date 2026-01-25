# Arduino Based Object Radar System

## 📌 Project Overview

The **Arduino Based Object Radar System** is an embedded systems project that detects objects and measures their distance and angle using ultrasonic sensors. The system simulates a radar-like interface by rotating a sensor using a servo motor and displaying detected objects visually.

This project is widely used for learning **Arduino programming, sensors, serial communication, and basic radar principles**.

---

## 🎯 Objective

* Detect objects within a specific range
* Measure the distance of detected objects
* Display object position in a radar-style visualization
* Demonstrate real-time data acquisition using Arduino

---

## 🧠 Working Principle

The system works on the following principle:

1. A **servo motor** rotates the ultrasonic sensor from 0° to 180°.
2. At each angle, the **ultrasonic sensor** emits sound waves.
3. The waves reflect back when they hit an object.
4. The Arduino calculates the **distance** based on the time delay.
5. Distance and angle data are sent to a computer for visualization.

---

## 🧩 Components Used

* Arduino Uno / Nano
* Ultrasonic Sensor (HC-SR04)
* Servo Motor (SG90)
* Jumper Wires
* Breadboard
* USB Cable

---

## ⚙️ Project Workflow

1. Initialize Arduino, servo motor, and ultrasonic sensor
2. Rotate the servo motor step-by-step
3. Measure distance at each angle
4. Send angle and distance data via serial communication
5. Display the data as a radar scan on a screen

---

## 📊 Output Description

* Objects within the sensor range are detected
* Distance is measured in centimeters
* Object position is shown based on angle and distance

---

## 🛠️ Technologies Used

* **Hardware:** Arduino, Ultrasonic Sensor, Servo Motor
* **Software:** Arduino IDE
* **Programming Language:** Embedded C / Arduino C++

---

## 🚀 How to Run the Project

1. Connect all components as per the circuit diagram
2. Open Arduino IDE
3. Upload the Arduino sketch to the board
4. Open the Serial Monitor / Processing IDE for visualization
5. Observe radar scanning and object detection

---

## 📌 Applications

* Object detection systems
* Obstacle avoidance
* Robotics and automation
* Security and surveillance
* Educational demonstrations

---

## 🔮 Future Enhancements

* Increase detection range using advanced sensors
* Add LCD or OLED display
* Integrate wireless communication (Bluetooth/Wi-Fi)
* Use multiple sensors for higher accuracy

---

## ⚠️ Disclaimer

This project is developed for educational purposes and demonstrates a basic radar concept. It is not intended for military or critical safety applications.

---


