# Table of Contents
- [1. INTRODUCTION](#introdution)
  - [1.1 Overview](#overview)
  - [1.2 Scope](#scope)
  - [1.3 Terminology](#terminology)
- [2. FEATURES TO BE TESTED](#features-to-be-tested)
  - [2.1 User Interface (UI)](#user-interface)
  - [2.2 Drone Movement](#drone-movement)
  - [2.3 Mechanism Under The Drone and Sensors](#mechanism-under-the-drone-and-sensors)
  - [2.4 User Management](user-management)
  - [2.5 Communication](#communication)
- [3. ITEM PASS/FAIL CRITERIA](#item-pass-or-fail-criteria)
  - [3.1 Exit Criteria](#exit-criteria)
- [4. REFERENCES](#references)
- [5. TEST DESIGN SPECIFICATIONS](#test-design-and-specifications)
  - [5.1 Graphical User Interface (GUI)](#graphical-user-interface)
    - [5.1.1. Subfeatures to be tested](#subfeatures-to-be-tested)
      - [5.1.1.1 UI.LOGIN](#ui-login)
      - [5.1.1.2 UI.DISPLAY_DATA](#ui-display-data)
      - [5.1.1.3 UI.DATA_MSG](#ui-data-msg)
      - [5.1.1.4 UI.DATA_SAVE](#ui-data-save)
    - [5.1.2 Test Cases](#test-cases)
  - [5.2 Drone Movement](#drone-movement)
    - [5.2.1. Subfeatures to be tested](#subfeatures-to-be-tested)
      - [5.2.1.1 DRONE.MOVEMENT](#drone-movement)
    - [5.2.2 Test Cases](#test-cases)
  - [5.3 Mechanism Under The Drone and Sensors](#mechanism-under-the-drone-and-sensors)
    - [5.3.1. Subfeatures to be tested](#subfeatures-to-be-tested)
      - [5.3.1.1 DRONE.MS](#drone-ms)
      - [5.3.1.2 DRONE.DS](#drone-ds)
      - [5.3.1.3 SERVO.MOVEMENT](#servo-movement)
      - [5.3.1.4 BUZZER](#buzzer)
      - [5.3.1.5 REF.BUTTON](#ref-button)
      - [5.3.1.6 SERVO.BUTTON](#servo-button)
    - [5.3.2 Test Cases](#test-cases)
  - [5.4 User Management](#user-management)
    - [5.4.1. Subfeatures to be tested](#subfeatures-to-be-tested)
      - [5.4.1.1 USER.REG](#user-reg)
      - [5.4.1.2 USER.LOGIN](#user-login)
      - [5.4.1.3 USER.DATA_ACCESS](#user-data-access)
    - [5.4.2 Test Cases](#test-cases)
  - [5.5 Communication](#communication)
    - [5.5.1. Subfeatures to be tested](#subfeatures-to-be-tested)
- [6. DETAILED TEST CASES](#detailed-test-cases)
  - [6.1 UI.LOGIN.01](#ui-login-01)
  - [6.2 UI.LOGIN.02](#ui-login-02)
  - [6.3 UI.LOGIN.BTN](#ui-login-btn)
  - [6.4 UI.DISPLAY_DATA.01](#ui-display-data-01)
  - [6.5 UI.DISPLAY_DATA.02](#ui-display-data-02)
  - [6.6 UI.ERROR_MSG.01](#ui-error-msg-01)
  - [6.7 UI.DATA_SAVE.01](#ui-data-save-01)
  - [6.8 DRONE.MOVEMENT.01](#drone-movement-01)
  - [6.9 DRONE.MOVEMENT.02](#drone-movement-02)
  - [6.10 DRONE.MOVEMENT.03](#drone-movement-03)
  - [6.11 DRONE.MOVEMENT.04](#drone-movement-04)
  - [6.12 DRONE.MOVEMENT.05](#drone-movement-05)
  - [6.13 DRONE.MOVEMENT.06](#drone-movement-06)
  - [6.14 DRONE.MS.01](#drone-ms-01)
  - [6.15 DRONE.DS.01](#drone-ds-01)
  - [6.16 SERVO.MOVEMENT.01](#servo-movement-01)
  - [6.17 SERVO.MOVEMENT.02](#servo-movement-02)
  - [6.18 BUZZER.01](#buzzer-01)
  - [6.19 BUZZER.02](#buzzer-02)
  - [6.20 REF.BUTTON.01](#ref-button-01)
  - [6.21 SERVO.BUTTON.01](#servo-button-01)
  - [6.22 SERVO.BUTTON.02](#servo-button-02)
  - [6.23 SERVO.BUTTON.03](#servo-button-03)
  - [6.24 USER.REG.01](#user-reg-01)
  - [6.25 USER.LOGIN.01](#user-login-01)
  - [6.26 USER.DATA_ACCESS.01](#user-data-access-01)
  - [6.27 COM.BTW_RF.01](#com-btw-rf-01)
  - [6.28 COM.BTW_RF.02](#com-btw-rf-02)

# 1. INTRODUCTION

## 1.1 Overview
This document is prepared to test the user interface, drone movement and sensors, and user management system components of the Mine Detection Drone project.

## 1.2 Scope
This document encapsulates the test plan, test design specifications, and the cases.

## 1.3 Terminology
Acronym | Definition
-- | --
UI | User Interface (UI)
DB | Database
MS | Metal Sensor (FLC 100)
DS | Distance Sensor (Lidar)
REF | Reference button
BTW | Between
RF | NRF24L01 (communication module)
COM | Communication

# 2. FEATURES TO BE TESTED

## 2.1 User Interface (UI)
Test the functionality of user interface components such as user login, data display, and system messages.

## 2.2 Drone Movement
Test the drone’s movement (right, left, up, down, forward) and flight stable.

## 2.3 Mechanism Under The Drone and Sensors
Test the mechanism under the drone and functionality of the metal and distance sensors.

## 2.4 User Management
Test the user registration, login, and access to sensor data from the MySQL database.

## 2.5 Communication
Test the communication between the mechanism and the user interface via NRF24L01 communication module.

# 3. ITEM PASS/FAIL CRITERIA

## 3.1 Exit Criteria

* 100% of the test cases are executed
* 99.9% of the test cases passed
* All High and Medium Priority test cases passed

# 4. REFERENCES
* [1] TeamID_202319_SRS_Document
* [2] TeamID_202319_SDD_Document

# 5. TEST DESIGN SPECIFICATIONS

## 5.1 User Interface (UI)

### 5.1.1 Subfeatures to be tested

#### 5.1.1.1 UI.LOGIN
Test the user login functionality with both valid and invalid credentials.
* UI.LOGIN.01: Login with valid username and password.
* UI.LOGIN.02: Login with invalid username and password.
* UI.LOGIN.BTN: Verify the login button functionality.

#### 5.1.1.2 UI.DISPLAY_DATA
Ensure sensors data is displayed correctly in the user interface.
* UI.DISPLAY_DATA.01: Display metal sensor (FLC 100) data.
* UI.DISPLAY_DATA.02: Display distance sensor (Lidar) data.

#### 5.1.1.3 UI.DATA_MSG
Validate that error messages are displayed correctly and are user-friendly.
* UI.ERROR_MSG.01: Display error messages correctly.

#### 5.1.1.4 UI.DATA_SAVE
Verify that user data is correctly saved to the MySQL database.
* UI.DATA_SAVE.01: Save user data to the MySQL database correctly.

### 5.1.2 Test Cases
TC ID | Priority | Scenario Description
-- | -- | --
UI.LOGIN.01 | High | Login with valid username and password.
UI.LOGIN.02 | High | Login with invalid username and password.
UI.LOGIN.BTN | High | Verify the login button functionality.

TC ID | Priority | Scenario Description
-- | -- | --
UI.DISPLAY_DATA.01 | High | Display metal sensor (FLC 100) data.
UI.DISPLAY_DATA.02 | High | Display distance sensor (Lidar) data.

TC ID | Priority | Scenario Description
-- | -- | --
UI.ERROR_MSG.01 | Medium | Display error messages correctly.

TC ID | Priority | Scenario Description
-- | -- | --
UI.DATA_SAVE.01 | High | Save users' data to the database.

## 5.2 Drone Movement

### 5.2.1 Subfeatures to be tested

#### 5.2.1.1 DRONE.MOVEMENT
Test the drone’s ability to move in different directions.
* DRONE.MOVEMENT.01: Drone moves to the right.
* DRONE.MOVEMENT.02: Drone moves to the left.
* DRONE.MOVEMENT.03: Drone moves up.
* DRONE.MOVEMENT.04: Drone moves down.
* DRONE.MOVEMENT.05: Drone moves forward.
* DRONE.MOVEMENT.06: Drone flies stable.

### 5.2.2 Test Cases

TC ID | Priority | Scenario Description
-- | -- | --
DRONE.MOVEMENT.01 | High | Drone moves to the right.
DRONE.MOVEMENT.02 | High | Drone moves to the left.
DRONE.MOVEMENT.03 | High | Drone moves up.
DRONE.MOVEMENT.04 | High | Drone moves down.
DRONE.MOVEMENT.05 | High | Drone moves forward.
DRONE.MOVEMENT.06 | High | Drone flies stable.

## 5.3 Mechanism Under The Drone and Sensors

### 5.3.1 Subfeatures to be tested

#### 5.3.1.1 DRONE.MS
Validate the metal sensor’s ability to detect metal objects.
* DRONE.MS.01: Metal sensor (FLC 100) detects metals.

#### 5.3.1.2 DRONE.DS
Ensure the distance sensor correctly detects obstacles.
* DRONE.DS.01: Distance sensor (Lidar) detects an obstacle. 

#### 5.3.1.3 SERVO.MOVEMENT
Test the servo motor works properly.
* SERVO.MOVEMENT.01: The servo motor rotates clockwise. 
* SERVO.MOVEMENT.02: The servo motor rotates counterclockwise. 

#### 5.3.1.4 BUZZER
Test the buzzer beeps.
* BUZZER.01: Buzzer beeps before starting the mechanism.
* BUZZER.02: Buzzer beeps when the metal sensor detects any metal.

#### 5.3.1.4 REF.BUTTON
Test the reference button works.
* REF.BUTTON.01: When the person who sits in front of the computer presses the reference button, the reference value of the metal change.

#### 5.3.1.5 SERVO.BUTTON
Test the button that controls the servo motor works.
* SERVO.BUTTON.01: The servo motor starts to move clockwise and the mechanism goes down after the first press.
* SERVO.BUTTON.02: The servo motor moves only according to the data coming from the distance sensor (Lidar) after the second press.
* SERVO.BUTTON.03: The servo motor starts to move counterclockwise and the mechanism goes up after the third press.

### 5.3.2 Test Cases

TC ID | Priority | Scenario Description
-- | -- | --
DRONE.MS.01 | High | Metal sensor (FLC 100) detects metals.

TC ID | Priority | Scenario Description
-- | -- | --
DRONE.DS.01 | High | Distance sensor (Lidar) detects an obstacle. 

TC ID | Priority | Scenario Description
-- | -- | --
SERVO.MOVEMENT.01 | High | The servo motor rotates clockwise. 
SERVO.MOVEMENT.02 | High | The servo motor rotates counterclockwise. 

TC ID | Priority | Scenario Description
-- | -- | --
BUZZER.01 | Medium | Buzzer beeps before starting the mechanism.
BUZZER.02 | High | Buzzer beeps when the metal sensor detects any metal.

TC ID | Priority | Scenario Description
-- | -- | --
REF.BUTTON.01 | High | When the person who sits in front of the computer presses the reference button, the reference value of the metal changes.

TC ID | Priority | Scenario Description
-- | -- | --
SERVO.BUTTON.01 | High | The servo motor starts to move clockwise and the mechanism goes down after first pressed.
SERVO.BUTTON.02 | High | The servo motor moves only according to the data coming from the distance sensor (Lidar) after the second press.
SERVO.BUTTON.03 | High | The servo motor starts to move counterclockwise and the mechanism goes up after the third press.


## 5.4 User Management

### 5.4.1 Subfeatures to be tested

#### 5.4.1.1 USER.REG
Test the user registration functionality.
* USER.REG.01: User registration

#### 5.4.1.2 USER.LOGIN
Test the user login functionality.
* USER.LOGIN.01: User login.

#### 5.3.1.3 USER.DATA_ACCESS
Ensure users can access sensor data after logging in.
* USER.DATA_ACCESS.01: User accesses data of sensors after logging.

### 5.4.2 Test Cases

TC ID | Priority | Scenario Description
-- | -- | --
USER.REG.01 | High | User registration.

TC ID | Priority | Scenario Description
-- | -- | --
USER.LOGIN.01 | High | User login.

TC ID | Priority | Scenario Description
-- | -- | --
USER.DATA_ACCESS.01 | High | User accesses data of sensors after logging.

## 5.5 Communication

### 5.5.1 Subfeatures to be tested

#### 5.4.1.1 COM.BTW_RF
Test whether NRF24L01 works smoothly or not.
* COM.BTW_RF.01: The NRF24L01 which is on mechanism communicates, sends, and gets the data correctly.
* COM.BTW_RF.02: The NRF24L01 which connects with the computer communicates, sends, and gets the data correctly.

TC ID | Priority | Scenario Description
-- | -- | --
COM.BTW_RF.01 | High | The NRF24L01 which is on mechanism communicates, sends, and gets the data correctly.
COM.BTW_RF.02 | High | The NRF24L01 which connects with the computer communicates, sends, and gets the data correctly.

# 6. DETAILED TEST CASES

## 6.1 UI.LOGIN.01

Titles | Information
-- | --
TC_ID | UI.LOGIN.01
Purpose | Verify successful login with valid credentials.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | None
Setup | Ensure a valid user is registered in the MySQL database.
Procedure Step 1 | Navigate to the login page.
Procedure Step 2 | Enter a valid username and password.
Procedure Step 3 | Click the "Login" button.
Verify | Verify that the login is successful and the main page is displayed.
Cleanup | Logout.
Result | It was done without any problems.

## 6.2 UI.LOGIN.02

Titles | Information
-- | --
TC_ID | UI.LOGIN.02
Purpose | Verify login failure with invalid credentials.
Priority | Medium
Estimated Time Needed | 2 Minutes
Dependency | None
Setup | Ensure no user is registered with the provided credentials.
Procedure Step 1 | Navigate to the login page.
Procedure Step 2 | Enter a invalid username and password.
Procedure Step 3 | Click the "Login" button.
Verify | Verify that an "Invalid username or password" error message is displayed.
Cleanup | Close the login page.
Result | It was done without any problems.

## 6.3 UI.LOGIN.BTN

Titles | Information
-- | --
TC_ID | UI.LOGIN.BTN
Purpose | Verify the login button functionality.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | None
Setup | Ensure the login button is visible and clickable.
Procedure Step 1 | Navigate to the login page.
Procedure Step 2 | Verify the login button is visible..
Procedure Step 3 | Click the login button without entering any credentials.
Verify | Verify that an error message prompts the user to enter credentials.
Cleanup | Close the login page.
Result | It was done without any problems.

## 6.4 UI.DISPLAY_DATA.01

Titles | Information
-- | --
TC_ID | UI.DISPLAY_DATA.01
Purpose | Ensure that metal sensor (FLC 100) data is displayed correctly.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | User must be logged in.
Setup | Ensure the metal sensor data is available in the system.
Procedure Step 1 | Login to the user interface.
Procedure Step 2 | Navigate to the sensor data display page.
Verify | Verify that data from the metal sensor is correctly displayed.
Cleanup | Logout.
Result | It was done without any problems.

## 6.5 UI.DISPLAY_DATA.02

Titles | Information
-- | --
TC_ID | UI.DISPLAY_DATA.02
Purpose | Ensure that distance sensor (Lidar) data is displayed correctly.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | User must be logged in.
Setup | Ensure the distance sensor data is available in the system.
Procedure Step 1 | Login to the user interface.
Procedure Step 2 | Navigate to the sensor data display page.
Verify | Verify that data from the distance sensor is correctly displayed.
Cleanup | Logout.
Result | It was done without any problems.

## 6.6 UI.ERROR_MSG.01

Titles | Information
-- | --
TC_ID | UI.ERROR_MSG.01
Purpose | Validate the display of error messages.
Priority | Low
Estimated Time Needed | 2 Minutes
Dependency | None
Setup | System must be configured to generate error messages.
Procedure Step 1 | Perform an invalid action (e.g., enter an incorrect password).
Verify | Verify that the error message is correctly and user-friendly displayed.
Cleanup | Close the login page.
Result | It was done without any problems.

## 6.7 UI.DATA_SAVE.01

Titles | Information
-- | --
TC_ID | UI.DATA_SAVE.01
Purpose | Verify that user data is correctly saved to the database.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | MySQL database must be operational.
Setup | Ensure the database connection is established and functional.
Procedure Step 1 | Navigate to the user registration page.
Procedure Step 2 | Enter new user information and click "Register".
Verify | Verify that the user data is correctly saved in the database by checking the database records.
Cleanup | Return to the login page.
Result | It was done without any problems.

## 6.8 DRONE.MOVEMENT.01

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.01
Purpose | Verify the drone's ability to move to the right.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 3 | Start the drone flight.
Procedure Step 2 | Press the right movement button on the controller.
Verify | Verify that the drone moves to the right.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.9 DRONE.MOVEMENT.02

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.02
Purpose | Verify the drone's ability to move to the left.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 2 | Start the drone flight.
Procedure Step 3 | Press the left movement button on the controller.
Verify | Verify that the drone moves to the left.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.10 DRONE.MOVEMENT.03

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.03
Purpose | Verify the drone's ability to move up.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 2 | Start the drone flight.
Procedure Step 3 | Press the up movement button on the controller.
Verify | Verify that the drone moves up.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.11 DRONE.MOVEMENT.04

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.04
Purpose | Verify the drone's ability to move down.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 2 | Start the drone flight.
Procedure Step 3 | Press the down movement button on the controller.
Verify | Verify that the drone moves down.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.12 DRONE.MOVEMENT.05

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.05
Purpose | Verify the drone's ability to move forward.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 2 | Start the drone flight.
Procedure Step 3 | Press the forward movement button on the controller.
Verify | Verify that the drone moves forward.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.13 DRONE.MOVEMENT.06

Titles | Information
-- | --
TC_ID | DRONE.MOVEMENT.06
Purpose | Verify the drone's ability to move.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Drone must be operational.
Setup | Drone and controller must be ready.
Procedure Step 1 | Start the drone.
Procedure Step 2 | Start the drone flight.
Procedure Step 3 | Try to fly the drone stable.
Verify | Verify that the drone flies stable.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.14 DRONE.MS.01

Titles | Information
-- | --
TC_ID | DRONE.MS.01
Purpose | Validate that the metal sensor detects metal objects.
Priority | High
Estimated Time Needed | During drone flight.
Dependency | The drone must be operational and the metal sensor must be active.
Setup | Prepare a metal object.
Procedure Step 1 | Start the drone and fly it near the metal object.
Verify | Verify that the metal sensor detects the metal and sends the data to the user interface.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.

## 6.15 DRONE.DS.01

Titles | Information
-- | --
TC_ID | DRONE.DS.01
Purpose | Ensure the distance sensor detects obstacles.
Priority | High
Estimated Time Needed | During drone flight.
Dependency | The drone must be operational and the distance sensor must be active.
Setup | Prepare an obstacle.
Procedure Step 1 | Start the drone and fly it near the obstacle.
Verify | Verify that the distance sensor detects the obstacle and moves up the mechanism.
Cleanup | Safely stop and power off the drone.
Result | It was done without any problems.


## 6.16 SERVO.MOVEMENT.01

Titles | Information
-- | --
TC_ID | SERVO.MOVEMENT.01
Purpose | Verify the servo motor that is in the mechanism rotates clockwise.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | NRF24L01 communication modules and the arduinos must be ready.
Setup | Pressed the button to rotate the servo motor.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Press the button to start the servo motor from the arduino that connects with the computer.
Verify | Verify that the servo motor rotates clockwise and the mechanism going down.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.17 SERVO.MOVEMENT.02

Titles | Information
-- | --
TC_ID | SERVO.MOVEMENT.02
Purpose | Verify the servo motor that is in the mechanism rotates counterclockwise.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | NRF24L01 communication modules and the arduinos must be ready.
Setup | Pressed the button to rotate the servo motor.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Press the button again from the arduino that connects with the computer to rotate the servo motor counterclockwise.
Verify | Verify that the servo motor rotates counterclockwise and the mechanism going up.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.18 BUZZER.01

Titles | Information
-- | --
TC_ID | BUZZER.01
Purpose | Verify the buzzer beeps before starting the mechanism.
Priority | Medium
Estimated Time Needed | 2 Minutes.
Dependency | Arduinos must be ready.
Setup | Arduinos must be ready.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | The buzzer beeps.
Verify | Verify that the buzzer works.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.19 BUZZER.02

Titles | Information
-- | --
TC_ID | BUZZER.02
Purpose | Verify the buzzer beeps when the metal sensor detects any metal.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | Arduinos must be ready. Communication must be work.
Setup | Ready the arduinos and prepare a metal object.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Move the mechanism to the metal object.
Procedure Step 3 | The metal sensor detects the metal object.
Procedure Step 4 | The buzzer beeps while the metal object is detected via the metal sensor.
Verify | Verify that the buzzer works.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.20 REF.BUTTON.01

Titles | Information
-- | --
TC_ID | REF.BUTTON.01
Purpose | Verify the reference button works.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | Arduinos must be ready. Communication must be work.
Setup | Ready the arduinos and prepare a metal object.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Start the mechanism from the surface.
Procedure Step 3 | Press the reference button after moving the mechanism cause metal values will change even there is no metal.
Procedure Step 4 | The reference value changes.
Verify | Verify that the reference button works.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.21 SERVO.BUTTON.01

Titles | Information
-- | --
TC_ID | SERVO.BUTTON.01
Purpose | Verify the servo motor starts to move clockwise and the mechanism goes down after first pressed.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | NRF24L01 communication modules and the arduinos must be ready.
Setup | Pressed the button to rotate the servo motor.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Press the button from the arduino that connects with the computer to rotate the servo motor clockwise.
Procedure Step 3 | The mechanism goes down until reaches 50 cm from the ground.
Verify | Verify that the servo motor rotates clockwise and the mechanism goes down.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.22 SERVO.BUTTON.02

Titles | Information
-- | --
TC_ID | SERVO.BUTTON.02
Purpose | Verify the servo motor starts to move counterclockwise and the mechanism goes up after second pressed.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | NRF24L01 communication modules and the arduinos must be ready.
Setup | Pressed the button to rotate the servo motor.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Press the button two times from the arduino that connects with the computer to rotate the servo motor counterclockwise.
Procedure Step 3 | The mechanism goes up until press the button third time.
Verify | Verify that the servo motor rotates counterclockwise and the mechanism goes up.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.23 SERVO.BUTTON.03

Titles | Information
-- | --
TC_ID | SERVO.BUTTON.03
Purpose | Verify the servo motor stops moving after third pressed.
Priority | High
Estimated Time Needed | 2 Minutes.
Dependency | NRF24L01 communication modules and the arduinos must be ready.
Setup | Pressed the button to rotate the servo motor.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | Press three times the button from the arduino that connects with the computer.
Procedure Step 3 | The mechanism stops moving.
Verify | Verify that the servo motor stops rotation.
Cleanup | Stop the arduinos.
Result | It was done without any problems.

## 6.24 USER.REG.01

Titles | Information
-- | --
TC_ID | USER.REG.01
Purpose | Verify that a new user can register successfully.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | MySQL database must be operational.
Setup | MySQL database must be ready.
Procedure Step 1 | Navigate to the user registration page.
Procedure Step 2 | Enter new user information and click "Register".
Verify | Verify that the user is successfully registered.
Cleanup | Return to the login page.
Result | It was done without any problems.

## 6.25 USER.LOGIN.01

Titles | Information
-- | --
TC_ID | USER.LOGIN.01
Purpose | Verify that a registered user can log in successfully.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | User must be registered.
Setup | MySQL database must have a registered user.
Procedure Step 1 | Navigate to the login page.
Procedure Step 2 | Enter the username and password.
Procedure Step 3 | Click the "Login" button.
Verify | Verify that the user is successfully logged in.
Cleanup | Close the login page.
Result | It was done without any problems.

## 6.26 USER.DATA_ACCESS.01

Titles | Information
-- | --
TC_ID | USER.DATA_ACCESS.01
Purpose | Ensure users can access sensor data after logging in.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | User must be logged in.
Setup | The metal sensor and distance sensor data must be available.
Procedure Step 1 | Login to the user interface.
Procedure Step 2 | Navigate to the sensor data page.
Verify | Verify that the data from the metal and distance sensors is displayed correctly.
Cleanup | Logout.
Result | It was done without any problems.

## 6.27 COM.BTW_RF.01

Titles | Information
-- | --
TC_ID | COM.BTW_RF.01
Purpose | Verify that communication between NRF24L01s is working.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Arduinos must be ready. Also, the user must be logged in.
Setup | Both the transmitter and the reciever arduinos must be ready.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | This RF module sends the metal and distance data to the other module.
Procedure Step 3 | The RF module that connects with the computer gets the data.
Procedure Step 4 | The RF module that connects with the computer gets the data.
Verify | Verify that the communication is working and the data is transferred.
Cleanup | Turn off the arduinos and stop the mechanism.
Result | It was done without any problems.

## 6.28 COM.BTW_RF.02

Titles | Information
-- | --
TC_ID | COM.BTW_RF.02
Purpose | Verify that communication between NRF24L01s is working.
Priority | High
Estimated Time Needed | 2 Minutes
Dependency | Arduinos must be ready. Also, the user must be logged in.
Setup | Both the transmitter and the reciever arduinos must be ready.
Procedure Step 1 | Start the arduinos.
Procedure Step 2 | This RF module sends the button signals.
Procedure Step 3 | The RF module that connects with the drone gets the button pressed.
Procedure Step 4 | The mechanism starts.
Verify | Verify that the communication is working and the data is transferred.
Cleanup | Turn off the arduinos and stop the mechanism.
Result | It was done without any problems.


































































































































































































































































































































































































































