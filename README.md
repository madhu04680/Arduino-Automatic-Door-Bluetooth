# Automatic Door Control System (Arduino)

## Overview

This project is an **Arduino-based Automatic Door System** that works in two modes:

* **Automatic Mode** using an IR sensor
* **Manual Mode** using Bluetooth (HC-05)

A servo motor is used to open/close the door, and a relay module controls a light.

---
##  Features

* Dual mode control (Automatic + Manual)
* Bluetooth wireless operation
* Real-time response
* Low-cost and simple design

---

##  Components

Arduino Uno, IR Sensor, Servo Motor, Relay Module, HC-05 Bluetooth, Jumper Wires

---

##  Connections

* IR Sensor → D8
* Relay → D7
* Servo → D9
* Bluetooth → D10 (RX), D11 (TX)

---

##  Working

* **Auto Mode:** Door opens when object is detected
* **Manual Mode:** Controlled via Bluetooth commands

###  Commands

* A → Automatic Mode
* M → Manual Mode
* 1 → Open Door
* 0 → Close Door

---



## Future Scope

* IoT (WiFi) control
* RFID / Face recognition

---

## 🧑‍💻 Author

Madhu (B.Tech ECE)
