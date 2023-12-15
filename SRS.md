# Table of Contents
- [1. INTRODUCTION](#introdution)
  - [1.1 Purpose](#purpose)
  - [1.2 Scope of Project](#scope-of-project)
  - [1.3 Glossary](#glossary)
  - [1.4 Definitions, Acronyms, and Abbreviations](#definitions-acronyms-and-abbreviations)
  - [1.5 References](#references)
  - [1.6 Overview of the Document](#overview-of-the-document)
- [2. OVERALL DESCRIPTION](#overall-description)
  - [2.1 Product Perspective](#product-perspective)
    - [2.1.1. Development Methodology](#development-methodology)
  - [2.2 User Characteristics](#user-characteristics)
    - [2.2.1. Pilot](#pilot)
    - [2.2.2. Drone Operator](#drone-operator)
  - [2.3 General Constraints, Assumptions, and Dependencies](#general-constraints-assumptions-and-dependencies)
    - [2.3.1. Constraints](#constraints)
    - [2.3.2. Assumptions](#assumptions)
    - [2.3.3. Dependencies](#dependencies)
- [3. REQUIREMENTS SPECIFICATION](#requirements-specification)
  - [3.1 External Interface Requirements](#external-interface-requirements)
    - [3.1.1. User Interfaces](#user-interfaces)
    - [3.1.2. Hardware Interfaces](#hardware-interfaces)
    - [3.1.3. Software Interfaces](#software-interfaces)
    - [3.1.4. Communications Interfaces](#communications-interfaces)
  - [3.2 Functional Requirements](#functional-requirements)
    - [3.2.1. Profile Management Use Case](#profile-management-use-case)
    - [3.2.2. Options Menu Use Case for Setting](#options-menu-use-case-for-setting)
  - [3.3 Performance Requirement](#performance-requirement)
  - [3.4 Software System Attributes](#software-system-attributes)
    - [3.4.1. Portability](#portability)
    - [3.4.2. Performance](#performance)
    - [3.4.3. Usability](#usability)
    - [3.4.4. Adaptability](#adaptability)
    - [3.4.5. Scalability](#scalability)
  - [3.5 Safety Requirement](#safety-requirement)
- [4. References](#references)

# 1. INTRODUCTION

## 1.1 Purpose
This Software Requirements Document (SRS) defines the software requirements of the Mine detection project, focusing on the design and functionality of the drone used for safe mine detection. This project aims to safely detect mines using a drone controlled by the pilot and convey information about the detected mines to the drone operator. The project's purposes include: 

* Accurately processing and presenting mine detection data to drone operators. 
* Ensuring control and management of the drone used for mine detection. 
* Supporting the operator in controlling the drone safely.

## 1.2 Scope of Project
In military operations, mines have been used for various purposes such as slowing down operations, causing material damage to enemy forces, and inflicting casualties. However, due to the lack of a mine detector that provides definite results and the slow and hazardous nature of ground-based scans, the significance of using drones for mine detection has emerged. This study aims to design a modular mine detector compatible with rotary-wing unmanned drones.

Mine detection drone operations will facilitate operations in areas inaccessible to ground forces or where land transportation is difficult, thereby enhancing reliability. This method differs from mine detectors integrated into unmanned ground vehicles; whereas ground vehicles carry the risk of setting off mines, drones conducting scans can avoid this risk, thereby enhancing the secrecy and safety of operations.

In this study, mechanical, software, and computer engineers will collaborate to design a low-cost, high-quality rotary-wing drone suitable for military use. The goal is to rectify the accuracy deficiencies in current mine detection methods and eliminate the security risks associated with ground-based scans. Initially, calculations necessary for the drone to perform various maneuvers like balancing and flying will be executed and then translated into software. Subsequently, the mine detection drone will be lifted from a safe area using remote control and directed to the designated zone to commence mine search operations. This flight will last approximately 12-15 minutes. In addition, depending on the quality of the controller and the drone, the achievable flight time and distance will either increase or decrease. As the quality decreases, the duration and distance decrease, and as it increases, the duration and distance will increase as well. An interface allowing drone operators to operate the drone will be developed, facilitating interaction between the drone and the drone operator.

The drone will fly in a controlled manner within a specified distance which is at least 40 centimeters above the ground, maintaining the necessary proximity for mine detection without compromising the vehicle's safety. Since the pilot cannot ascertain ground contact while operating the vehicle, sensor software is planned for this control. The drone will communicate the detected mine locations to the drone operator with the assistance of the mine detector, utilizing software for this communication.


## 1.3 Glossary
Term | Definition
-- | --
Data Processing | The collection,   manipulation, analysis, and interpretation of information gathered by sensors and detection tools installed on the drone, aimed at identifying and presenting mine detection data accurately.
Real-time Monitoring | Continuous,   live monitoring and observation of the aerial vehicle's status, sensor data,   and mine detection information during its operation.
Delay | To postpone or put off an action or event to a later time; to make something happen at a time later than originally planned or expected.
Compatible | Able to exist or perform in harmonious or agreeable combination;   capable of existing or working together without conflict.
Jeopardizing | Placing something or someone into a situation where there is a risk of loss, harm, or danger; putting at risk or endangering.
Rotary-wing | An aircraft capable of lift and propulsion through horizontally spinning wings, known as rotors; typically used to refer to helicopters and other rotorcraft that utilize rotating wings for lift and propulsion.
Instantaneous | Occurring or done in an instant; happening or done immediately or instantly without any noticeable delay.
Cohesive | Unified, forming a whole; characterized by or causing cohesion, the act or state of sticking together firmly and forming a united whole.
Collision | The action of two or more objects hitting each other with force; an instance of conflict or opposition between ideas, interests, or people.
Seamless | Smoothly continuous or flowing; having no interruptions, gaps, or irregularities; without seams or obvious transitions between parts.
Proximity | Nearness in space, time, or relationship; the state of being close to something or someone in distance or time.

## 1.4 Definitions, Acronyms, and Abbreviations
* SRS: Software Requirements Specification 
* ESP: Electronic Stability Program 
* IEEE: Institute of Engineers and Everyone Else 
* GPS: Global Positioning System

## 1.5 References
1.	"IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1998, vol., no., pp.1-26, 10 Feb. 1998, doi: 10.1109/IEEESTD.1998.119205.
2.	Perforce “ How to Write a Software Requirements Specification (SRS Document) “, December 16, 2021.

## 1.6 Overview of the Document
This document is organized into several sections detailing the software requirements for the Mine Detection Drone Project. It includes the project's scope, objectives, functional and non-functional requirements, constraints, and system architecture, among others. Each section provides essential information crucial to the development and successful implementation of the software for the aerial vehicle. 
# 2. Overall Description

## 2.1 Product Perspective
Our project of a mine detection aerial vehicle is developed to ensure human safety and detect mines. Initially, the aim is to plan the necessary calculations for the flight capability of the aerial vehicle and software processes ensuring its maneuverability. Subsequently, the intention is to remotely lift the aerial vehicle from a secure area and transport it to the designated zone to commence the mine scanning process. For these procedures, the user interface design will be executed using appropriate interface design software.

While flying over the designated area, the aerial vehicle will maintain a specific distance which is at least 40 centimeters above the ground, close enough to detect mines yet ensuring safety without causing harm to the drone. As the pilot might not be able to gauge the proximity between the drone and the ground, we plan to utilize sensor software to oversee this process. The aerial vehicle will communicate with the mine detector via software to relay the positions of detected mines to the drone operator.

Throughout history, mines have been employed in wars for various purposes like slowing down operations, inflicting material damage, and causing human casualties. However, the absence of a definitive mine detection device and the slow and hazardous nature of ground-based scans emphasize the significance of aerial scanning in this domain. During this era of evolving rotary-wing unmanned aerial vehicle projects, it is anticipated that mine detectors could be integrated into these aerial vehicles.

The objectives of this project encompass the stable flight capability of the rotary-wing aerial vehicle, its resilience against adverse weather conditions, the harmonious functioning of the mine detector with the aerial vehicle, processing acquired data for transfer to a GPS module, and initiating mapping operations. The mine detection application via the aerial vehicle will record the positions of detected mines within the designated area and transmit this information to the control center, enabling communication with relevant units.


### 2.1.1. Development Methodology
We prefer Kanban, a Scrum-like methodology, to manage our project efficiently and effectively. Kanban allows visual tracking of tasks and arranging them on a board using a drag-and-drop method. 
  
During our regular meetings held every week, we discuss the project's progress, pending tasks, the status of work, and their priorities. Using task cards on the Kanban board, we track every stage of the project step by step and easily identify completed tasks. This facilitates task monitoring, priority setting, and task allocation among team members. 

The flexibility of the Kanban methodology enables each team member to easily see their tasks and progress, thereby contributing to the overall advancement of the project. The Kanban board we review during our weekly meetings provides a clear overview of the status of tasks and the general direction of the project. This methodology aims to enhance intra-team communication while ensuring that the project progresses on time and as planned.

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/b63af9d0-75c3-457c-9c55-4495bda828f2" height="400">
</p>
<p align="center">
  <b>Figure 1 :</b> Kanban Board for CENG and SENG
</p>


<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/4e4a4c6b-6da8-4808-a5f7-0340db99640e" height="400">
</p>
<p align="center">
  <b>Figure 2 :</b> Kanban Board for ME
</p>




## 2.2 User Characteristics

### 2.2.1 Pilot
        2.2.1.1. The Pilot must be an employee of the Turkish Armed Forces.
        2.2.1.2. The Pilot must be able to read and understand the Turkish language as the simulation language is Turkish.
        2.2.1.3. The pilot must possess knowledge of first-aid and medical intervention techniques.
### 2.2.2 Drone Operator
        2.2.2.1. Drone Operator must be an employee of the Turkish Armed Forces.
        2.2.2.2. The Drone Operator must be able to read and understand the Turkish language as the simulation language is Turkish.
        2.2.2.3. Drone Operator must be knowledgeable about computer usage.
        2.2.2.4. Drone Operator must possess knowledge of first-aid and medical intervention techniques.


## 2.3 General Constraints, Assumptions, and Dependencies

### 2.3.1. Constraints

* Compliance with aviation regulations, as outlined by relevant authorities, must be strictly adhered to.
* Any legal constraints regarding the use of drones and mine detection technologies must be considered and followed.

### 2.3.2. Assumptions

* It is assumed that pilots have a basic understanding of drone operation and control. The person operating the drone should possess a license and certification to fly the drone.
* The system assumes a stable and interference-free operating environment for optimal drone performance.
* It is assumed that the data provided by mine detection sensors is accurate.
* Drone operators are expected to trust the accuracy of mine location information provided by the system.

### 2.3.3 Dependencies

* The system is dependent on the availability and proper functioning of hardware components, including Arduino, ESP8266, mine sensors, and ultrasonic sensors.
* The communication between the drone and the user interface is dependent on stable and reliable communication interfaces.
* The system depends on accurate and timely data from mine detection sensors for effective mine identification.


# 3. REQUIREMENTS SPECIFICATION

## 3.1 External Interface Requirements

### 3.1.1. User Interfaces
The user interface will be worked on Windows.
### 3.1.2. Hardware Interfaces
In the hardware part of the project, Arduino and ESP8266 must be used. In addition, a mine sensor is required for mine detection and an ultrasonic sensor is required to adjust the height from the ground.
### 3.1.3. Software Interfaces
It is considered to use C or Python for the Arduino software used in the drone software.
### 3.1.4. Communications Interfaces
The first interface will be between the mine sensor on the drone and the Arduino. This will serve as a communication interface enabling the transmission and processing of data collected from the sensor to the Arduino.
 
The second interface will be established for transmitting data from the Arduino to your desktop application wirelessly. This interface will facilitate the transfer of data from the Arduino to the desktop application. 

## 3.2 Functional Requirements
3.2.1.	Controlling and Flying the Drone Use Case

 
Use Case:
 
* Start the Drone
* Drone Takeoff
* At Least 40 cm Height
* Drone Guidance
* Control the Speed of Drone
* Mine Detection with sensor
* Sensor Beeping
* Send the Location of the mines
* Stop the Drone

Diagram: 

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/641bdefa-5ce8-442f-8fb2-0afe37581daf" height="400">
</p>
<p align="center">
  <b>Figure 3 :</b> Controlling and Flying the Drone Use Case
</p>



Brief Description:

Figure 3 shows the controlling and flying scenario diagram between the pilot, drone, and drone operator. The pilot can execute the Start of the drone, drone takeoff, control the drone after takeoff, control the speed of the drone, and stop the drone functions to use and control the drone. The drone can perform the functions of mine detection with a mine detection sensor and send the locations of the mines to the drone operator.

Initial Step-by-Step Description:

1.	The pilot must start the drone.
2.	The drone takeoff should be initiated by the pilot.
    * The drone needs to reach at least an altitude of 40 cm above the ground.
    * This operation is controlled by distance sensors.
3.	The drone is navigated within the designated area by the pilot.
    * The pilot moves the drone such as right, left, up and down using the controller.
    * During the movement, the pilot will ensure that the drone remains at a distance of more than 40 cm above the surface.
4.	During the flight, the pilot can adjust the speed of the drone.
    * The speed control will be adjusted using a button on the controller.
5.	Mines are detected using the mine detection sensor mounted on the drone.
6.	When a mine is detected, the sensor sounds off.
    * If the drone is at a distance where the sensor's sound cannot be heard, the drone operator will still be able to view the locations of the detected mines through our application on their computer.
7.	When a mine is detected, the locations of the detected mines are sent to the drone operator.
    * The received locations are displayed on the interface designed for the drone operator.
8.	When all operations are completed and the desired area has been scanned, the pilot must ensure a safe landing for the drone.



 
3.2.2.	Mine Sensor System Use Case 


Use Case:

* Detect the mine
* Beeping after detecting the mine
* Send data about detected mines


Diagram:

<p align="center">
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/assets/148012551/a872e01a-ef7a-4aa3-8535-d1d2de0eebbc" height="400">
</p>
<p align="center">
  <b>Figure 4 :</b> Mine Sensor System Use Case
</p>



Brief Description:

Figure 4 shows the mine sensor system scenario diagram between the sensor, Arduino, pilot and drone operator. The sensor can detect the mine and beep after detecting the mine functions. On the other hand, Arduino executes the send data about detected mines functions and transfers it to the drone operator. The drone operator going to see the locations of the detected mines by the desktop application on his/her computer. 

Initial Step-By-Step Description:

1.	The drone conducts mine detection by using the mine detection sensor.
2.	If mines are detected by the sensor during the area scan, the sensor starts beeping.
    * Even if the drone is at a distance where the pilot cannot hear the beeping of the mine sensor, the operator will still be able to view information regarding the detected mines through the desktop application.
3.	After mine detection, information regarding the presence of mines is sent to the Arduino used in the drone software.
4.	Arduino sends data related to the detected mines to the drone operator.
    * Location of the detected mine


## 3.3 Performance Requirement
This section outlines the performance criteria that the Mine Detection Drone Project must meet to ensure efficient and effective operation. Performance requirements address the responsiveness, reliability, and scalability of the system.

Mine Detection Response Time:
The system should achieve real-time mine detection, providing instantaneous feedback to the drone operator upon the identification of a potential mine.

Data Processing Throughput:
The system must efficiently process and analyze data from sensors and detection tools to ensure accurate mine detection.

Mine Detection Accuracy:
The mine detection system must exhibit a high level of accuracy in identifying and locating mines within the designated area.

User Interface Responsiveness [1]: 
The user interface should respond promptly to drone operator inputs, providing a seamless experience for controlling and monitoring the drone.

Communication with the Control Center:
The communication link between the drone and the control center must be reliable to ensure continuous monitoring and coordination.

These performance requirements collectively contribute to the successful implementation of the Mine Detection Drone Project, ensuring that the system operates with high efficiency, reliability, and accuracy in diverse operational scenarios.


## 3.4 Software System Attributes

### 3.4.1. Portability

Remote Operation Capability: Allowing authorized pilots to operate the drone from diverse locations. 

Sensor Compatibility: Ensure that the system can integrate seamlessly with different sensors and detection tools for mine identification. Define standard communication protocols for sensors to guarantee compatibility with the mine detection software.


### 3.4.2. Performance
* If the mine detection sensor has not detected a mine, the sensor should not beep.
* The drone should not allow the distance between it and the ground to be less than 40 cm.
* When the drone detects a mine, it must transmit the location of the mine accurately and quickly.
* Drone flight should be stable and controlled.
* There should be no delay in communication between the controller and the drone.
* The drone must respond fully to the pilot's commands.
* The landing and take-off of the drone should be smooth.
* The mines in the region must be completely identified.


### 3.4.3. Usability
Intuitive User Interface: A user interface that is intuitive and user-friendly, ensuring that operators can easily navigate and understand the controls without extensive training [2]. 

Clear Feedback and Alerts: Provide clear and immediate feedback to drone operators about the status of the drone, mine detection results, and any potential issues. Implement alert mechanisms for critical situations [4]. 

Consistent Terminology: Consistency in the use of terminology across the user interface to avoid confusion and ensure a cohesive user experience.

Error Handling: Effective error-handling mechanisms that provide clear information about errors, suggest resolutions, and guide users in resolving issues during operation.


### 3.4.4. Adaptability
Policy and Regulation Compliance: Build adaptability into the system to accommodate changes in policies, regulations, or standards related to mine detection and drone operations, ensuring ongoing compliance.
### 3.4.5. Scalability
Since only one participant uses the system at a time, there is no scalability requirement.
## 3.5 Safety Requirement

Collision Avoidance [3]: 
Implement collision avoidance systems to prevent the drone from colliding with obstacles, terrain, or other aircraft during operation.

Safe Landing: 
Ensuring the drone lands safely by implementing the automatic safe landing feature that is triggered by low battery levels, loss of communication, or other critical issues.

Compliance with Aviation Regulations [5]: 
Ensure the system complies with aviation regulations and standards, adhering to safety guidelines set by relevant authorities.

Regular Maintenance Checks [6]: 
Enforce a routine maintenance schedule for the drone, ensuring that all components are in optimal condition and reducing the likelihood of technical failures [7]. 
These safety requirements are essential for mitigating risks associated with drone operations, safeguarding both the system and those in proximity to its activities.


# 4. REFERENCES
* [1] Jesse James Garrett’s The Elements of User Experience: User-Centered Design for the Web and Beyond (2nd Edition)
* [2] Microsoft. Microsoft Health Common User Interface design guidance. 2012
* [3] 6 Drones with Obstacle Avoidance [Comparison Table], DRONESGLOBE, (Online)
* [4] User Interface Design Basics, usability.gov (Online)
* [5] Drone Laws in Turkey, uavcoach.com (Online)
* [6] Expert-Approved Drone Maintenance And Storage Tips, flyver.co (Online)
* [7] Drone Maintenance Checklist, DJI Guides
