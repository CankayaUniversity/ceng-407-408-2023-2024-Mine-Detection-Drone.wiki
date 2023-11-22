# Contents
* [1. Abstract](#1-abstract)	
* [2. Introduction](#2-introduction)
* [3. ESP Modules for Drones](#3-esp-modules-for-drones)
* [4. Drone Software Stacks](#4-drone-software-stacks)
* [5. An Overview of the Software Components](#5-an-overview-of-the-software-components)
* [6. Programming Languages](#6-programming-languages)
* [7. Commercial Products](#7-commercial-products)
* [8. Conclusion](#8-conclusion)
* [9. References](#9-references)

# **1. Abstract**
The purpose of this literature review report is to explain the software engineering aspects of developing a mine detection drone. We aim to investigate existing projects and tech relevant to this drone, mainly from the software side. The perspective from the software engineering side in the development of this project is vital in the modus operandi of this machine to work as intended. This literature review delves into the software-related challenges and solutions in the context.

# **2. Introduction**
Mines have been used from the past to present for a considerable time range. Mines are placed on the designated land and used for various purposes, such as slowing down the speed of military operations, causing material damage to enemy forces, and causing human casualties. As of present, there are no such detectors that give highly accurate enough results for detecting mines. Mine scanning is very slow and dangerous because it is carried out on land. Land mine scanning operations need to be accelerated and made more reliable. When we consider this problem with the technological knowledge of the 21st century, it can be clearly seen that minesweeping operations can also be carried out from the air. In this period where the rotary-wing unmanned aerial vehicle projects are developing more and more and the importance of the miscellaneous projects being developed for the defense industry is increasing, it is envisaged that mine detectors can be integrated into unmanned aerial vehicles. In this study, we will design a modular mine detector suitable for rotary-wing unmanned aerial vehicles. Carrying out minesweeping operations from the air will facilitate operations and make them more reliable in places where the military cannot reach the areas or in areas where land transportation is difficult. The aspects that distinguish the aerial minesweeping method from mine detectors integrated into unmanned land vehicles are the many beneficial aspects such as not having the possibility of stepping on mines, the situation where the land vehicles become unusable when a mine is stepped on and the material damage that will occur due to this situation, and the fact that the secrecy of military operations is not protected.

In this study, mechanical engineer candidates, software engineer candidates, and computer engineer candidates will work together to design a rotary-wing aircraft that can detect aerial mines at low cost with high quality for use in the military.

As a starting point, we conducted a literature search that revealed the current state of the academic literature on these aircrafts’ software. In doing so, we gained insight into which aspects or technologies have already been studied or implemented. Additionally, it allowed us to identify gaps in the existing literature.

These gaps will serve as starting points for potential future contributions.

# **3. ESP Modules for Drones**
The ESP32 module is generally a more powerful choice than the ESP8266, with more processing power and additional features. For a mine sensing drone project, both are capable of carrying and operating various sensors, or other relevant parameters that change according to the payloads.

The ESP32 is open-source, supported by an active community, and programmable using popular development environments like Arduino IDE and PlatformIO.

ESPcopter is a small-sized drone that is programmable and wirelessly networkable. The drone is based on the ESP8266 module, which is a low-cost Wi-Fi microchip with full TCP/IP stack and microcontroller capability. The ESPcopter can be controlled using smart devices such as smartphones, tablets, remote controls, joysticks, or hand motion sensors. It can also be programmed to fly autonomously. The drone has been designed to be hackable, affordable, and easily programmable. Users can deploy development modules to add custom features or program ESPcopter as they wish. STEM students can use ESPcopter to learn programming from beginner to advanced level. The ESPcopter team has developed a complete blockly-programming website for students who are new to coding. However, students of a more advanced level can program ESPcopter with Arduino and design their own smartphone application for it. Other programming languages for drones include C and C++45. By getting such valuable training in drone software, students can then continue by developing software in related areas such as aircraft technologies, aerospace, and the defense industry.

**Detailed comparison together with other models:**
* **ESP32-S2:** This model has a Tensilica Xtensa 32-bit LX7 processor (up to 240MHz), 320KB SRAM, 128KB ROM, and supports Wi-Fi 4. It lacks Bluetooth support.
* **ESP32-S3:** This model has a Tensilica Xtensa 32-bit LX7 dual-core processor (up to 240MHz), 512KB SRAM, 384KB ROM, and supports Wi-Fi 4 and Bluetooth 5.0.
* **ESP32-C2:** This model is built around a RISC-V 32-bit, single-core processor. It has 272 KB of SRAM (16 KB dedicated to cache) and 576 KB of ROM. It supports Wi-Fi 4 and Bluetooth 5 (LE). It is designed to target simple, high-volume, and low-data-rate IoT applications, such as smart plugs and smart light bulbs.
* **ESP32-C3:** This model has a RISC-V 32-bit processor (up to 160MHz), 400KB SRAM, 384KB ROM, and supports Wi-Fi 4 and Bluetooth 5.0.
* **ESP32-C6:** This model has a RISC-V 32-bit processor (up to 160MHz), 400KB SRAM, 384KB ROM, and supports Wi-Fi 6 and Bluetooth 5.0.
* **ESP H2:** This model has a single-core, 32-bit RISC-V microcontroller that can be clocked up to 96 MHz. It has 320 KB of SRAM with 16 KB of Cache, 128 KB of ROM, and supports IEEE 802.15.4 connectivity on top of Bluetooth LE.
* **ESP32:** This model has a Tensilica Xtensa dual-core LX6 processor (up to 240MHz), 520KB SRAM, and supports Wi-Fi and Bluetooth.
* **ESP8266:** This model has a Tensilica L106 single-core processor (up to 160MHz), and supports Wi-Fi.

**Comparison Review:**
* **ESP32-S2/S3:** These models have a powerful processor and support Wi-Fi, which could be useful for transmitting data back to the controller. However, they lack Bluetooth support.
* **ESP32-C2:** This model supports Wi-Fi 4 and Bluetooth 5 (LE). It is designed for simple, high-volume, low-data-rate IoT applications.
* **ESP32-C3/C6:** These models support both Wi-Fi and Bluetooth, which could provide flexibility in communication options. The ESP32-C6 also supports Wi-Fi 6 for potentially faster data transmission.
* **ESP32:** This model also supports both Wi-Fi and Bluetooth. It has a powerful dual-core processor which could be beneficial for processing sensor data.
* **ESP8266:** This model supports Wi-Fi and has a less powerful processor compared to the ESP32 models. It might be suitable if the project doesn’t require heavy data processing.
* **ESP H2:** This model supports Bluetooth LE and IEEE 802.15.4 connectivity, which might be useful for low-power, short-range communications.

For drone projects, the ESP32 and ESP32-S2/S3 models are often preferred due to their powerful processors and Wi-Fi capabilities, which are useful for transmitting data back to the controller. The ESP32 model, in particular, has been used in various drone projects and has strong community support.

In our project, we will use the ESP8266 for being more suitable at a low cost.

# **4. Drone Software Stacks**
ArduPilot and Betaflight are popular open-source flight control software platforms that support a wide range of flight controllers. ArduPilot in particular is known for its flexibility and extensive sensor support.

ArduPilot is an open-source autopilot software suite primarily designed for controlling unmanned aerial vehicles (UAVs), but it can also be used for ground and water-based vehicles. The software provides a wide range of capabilities for autonomous and semi-autonomous operation, making it a popular choice for hobbyists, researchers, and professionals in the field of robotics and drone technology.

**Key Aspects of the ArduPilot Software:**
1. Autopilot Features: ArduPilot is capable of providing autonomous flight control, navigation, and mission planning for various types of vehicles. It supports features like GPS-based waypoint navigation, altitude control, automatic takeoff and landing, and return-to-home functions. (Which are especially important in this project.)
2. Vehicle Compatibility: ArduPilot supports a variety of vehicle types, including multirotors (drones), fixed-wing aircraft, helicopters, and ground-based rovers or boats. This versatility makes it suitable for a wide range of applications.
3. Open Source: ArduPilot is open-source, which means that its source code is freely available for modification and distribution. This openness has led to a large and active community of developers and users who contribute to its development and provide support.
4. Customization: Users can customize ArduPilot to meet their specific needs and integrate additional hardware and sensors. It can be tailored for various applications, from aerial photography and agricultural crop monitoring to search and rescue missions.
5. Mission Planning: ArduPilot allows users to plan complex missions by defining waypoints, geofences, and other parameters through user-friendly interfaces or scripting. The software can execute these missions autonomously, following the predefined instructions.
6. Telemetry and Communication: ArduPilot supports communication with ground control stations, enabling real-time monitoring of vehicle status and the ability to adjust mission parameters on-the-fly.
7. Safety Features: The software includes several safety mechanisms, such as failsafes and geofencing, to prevent accidents and protect vehicles from flying or driving into restricted areas.
8. Simulation: Users can test and simulate their vehicle configurations and missions in a software environment before deploying them in the real world, helping to reduce the risk of costly errors.
9. Ecosystem: ArduPilot is part of a broader ecosystem that includes compatible hardware and accessories, further expanding the possibilities for customization and integration.
10. Community and Documentation: ArduPilot has an active and supportive community of users and developers. There are extensive documentation, forums, and online resources available for users to learn and troubleshoot issues.

# **5. An Overview of the Software Components**
Controlling a drone involves several software components. Here’s a high-level overview:
1. Drone Control Apps: These are mobile or desktop applications that provide a user interface to control the drone. These apps often provide live video feed from the drone, controls for maneuvering, and options for setting flight paths.
2. Flight Management Software: This software is responsible for managing the drone’s flight. It takes input from the control app and translates it into commands for the drone’s motors.
3. Sensor Data Processing: Drones have various sensors (like GPS, altimeter, gyroscope) that provide data about its environment. The software must process this data in real-time to ensure stable flight.
4. Image/Video Processing: If the drone has a camera, there will be software to process the images/videos it captures. Some drones also have software for object detection, tracking, and other AI tasks.
5. Communication Software: This software handles communication between the drone and the control app. This could be via Wi-Fi, radio signals, or cellular network.

# **6. Programming Languages**
When working with ESP modules, languages like C/C++ are used for low-level firmware development, which is often necessary for drone control systems. Additionally, Python can also be used for high-level scripting, data processing, and communication with the ground station. This may also depend on the specific drone hardware and software stack chosen.

Arduino programming primarily uses a simplified version of C and C++, often referred to as “Arduino Language” or the “Arduino IDE” (Integrated Development Environment). Here’s why C and C++ are preferred for Arduino-based drone projects:
1. Simplicity: Arduino programming languages are designed to be relatively simple and user-friendly. They are accessible to beginners with little programming experience. This is especially important in educational and hobbyist contexts, making it easier for enthusiasts to get started with drone projects.
2. Community and Resources: Arduino has a large and active community, along with a vast repository of libraries and examples written in C and C++. This extensive support network simplifies development and troubleshooting for drone projects. Many resources, tutorials, and code snippets are readily available.
3. Performance: C and C++ provide fine-grained control over hardware, making them suitable for drone applications where precise timing and control are essential. This is important for tasks like flight stabilization, sensor integration, and motor control. (Which are especially important in this project.)
4. Portability: Arduino code written in C/C++ is highly portable. It can be easily adapted to other microcontroller platforms or embedded systems, allowing for flexibility in hardware choices if needed.
5. Extensibility: Arduino’s simplified C/C++ language allows you to incorporate low-level code and directly interact with the hardware, making it suitable for advanced users who need more control over their drone systems.
6. Access to Libraries: Arduino’s extensive library ecosystem provides pre-written code for common functions and sensors, simplifying the development process. This can significantly accelerate project development for drone applications.

While C and C++ are preferred for Arduino-based drone projects due to the reasons mentioned above, it’s worth noting that other programming languages like Python or JavaScript can be used for certain aspects of a drone project, especially in higher-level tasks or ground control station applications. However, for low-level flight control, hardware interaction, and sensor integration, C/C++ remains the go-to choice for Arduino-based drone development.

In our project, we will use C for the reasons specified above.

# **7. Commercial Products**
We have found three projects similar in various aspects to our project as a result of our research, two in hardware and one in software.

**Drone for detecting and removing land mines [7]:**
This current invention centers around a specialized drone engineered to address the critical issue of detecting and safely removing landmines hidden beneath the surface. To elaborate further, it introduces a comprehensive drone system that functions as a two-fold solution: first, a detection drone is deployed to meticulously identify the location of the landmines, and second, a removal drone is activated to safely dispose of any identified landmines. This cohesive system seamlessly integrates the detection and removal processes, allowing the drone to efficiently perform these tasks, thereby mitigating the direct risks faced by humans when handling landmines.

What sets this innovation apart is its ability to enhance safety and efficiency by delegating these hazardous tasks to drones. By deploying these drones in high-risk regions like military borders, where the potential for conflict exists, it enables the proactive detection and elimination of landmines. This not only reduces the risks associated with landmine removal but also contributes to the overall safety and security of such areas. In essence, this innovation represents a significant advancement in addressing the ongoing threat of landmines and offers a more secure and efficient approach to landmine detection and removal in dangerous environments.

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Mine-Detection-Drone/blob/main/assets/figure_1.png)

<small>**Figure 1 :** is a configuration example diagram of a detection drone according to the present invention.<small>

# **8. Conclusion**

# **9. References**
