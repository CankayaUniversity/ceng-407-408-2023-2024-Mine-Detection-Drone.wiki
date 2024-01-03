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

<p>&nbsp;&nbsp;&nbsp;The purpose of this software design document is to provide details of the Landmine Detection Drone project. </p>

<p>&nbsp;&nbsp;&nbsp; The target audience for this project is military personnel within the Turkish Armed Forces. Our drone project aims to facilitate the detection of landmines and the transfer of information such as the locations of the detected mines for soldiers in the field. </p> 

<p>&nbsp;&nbsp;&nbsp; Our goal is to enable soldiers sent to designated areas to expedite the detection of mines using our landmine detection drone. Another crucial objective is to ensure the safety and security of the soldiers during the process of landmine detection. </p>

<p>&nbsp;&nbsp;&nbsp; The project of our mine detection drone begins with the respective pilot flying the vehicle to the area where mine scanning will take place. The pilot launches the mine detection vehicle from a secure location and maneuvers it to the specified area. Once the vehicle reaches the area, it descends to an altitude where it can effectively detect mines on the ground, maintaining a minimum flight height of 40-50 cm. The reason for flying the vehicle close to the ground is to ensure the more efficient operation of the mine detector located underneath the vehicle. Flying lower than this designated distance is prevented by proximity sensors due to flight safety concerns. </p>

<p>&nbsp;&nbsp;&nbsp; Once the appropriate altitude is achieved, the relevant operator initiates the mine detection operation by utilizing the camera, sensors, and GPS system onboard the vehicle to scan the designated area. Besides the pilot controlling the drone via remote control, other sensors and software components within the vehicle prevent the vehicle from making contact with any obstacles within the mine detection area. This precaution ensures that even if the pilot makes an error, the drone is prevented from crashing. </p>

<p>&nbsp;&nbsp;&nbsp; Through our research, we found two options for mine detection: using a mine sensor or a mine detector. After deliberation, we selected the mine sensor that suited our requirements. The principle of operation for the mine detector involves detecting the presence of metal by alerting when any metal entering its own magnetic field disrupts the current. However, we discovered that using a metal detector in this system could lead to erroneous readings as the drone's own current passing through the detector's magnetic field might cause misinterpretation. Hence, we opted for a metal sensor instead of a metal detector, as the sensor showed no susceptibility to these magnetic waves. </p>

<p>&nbsp;&nbsp;&nbsp; Additionally, compared to the sensor, the mine detector had a weight disadvantage. When a mine is detected within the specified area, the rotating-wing mine detection vehicle cross-references the data received from the mine sensor to confirm the location of the mine and relays this information to the drone operator through our user interface. Depending on the current situation and conditions, the drone operator then contacts a team responsible for clearing the detected mines or navigates around these mines from a safe distance. </p>

## 1.2 Scope of Project

<p>&nbsp;&nbsp;&nbsp; This document contains a complete description of the Mine Detection Drone Project. </p>

<p>&nbsp;&nbsp;&nbsp; This project involves the design and development of a drone equipped with metal detection sensors to detect mines. In the initial phase, the hardware design of the drone will be established and integrated with sensors. The control of the drone will be managed using the Arduino development environment programmed in the C++ language. This Arduino will process the drone's motors and data from the metal detection sensor to execute an algorithm that detects metals buried underground. The standard libraries of Arduino and specific libraries for the metal detection sensor may be utilized during this phase. </p>

<p>&nbsp;&nbsp;&nbsp; In another stage, a second Arduino will be employed for controllability purposes. This Arduino will receive, process, and generate control signals based on commands transmitted from a remote controller. Again, the programming will be in the C++ language, utilizing Arduino's standard libraries. </p>

<p>&nbsp;&nbsp;&nbsp; Additionally, for displaying the metal detection data in a user interface via a desktop application, languages such as Python or C# can be utilized. These languages can facilitate communication with Arduino and visualization of data. Libraries like PySerial or C# SerialPort can be employed to establish communication between Arduino and Python/C#. </p>

<p>&nbsp;&nbsp;&nbsp; The advantages of C++ lie in its preference for Arduino-based projects, enabling direct hardware access in microcontroller-based projects and efficient processing capabilities. Python or C# are suitable for desktop applications and can facilitate data communication with Arduino. Arduino libraries offer functionality developed to work seamlessly with sensors and components, easing integration among project parts and reducing potential errors. </p>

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

<p>&nbsp;&nbsp;&nbsp; The remaining chapters and their contents are listed below. </p>

<p>&nbsp;&nbsp;&nbsp; Section 2 is the Architectural Design which describes the project development phase. Also, it contains class diagram of the system and architecture design of the simulation which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. Additionally, this section includes activity diagram of scenario generator. </p>

<p>&nbsp;&nbsp;&nbsp; Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained. </p>

<p>&nbsp;&nbsp;&nbsp; Section 4 is related to Environment. In this section, we have shown the sample frames of environment from the prototype and have described scenario. </p>

## 1.5 Motivation

<p>&nbsp;&nbsp;&nbsp; As a team consisting of computer engineering, software engineering, and mechanical engineering students, we are working on a mine detection drone project. Our diverse experiences from various disciplines allow us to bring together different expertise in this project. Utilizing our respective fields, we aim to innovate in the field of drone technology by integrating metal detection sensors and aerial control mechanisms. </p>
	
<p>&nbsp;&nbsp;&nbsp; For the software part, we plan to implement metal detection algorithms, drone navigation, and communication protocols using the Arduino development environment programmed in C++ language. Additionally, we have selected Python and C# programming languages to visualize and present the discovered data. These languages will allow us to develop desktop applications that interact with Arduino, enabling a user-friendly display of detected metal objects. </p>

<p>&nbsp;&nbsp;&nbsp; The hardware part of the project involves configuring the drone's components and integrating metal detection sensors for data collection. By using Arduino libraries for sensor integration, we aim to enhance the accuracy and efficiency of our mine detection system. </p>

<p>&nbsp;&nbsp;&nbsp; Our common goal is not only to achieve a successful prototype but also to document and share the learning experiences and challenges encountered throughout the project. This collaboration aims to combine software, hardware, and mechanical engineering skills, fostering a comprehensive understanding of interdisciplinary technologies. </p> 

# 2. ARCHITECTURE DESIGN

## 2.1 Design Approach

<p>&nbsp;&nbsp;&nbsp; We prefer Kanban, a Scrum-like methodology, to manage our project efficiently and effectively. Kanban allows visual tracking of tasks and arranging them on a board using a drag-and-drop method. </p>
  
<p>&nbsp;&nbsp;&nbsp; During our regular meetings held every week, we discuss the project's progress, pending tasks, the status of work, and their priorities. Using task cards on the Kanban board, we track every stage of the project step by step and easily identify completed tasks. This facilitates task monitoring, priority setting, and task allocation among team members. </p>

<p>&nbsp;&nbsp;&nbsp; The flexibility of the Kanban methodology enables each team member to easily see their tasks and progress, thereby contributing to the overall advancement of the project. The Kanban board we review during our weekly meetings provides a clear overview of the status of tasks and the general direction of the project. This methodology aims to enhance intra-team communication while ensuring that the project progresses on time and as planned. </p>
<br> <br>
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b63af9d0-75c3-457c-9c55-4495bda828f2" height="400">
</p>
<p align="center">
  <b>Figure 1 </b> Kanban Board for CENG and SENG
</p>
<br> <br>
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/4e4a4c6b-6da8-4808-a5f7-0340db99640e" height="400">
</p>
<p align="center">
  <b>Figure 2 </b> Kanban Board for ME
</p>
<br> <br>
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/4243797c-2d28-40bf-a2f2-8b24d0a5de9d">
</p>
<p align="center">
  <b>Figure 3 </b> Work Plan
</p>
<br> <br> 

### 2.1.1 Class Diagram

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/5966f086-6833-478a-8ee2-f694759d9225">
</p>
<p align="center">
  <b>Figure 4 </b> Class Diagram of Mine Detection Drone Project
</p>
<br> <br>

### Class Diagram Explanation

**1. Sensor (abstract)**

Purpose: Represents a generic sensor with common properties and methods.

Properties: <br>
- type: Describes the type of sensor.

Methods: <br>
- activate(): Activates the sensor. <br>
- deactivate(): Deactivate the sensor. <br>
- getReading(): Retrieves sensor readings. 


<br> **2. MineSensor (implements Sensor)**

Purpose: Specialized sensor for mine detection using a MetalSensor and DistanceSensor.

Properties: <br>
- metalSensor: Instance of MetalSensor.

Methods: <br>
- detectMine(): Detects the presence of a mine.

<br> **3. MetalSensor**

Purpose: Specific sensor for detecting metal objects.

Methods:<br>
- detectMetal(): Detects the presence of metal.

<br> **4. DistanceSensor (implements Sensor)**

Purpose: Specific sensor for measuring altitude.

Methods: <br>
- getAltitude(): Retrieves the altitude.

<br> **5. Coordinate**

Purpose: Represents a point in three-dimensional space using coordinates.

Properties: <br>
- origin: Three-dimensional array of floats representing the origin. <br>
- x, y, z: Float values representing the coordinates along each axis. 

Methods: <br>
- getOrigin(): Retrieves the origin coordinates. <br>
- setOrigin(origin: float[][][]): Sets a new origin. <br>
- getX(): Retrieves the x-coordinate. <br>
- setX(X: float): Sets a new x-coordinate. <br>
- getY(): Retrieves the y-coordinate. <br> 
- setY(Y: float): Sets a new y-coordinate. <br>
- getZ(): Retrieves the z-coordinate. <br>
- setZ(Z: float): Sets a new z-coordinate.

<br> **6. DroneOperator**

Purpose: Represents a user in the system.

Properties: <br>
- username: DroneOperator's username. <br> 
- password: DroneOperator's password (securely hashed or encrypted). 

Methods: <br>
- getUsername(): Retrieves the username. <br>
- getPassword(): Retrieves the password. <br>
- setUsername(username: string): Sets a new username. <br>
- setPassword(password: string): Sets a new password.

<br> **7. DesktopApp**

Purpose: Represents the desktop application for interacting with the drone.

Methods: <br>
- login(): Authenticates a user. <br>
- isConnected(): Checks if the app is connected. <br>
- receiveData(): Receives data from drone.

<br> **8. Drone**

Purpose: Represents the drone in the system.

Properties: <br>
- location: Instance of Coordinate representing the current location. <br>
- distanceSensor: Instance of DistanceSensor. <br>
- mineSensor: Instance of MineSensor for mine detection. <br>
- controller: Instance of ArduinoController for controlling drone. <br>
- mines: Instances of mine coordinates.

Methods: <br>
- getLocation(): Retrieves the current location. <br>
- getMineDetector(): Retrieves the MineSensor. <br>
- setLocation(location: Coordinate): Sets a new location. <br>
- start(): Starts the drone. <br>
- stop(): Stops the drone. <br>
- startSensors(): Activates sensors. 

<br> **9. ArduinoController**

Purpose: Represents the controller for drone.

Methods: <br>
- controlDrone(): Controls the drone operations.

<br> **Relationships**

There is only 1 Drone, which has at least 1 (its own) coordinates and n more (those of mines). <br>
A Drone can has to have between 1 and 6 DistanceSensors. <br>
There is only 1 DesktopApp, which can have more than 1 DroneOperators. <br>
A MineSensor has to have only 1 MetalSensor.

### 2.1.2 Sequence Diagram

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b6930fb2-7c31-4881-ad39-684b8905f64e">
</p>
<p align="center">
  <b>Figure 5 </b> Sequence Diagram of Mine Detection Drone Project
</p>
<br> <br>
<p>&nbsp;&nbsp;&nbsp; The pilot will start and take off the drone. It will be moved towards the target area. If there is any mines in the target area, the drone will detect with its mine sensor. Also, if the drone detects any mines, mine sensor will start beeping and notify the pilot. At the same time, arduino will send the locations of the detected mines to the drone operator via the desktop application. When the scanning process is done, the pilot will land the drone and turn it off. </p>

### 2.1.3 Activity Diagram

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b6930fb2-7c31-4881-ad39-684b8905f64e">
</p>
<p align="center">
  <b>Figure 6 </b> Activity Diagram of Mine Detection Drone Project
</p>
<br> <br>
<p>&nbsp;&nbsp;&nbsp; Figure 6 shows the activity diagram of the mine detection drone. The pilot operates the drone. It takes off. It then moves the drone to the desired mined area. The drone collects data via sensors while moving. The data is processed and analyzed. If a mine is detected, the sensor starts to beep and information about the location of the mine is sent. If no mine is detected, data continues to be collected. If the entire desired area is searched, the drone is moved to the safe area. If not, it continues collecting data until all of the designated area has been checked. Drone landing is performed and the drone is turned off. </p>

## 2.2	Architecture Design of Simulation

### 2.2.1  Drone Movement

**Summary:** The drone sent to the designated mine area is controlled by the pilot via remote control throughout the mine scanning period. During this process, the pilot is responsible for the takeoff, navigation, and landing actions.

**Actor:** Pilot

**Precondition:** Pilot must move the drone into the designated mine area.

**Basic Sequence:**
1.	The pilot must start the drone.
2.	Pilot must take off the drone from the safe area by using controller.
3.	The pilot moves the drone from a safe zone towards the designated mine area.
4.	The pilot scans in the designated mine area for approximately 12-15 minutes.
5.	Throughout the scan, the drone flies at a minimum altitude of 40cm above the ground.
6.	After completing the scan in the area, the pilot brings the drone back to the safe zone.
7.	The pilot safely lands the drone on the surface.
8.	The operation of the drone is turned off after landing.

**Exception:** The connection with the drone can be lost. The pilot may lose control.

**Post Conditions:** None

**Priority:** High

### 2.2.2 Information About Detected Mine

**Summary:** The drone operator accesses information related to detected mines by logging into our application with a username and password.

**Actor:** Drone Operator

**Precondition:** The drone operator logs into the application and views information regarding detected mines.

**Basic Sequence:**
1.	The drone operator opens the desktop application.
2.	The drone operator logs into the application with a username and password.
3.	S/he can provide real-time access to the locations of detected mines.
4.	When the area scan is completed, the drone operator exits the application to end the session.

**Exception:** None

**Post Conditions:** None

**Priority:** High
<br> <br>
<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/9640c9dc-e192-48bd-9412-5fc5502c78ca">
</p>
<p align="center">
  <b>Figure 7 </b> Project Components of Mine Detection Drone
</p>
<br> <br>

# 3. USE CASE REALIZATIONS

## 3.1 Drone Control Interface

<p>&nbsp;&nbsp;&nbsp; This interface is responsible for the interaction between the pilot and the drone. It includes features such as drone start-up, take-off, navigation, and landing. The pilot controls these actions via a remote controller. The interface also provides real-time feedback about the drone’s status and the progress of the mine scanning operation. </p>

## 3.2 Mine Detection System

<p>&nbsp;&nbsp;&nbsp; This system manages the detection of mines in the designated area. It includes the metal sensor integrated into the drone and the algorithm that processes the sensor data to identify mines. The system also includes safety features, such as proximity sensors, to prevent the drone from flying too low and potentially crashing. </p>

## 3.3 Data Communication and Visualization

<p>&nbsp;&nbsp;&nbsp; This subsystem is responsible for transmitting the data from the drone to the operator and visualizing it in a user-friendly manner. It includes the desktop application that the operator uses to log in and view the locations of detected mines. The application provides real-time access to this information and allows the operator to manage the drone’s operation. </p>

## 3.4 Drone Navigation System

<p>&nbsp;&nbsp;&nbsp; This system is responsible for guiding the drone to the designated mine area and back to the safe zone. It includes the GPS system onboard the drone and the algorithm that uses the GPS data to navigate the drone. The system ensures that the drone maintains a minimum flight height of 40-50 cm above the ground during the mine scanning operation. </p>

## 3.5 Safety and Error Handling

<p>&nbsp;&nbsp;&nbsp; This subsystem manages potential errors and safety concerns during the drone’s operation. It includes features to handle exceptions, such as loss of connection with the drone. The system ensures that even if the pilot makes an error, the drone is prevented from crashing. </p>

# 4. ENVIRONMENT 

## 4.1 Simulation Environment

<p>&nbsp;&nbsp;&nbsp; For the Mine Detection Drone project, our simulation environment[2]  relies on the integration of Ardupilot[1], a versatile open-source autopilot platform. Ardupilot allows us to emulate and test various aspects of drone behavior and interaction with the surrounding environment. Unlike a traditional 3D modeling approach, we utilize Ardupilot's capabilities for realistic simulations, ensuring a more accurate representation of drone functionalities[4]. </p>

### 4.1.1 Ardupilot Integration

<p>&nbsp;&nbsp;&nbsp; Our simulation leverages Ardupilot to simulate drone movements, GPS-based navigation, and sensor interactions. Ardupilot provides a flexible framework for emulating real-world scenarios, enabling us to validate and refine the drone's performance in a controlled virtual environment. </p>

### 4.1.2 Drone Behavior Modeling

<p>&nbsp;&nbsp;&nbsp; In the simulation, the drone's behavior is modeled based on Ardupilot's parameters and mission planning features. This includes defining waypoints for the drone to follow, setting the altitude for mine scanning, and implementing safety protocols to prevent the drone from flying below the designated height. </p>

### 4.1.3 Sensor Simulation

<p>&nbsp;&nbsp;&nbsp; To replicate the mine detection process, we simulate the integration of metal detection sensors using Ardupilot's sensor modeling capabilities. This involves emulating the sensor's response to different ground conditions and mimicking the detection algorithm's processing of sensor data. </p>

## 4.2 Mine Detection Scenarios

<p>&nbsp;&nbsp;&nbsp; Our simulation environment comprises two primary scenarios whose names are Training and Battlefield Scenarios[3][5]. </p>

### 4.2.1 Training Scenario

<p>&nbsp;&nbsp;&nbsp; In this scenario, participants engage in a training environment where the drone is equipped with virtual metal detection sensors. The terrain includes simulated representations of potential mine locations. Participants are tasked with guiding the drone to scan the area, identify mines, and practice the operational aspects of the mine detection system. </p>

### 4.2.2 Battlefield Scenario

<p>&nbsp;&nbsp;&nbsp; The battlefield scenario replicates a real-world mine detection mission. Participants deploy the drone to a designated minefield area using Ardupilot's GPS navigation. The simulation includes virtual representations of mines, and the drone must effectively detect and relay their locations. The scenario incorporates safety features, such as maintaining a minimum flight height, to ensure realistic and secure mine detection operations. </p>

# 5. REFERENCES

* [1] ArduPilot: “ArduPilot: Open Source Autopilot” from ArduPilot official website.
* [2] Simulation Environment: “A Survey of Simulation in UAV Research” from Journal of Intelligent & Robotic Systems.
* [3] Information About Detected Mine: “Landmine detection using drone technology” from International Journal of Advanced Research in Computer Engineering & Technology (IJARCET).
* [4] ArduPilot Integration: “ArduPilot Integration with ROS/Gazebo” from ArduPilot Discussion Forum.
* [5] Mine Detection Scenarios: “Humanitarian Demining: Reality and the Challenge of Technology – The State of the Arts” from International Journal of Advanced Robotic Systems.
* [6] Use Case Realizations: “Use Case Realizations” from IBM Knowledge Center.
