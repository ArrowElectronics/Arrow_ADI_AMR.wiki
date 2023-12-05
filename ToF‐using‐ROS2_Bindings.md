## To install TOF
### In directory ros2_ws/src/ clone the repository:
```
git clone https://github.com/analogdevicesinc/tof-ros2
colcon build
source install/setup.sh
```
## To start camera node, ROS2 workspace run the following code, setting up the path towards shared library
``` 
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH;/opt/websockets/lib;/usr/local/lib"
ros2 run tof_ros2cpp tof_ros2cpp_node ip=10.42.0.1 config_file=<config file path> mode=<mode number> enable_multithread=<true/false>
```
