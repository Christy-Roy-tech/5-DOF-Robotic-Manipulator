#  5-DOF Robotic Manipulator with a custom GUI
<img width="1448" height="1086" alt="WhatsApp Image 2026-12-21 at 4 56 04 PM" src="https://github.com/user-attachments/assets/a919eca4-3641-44ba-a928-ac191ace13cf" />

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Hardware](https://img.shields.io/badge/Hardware-ESP32%20%7C%20MG995-orange)
![Protocol](https://img.shields.io/badge/Protocol-ESP--NOW-success)



## Project Overview
This repository contains the hardware designs, microcontroller firmware, and software GUI for a custom 5-Degree of Freedom (DOF) robotic manipulator arm. The system features 

A dedicated desktop GUI provides real-time system monitoring, sensor feedback visualization, and manual override controls.

## Key Features
* **5-DOF Kinematics:** Fully articulated 360-degree base and arm structure for complex spatial manipulation.
* **Custom Control Dashboard:** A dedicated Graphical User Interface (GUI) for real-time telemetry, calibration, and system diagnostics.

## Hardware Architecture & Bill of Materials

### 1. The Manipulator Arm
* **Microcontroller:** ESP32 (Receiver)
* **Servos:** MG995 360 degree modified for base. One 180 degree MG995 Servos. Three SG90 servos. 
* **Structure:** Custom 3D-printed chassis and 360-degree rotating base (designed in SolidWorks)
* **Power Supply:** Created a custom 6 V 10 A suppply using 2 3.4V 10A rechargeable LIPO cells , 2S BMS Module ,LM2596 Buck converter , PCA9685 Servo driver


## Software Architecture


### GUI Control Center
* **Framework:** [Insert your GUI framework, e.g., Python Tkinter / PyQt5]
* **Features:** Live joint angle visualization, connection status monitoring, and calibration modes.

###  Repository Structure
```text
├── 3D_Model/   
├── Control_using_PCA9685_MC/    # C++ code for the PCA9685 Motor COntroller
├── Python_GUI/           # Python scripts for the desktop interface
├── Schematics/              # Circuit diagrams and wiring guides
└── README.md                # Project documentation
```

## Prerequisites
* Arduino IDE (with ESP32 board manager installed)

* Python 3.x (for the GUI)

* Required Arduino Libraries: esp_now.h, WiFi.h, Adafruit_PWMServoDriver.h , Wire.h

## Installation & Flashing
 #1. Clone the repository:
git clone [https://github.com/christy101git/esp-now-5dof-manipulator.git](https://github.com/christy101git/esp-now-5dof-manipulator.git)


## Flashing the Arm:

 * Open the Control_using_PCA9685_MC sketch and flash it to the Arm ESP32.

## Running the GUI:

 * Navigate to the Python_GUI folder.

 * Run the control script: Graphic User Interface.py

## Challenges & Solutions

* Each servo was calibrated by checking the physical limits of each servos and changing the ticks in the code for the PWM servo driver.


# Author
 **Christy Roy**

 * Portfolio: christy-roy-tech.github.io/portfolio

 * LinkedIn: www.linkedin.com/in/christy-roy-tech
 
#  License

 This project is licensed under the MIT License - see the LICENSE file for details.
