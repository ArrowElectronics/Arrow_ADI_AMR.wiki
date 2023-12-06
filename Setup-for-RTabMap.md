# Overview
This section provides a complete tutorial guide for installation of RTabMap. We have patched version of RTabMap. It is been used for generation of pointcloud which will help to get the obstacle.

## Introduction to RTabMap
RTAB-Map (Real-Time Appearance-Based Mapping) is a RGB-D Graph SLAM approach based on a global Bayesian loop closure detector. The loop closure detector uses a bag-of-words approach to determinate how likely a new image comes from a previous location or a new location. RTAB-Map can be used alone with a handheld Kinect or stereo camera for 6DoF RGB-D mapping, and/or on a robot equipped with a laser rangefinder for 3DoF mapping (2D LiDAR) and 6DoF mapping (3D LiDAR).

<img width="960" alt="Screenshot 2023-12-06 112559" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/a96f1945-ff75-45c9-a479-41195ef1fd9a">

## Installing RTabMap
```
cd ~/ros2_ws
git clone https://github.com/introlab/rtabmap.git src/rtabmap
git clone --branch ros2 https://github.com/introlab/rtabmap_ros.git src/rtabmap_ros
export MAKEFLAGS="-j6" # Can be ignored if you have a lot of RAM (>16GB)
colcon build --symlink-install
```
## Build RTabMap
```
colcon build --symlink-install --cmake-args -DRTABMAP_SYNC_MULTI_RGBD=ON -DRTABMAP_SYNC_USER_DATA=ON
```
