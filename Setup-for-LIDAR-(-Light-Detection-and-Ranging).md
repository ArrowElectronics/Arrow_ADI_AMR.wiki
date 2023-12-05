# Overview
This section provides a complete tutorial guide for LIDAR, we are using YDLIDAR for our use case. We will use SDK and ROS workspace of YDLIDAR. It is used along with cartographer for mapping.

## Introduction to LIDAR
The LiDAR sensors can be connected to host directly by serial or through the Lidar Adapter board. When LiDAR units are connected to host directly by Serial, the host will establish communication with each LiDAR unit individually. It has a capability to scan in 360 degree.

![51cQpnrcumL](https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/c714168d-5af1-4d2a-8e45-00860840cd86)

## Installing and building the YDlidar SDK 
### Clone or Fork YDLidar sdk github repo
https://github.com/YDLIDAR/YDLidar-SDK

### Build the SDK
```
mkdir build && cd build
cmake ..
sudo make install
```
## Installing and building the YDLidar ros
### Clone or Fork YDLidar Ros ws github repo
https://github.com/YDLIDAR/ydlidar_ros2_driver

### Build the ros2_ws
```
cd ros2_ws
colcon build
source install/setup.bash
```