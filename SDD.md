# Table of Contents
- [1. INTRODUCTION](#introdution)
  - [1.1 Purpose](#purpose)
  - [1.2 Scope of Project](#scope-of-project)
  - [1.3 Glossary](#glossary)
  - [1.4 Overview of Document](#overview-of-document)
  - [1.5 Motivation](#motivation)
- [2. ARCHITECTURE DESIGN](#architecture-design)
  - [2.1 Design Approach](#design-approach)
    - [2.1.1 Class Diagram](#class-diagram)
    - [2.1.2 Sequence Diagram](#sequence-diagram)
    - [2.1.3 Activity Diagram](#activity-diagram)
  - [2.2 Architecture Design of Simulation](#architecture-design-of-simulation)
    - [2.2.1 Drone Movement](#drone-movement)
    - [2.2.2 Information About Detected Mine](#information-about-detected-mine)
- [3. USE CASE REALIZATIONS](#use-case-realizations)
  - [3.1 Drone Control Interface](#drone-control-interface)
  - [3.2 Mine Detection System](#mine-detection-system)
  - [3.3 Data Communication and Visualization](#data-communication-and-visualization)
  - [3.4 Drone Navigation System](#drone-navigation-system)
  - [3.5 Safety and Error Handling](#safety-and-error-handling)
- [4. ENVIRONMENT](#environment)
  - [4.1 Modelling Environment](#modelling-environment)
    - [4.1.1 Ardupilot Integration](#ardupilot-integration)
    - [4.1.2 Drone Behavior Modeling](#drone-behavior-modeling)
    - [4.1.3 Sensor Simulation](#sensor-simulation)
  - [4.2 Mine Detection Scenarios](#mine-detection-scenarios)
    - [4.1.1 Training Scenarios](#training-scenarios)
    - [4.2.2 Battlefield Scenario](#battlefield-scenario)
- [5. REFERENCES](#references)

# 1. INTRODUCTION

## 1.1 Purpose

  The purpose of this software design document is to provide details of the Landmine Detection Drone project.

  The target audience for this project is military personnel within the Turkish Armed Forces. Our drone project aims to facilitate the detection of landmines and the transfer of information such as the locations of the detected mines for soldiers in the field.

  Our goal is to enable soldiers sent to designated areas to expedite the detection of mines using our landmine detection drone. Another crucial objective is to ensure the safety and security of the soldiers during the process of landmine detection.

  The project of our mine detection drone begins with the respective pilot flying the vehicle to the area where mine scanning will take place. The pilot launches the mine detection vehicle from a secure location and maneuvers it to the specified area. Once the vehicle reaches the area, it descends to an altitude where it can effectively detect mines on the ground, maintaining a minimum flight height of 40-50 cm. The reason for flying the vehicle close to the ground is to ensure the more efficient operation of the mine detector located underneath the vehicle. Flying lower than this designated distance is prevented by proximity sensors due to flight safety concerns.

  Once the appropriate altitude is achieved, the relevant operator initiates the mine detection operation by utilizing the camera, sensors, and GPS system onboard the vehicle to scan the designated area. Besides the pilot controlling the drone via remote control, other sensors and software components within the vehicle prevent the vehicle from making contact with any obstacles within the mine detection area. This precaution ensures that even if the pilot makes an error, the drone is prevented from crashing.

  Through our research, we found two options for mine detection: using a mine sensor or a mine detector. After deliberation, we selected the mine sensor that suited our requirements. The principle of operation for the mine detector involves detecting the presence of metal by alerting when any metal entering its own magnetic field disrupts the current. However, we discovered that using a metal detector in this system could lead to erroneous readings as the drone's own current passing through the detector's magnetic field might cause misinterpretation. Hence, we opted for a metal sensor instead of a metal detector, as the sensor showed no susceptibility to these magnetic waves.

  Additionally, compared to the sensor, the mine detector had a weight disadvantage. When a mine is detected within the specified area, the rotating-wing mine detection vehicle cross-references the data received from the mine sensor to confirm the location of the mine and relays this information to the drone operator through our user interface. Depending on the current situation and conditions, the drone operator then contacts a team responsible for clearing the detected mines or navigates around these mines from a safe distance. 

## 1.2 Scope of Project

  This document contains a complete description of the Mine Detection Drone Project.

  This project involves the design and development of a drone equipped with metal detection sensors to detect mines. In the initial phase, the hardware design of the drone will be established and integrated with sensors. The control of the drone will be managed using the Arduino development environment programmed in the C++ language. This Arduino will process the drone's motors and data from the metal detection sensor to execute an algorithm that detects metals buried underground. The standard libraries of Arduino and specific libraries for the metal detection sensor may be utilized during this phase.

  In another stage, a second Arduino will be employed for controllability purposes. This Arduino will receive, process, and generate control signals based on commands transmitted from a remote controller. Again, the programming will be in the C++ language, utilizing Arduino's standard libraries.

  Additionally, for displaying the metal detection data in a user interface via a desktop application, languages such as Python or C# can be utilized. These languages can facilitate communication with Arduino and visualization of data. Libraries like PySerial or C# SerialPort can be employed to establish communication between Arduino and Python/C#.

  The advantages of C++ lie in its preference for Arduino-based projects, enabling direct hardware access in microcontroller-based projects and efficient processing capabilities. Python or C# are suitable for desktop applications and can facilitate data communication with Arduino. Arduino libraries offer functionality developed to work seamlessly with sensors and components, easing integration among project parts and reducing potential errors.

## 1.3 Glossary

Term | Definition
-- | --
KANBAN | It is a visual project management methodology that uses boards and cards to represent tasks, allowing teams to visualize, manage and optimize work progress.
GUI (Graphical User Interface) | It is a visual interface in a computer program or device with which users can interact.
GPS (Global Positioning System) | GPS is a space-based positioning system used to determine precise locations worldwide through satellite signals, enabling accurate tracking of a user's position
ARDUPILOT | An open-source autopilot platform used to test drone behaviors and interactions in a realistic simulation environment.
ARDUINO | A programmable microcontroller board. Typically used in electronic projects, it can be programmed to control various sensors, motors, and other devices.
SDD | Software Design Document.
UML DIAGRAM | It is a modelling language which is used in Software Engineering.

## 1.4 Overview of the Document

  The remaining chapters and their contents are listed below.

  Section 2 is the Architectural Design which describes the project development phase. Also, it contains class diagram of the system and architecture design of the simulation which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. Additionally, this section includes activity diagram of scenario generator.

  Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

  Section 4 is related to Environment. In this section, we have shown the sample frames of environment from the prototype and have described scenario.

## 1.5 Motivation

  As a team consisting of computer engineering, software engineering, and mechanical engineering students, we are working on a mine detection drone project. Our diverse experiences from various disciplines allow us to bring together different expertise in this project. Utilizing our respective fields, we aim to innovate in the field of drone technology by integrating metal detection sensors and aerial control mechanisms.
	
  For the software part, we plan to implement metal detection algorithms, drone navigation, and communication protocols using the Arduino development environment programmed in C++ language. Additionally, we have selected Python and C# programming languages to visualize and present the discovered data. These languages will allow us to develop desktop applications that interact with Arduino, enabling a user-friendly display of detected metal objects.

  The hardware part of the project involves configuring the drone's components and integrating metal detection sensors for data collection. By using Arduino libraries for sensor integration, we aim to enhance the accuracy and efficiency of our mine detection system.

  Our common goal is not only to achieve a successful prototype but also to document and share the learning experiences and challenges encountered throughout the project. This collaboration aims to combine software, hardware, and mechanical engineering skills, fostering a comprehensive understanding of interdisciplinary technologies.

# 2. ARCHITECTURE DESIGN

## 2.1 Design Approach

We prefer Kanban, a Scrum-like methodology, to manage our project efficiently and effectively. Kanban allows visual tracking of tasks and arranging them on a board using a drag-and-drop method. 
  
During our regular meetings held every week, we discuss the project's progress, pending tasks, the status of work, and their priorities. Using task cards on the Kanban board, we track every stage of the project step by step and easily identify completed tasks. This facilitates task monitoring, priority setting, and task allocation among team members. 

The flexibility of the Kanban methodology enables each team member to easily see their tasks and progress, thereby contributing to the overall advancement of the project. The Kanban board we review during our weekly meetings provides a clear overview of the status of tasks and the general direction of the project. This methodology aims to enhance intra-team communication while ensuring that the project progresses on time and as planned.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b63af9d0-75c3-457c-9c55-4495bda828f2" height="400">
</p>
<p align="center">
  <b>Figure 1 </b> Kanban Board for CENG and SENG
</p>

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/4e4a4c6b-6da8-4808-a5f7-0340db99640e" height="400">
</p>
<p align="center">
  <b>Figure 2 </b> Kanban Board for ME
</p>

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/4243797c-2d28-40bf-a2f2-8b24d0a5de9d">
</p>
<p align="center">
  <b>Figure 3 </b> Work Plan
</p>

### 2.1.1 Class Diagram

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/5966f086-6833-478a-8ee2-f694759d9225">
</p>
<p align="center">
  <b>Figure 4 </b> Class Diagram of Mine Detection Drone Project
</p>

### Class Diagram Explanation

**1. Sensor (abstract):**
Purpose: Represents a generic sensor with common properties and methods.
Properties:
Type: Describes the type of sensor.
Methods:
activate(): Activates the sensor.
deactivate(): Deactivates the sensor.
getReading(): Retrieves sensor readings.

**2. MineSensor (implements Sensor):**
Purpose: Specialized sensor for mine detection using a MetalSensor and DistanceSensor.
Properties:
metalSensor: Instance of MetalSensor.
Methods:
detectMine(): Detects the presence of a mine.

**3. MetalSensor:**
Purpose: Specific sensor for detecting metal objects.
Methods:
detectMetal(): Detects the presence of metal.

**4. DistanceSensor (implements Sensor):**
Purpose: Specific sensor for measuring altitude.
Methods:
getAltitude(): Retrieves the altitude.

**5. Coordinate:**
Purpose: Represents a point in three-dimensional space using coordinates.
Properties:
origin: Three-dimensional array of floats representing the origin.
x, y, z: Float values representing the coordinates along each axis.
Methods:
getOrigin(): Retrieves the origin coordinates.
setOrigin(origin: float[][][]): Sets a new origin.
getX(): Retrieves the x-coordinate.
setX(X: float): Sets a new x-coordinate.
getY(): Retrieves the y-coordinate.
setY(Y: float): Sets a new y-coordinate.
getZ(): Retrieves the z-coordinate.
setZ(Z: float): Sets a new z-coordinate.

**6. DroneOperator:**
Purpose: Represents a user in the system.
Properties:
username: DroneOperator's username.
password: DroneOperator's password (securely hashed or encrypted).
Methods:
getUsername(): Retrieves the username.
getPassword(): Retrieves the password.
setUsername(username: string): Sets a new username.
setPassword(password: string): Sets a new password.

**7. DesktopApp:**
Purpose: Represents the desktop application for interacting with the drone.
Methods:
login(): Authenticates a user.
isConnected(): Checks if the app is connected.
receiveData(): Receives data from drone.

**8. Drone:**
Purpose: Represents the drone in the system.
Properties:
location: Instance of Coordinate representing the current location.
distanceSensor: Instance of DistanceSensor.
mineSensor: Instance of MineSensor for mine detection.
controller: Instance of ArduinoController for controlling drone.
mines: Instances of mine coordinates.
Methods:
getLocation(): Retrieves the current location.
getMineDetector(): Retrieves the MineSensor.
setLocation(location: Coordinate): Sets a new location.
start(): Starts the drone.
stop(): Stops the drone.
startSensors(): Activates sensors.

**9. ArduinoController:**
Purpose: Represents the controller for drone.
Methods:
controlDrone(): Controls the drone operations.

**Relationships:**
There is only 1 Drone, which has at least 1 (its own) coordinates and n more (those of mines).
A Drone can has to have between 1 and 6 DistanceSensors.
There is only 1 DesktopApp, which can have more than 1 DroneOperators.
A MineSensor has to have only 1 MetalSensor.

### 2.1.2 Sequence Diagram

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b6930fb2-7c31-4881-ad39-684b8905f64e">
</p>
<p align="center">
  <b>Figure 5 </b> Sequence Diagram of Mine Detection Drone Project
</p>

The pilot will start and take off the drone. It will be moved towards the target area. If there is any mines in the target area, the drone will detect with its mine sensor. Also, if the drone detects any mines, mine sensor will start beeping and notify the pilot. At the same time, arduino will send the locations of the detected mines to the drone operator via the desktop application. When the scanning process is done, the pilot will land the drone and turn it. 

## 2.2	Architecture Design of Simulation

### 2.2.1  Drone Movement

**Summary:** The drone sent to the designated mine area is controlled by the pilot via remote control throughout the mine scanning period. During this process, the pilot is responsible for the takeoff, navigation, and landing actions.

**Actor:** Pilot

**Precondition:** Pilot must move the drone into the designated mine area.

**Basic Sequence:**
1.	Pilot must start the drone.
2.	Pilot must take off the drone from the safe area by using controller.
3.	The pilot moves the drone from a safe zone towards the designated mine area.
4.	The pilot scans in the designated mine area for approximately 12-15 minutes.
5.	Throughout the scan, the drone flies at a minimum altitude of 40cm above the ground.
6.	After completing the scan in the area, the pilot brings the drone back to the safe zone.
7.	The pilot safely lands the drone on the surface.
8.	The operation of the drone is turned off after landing.
