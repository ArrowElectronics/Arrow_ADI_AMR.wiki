# Overview
This section provides a complete tutorial guide for performing navigation using ToF. It is used along with cartographer for real time object detection and avoidance. Here, the examples and test cases are given with respect to ArrowADI developed AMR.

## Introduction to Navigation
The Navigation Stack is fairly simple on a conceptual level. It takes in information from odometry and sensor streams and outputs velocity commands to send to a mobile base. Pre-requisite for navigation stack use, the robot must be using ROS, have a TF (transform tree) in place, and publish sensor data using the correct ROS. The Navigation Stack needs to be tunned for the shape and dynamics of a robot in order to navigate desirably in environment.   

### Flow chart of Navigation Stack

![1574165939175819](https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/330304b8-b5dd-4d44-9c0c-61dce63593e3)

### Command to install Navigation
```
sudo apt update

sudo apt-get install ros-$ROS_DISTRO-navigation

source /opt/ros/$ROS_DISTRO/setup.bash
```


