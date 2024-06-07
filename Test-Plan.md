# Table of Contents
- [1. INTRODUCTION](#introdution)
  - [1.1 Overview](#overview)
  - [1.2 Scope](#scope)
  - [1.3 Terminology](#terminology)
- [2. FEATURES TO BE TESTED](#features-to-be-tested)
  - [2.1 User Interface (UI)](#user-interface)
  - [2.2 Drone Movement and Sensors](#drone-movement-and-sensors)
  - [2.3 User and Password Management](#user-and-password-management)
- [3. ITEM PASS/FAIL CRITERIA](#item-pass-or-fail-criteria)
  - [3.1 Exit Criteria](#exit-criteria)
- [4. Referances](#referances)
- [5. TEST DESIGN SPECIFICATIONS](#test-design-and-specifications)
  - [5.1 Graphical User Interface (GUI)](#graphical-user-interface)
    - [5.1.1. Subfeatures to be tested](#subfeatures-to-be-tested)
      - [5.1.1.1 UI.LOGIN](#ui-login)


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