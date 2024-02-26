# AMR Introduction and Overview

## What is an AMR (Autonomous Mobile Robot)?

AMRs are robots capable of navigating and performing tasks in dynamic environments without constant human intervention or guidance. These robots utilize various sensors, algorithms, and decision-making capabilities to autonomously move, interact with their surroundings, and execute predefined tasks or missions. AMRs find applications across various industries, including logistics, manufacturing, healthcare, retail, agriculture, and more. They offer benefits such as increased efficiency, improved safety, cost savings through automation, and the ability to handle tasks in dynamic and unstructured environments.

## What can it do?

The AMR generates vast quantities of data from their sensors and interactions, necessitating efficient data collection, storage, management, and analysis to support their perception, localization, planning, and other essential functions.

## Where it can be used?
<div align="center">
<br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Picture1.png" width="600">
<br>
</div>

### Hardware Specifications

| Items                      | AMR                                       |
|-----------------------------|-------------------------------------------|
| Size (L x W x H)           | 46 x 40 x 15 cm                           |
| Weight                     | 13 Kg                                     |
| SBC (Single Board Computers)| NVIDIA® Jetson Orin™                    |
| MCU                         | MAX32650 (ultra-low power Arm® Cortex® M4 with FPU based MCU)|
| Remote Controller           | Redgear Wireless gamepad                   |
| IMU                         | ADLS16470                                 |
| ToF                         | EVAL-ADTF31750D-NXZ                        |
| Lidar Sensor                | YDLIDAR X2L                               |
| Motor Driver                | TMC5240                                   |
| Battery                     | 6S LiPo battery compatible with XT90 connector|

It integrates sensor fusion technology based on Analog Devices' sensors, including a ToF sensor and a triaxial IMU, for safe and effective navigation. Trinamic motor drivers, coupled with ADI power ICs and an ultra-low-power MCU, ensure efficient motion and long battery life. The software stack is built on the Robot Operating System (ROS2) framework.