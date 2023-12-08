# overview
This Arrow Robot SDK is a cross platform library for the AMR Robot. It provides support data transmit to MCU to a host computer or vice versa. Host computer and MCU communicate via USB. This flexibility enables evaluation across a wide range of use cases and environments.

The SDK includes an API for controlling command velocity, odometry, and temperature sensor data in Ros2 topics. This SDK includes test code and wrappers for a variety of languages, including Python, C/C++, and Ros2.

```
git clone -b main https://github.com/ArrowElectronics/Arrow_ADI_AMR

cd fae-kit
mkdir build && cd build
cmake ..
make -j32
sudo make install

```
Ros2 Bindings

```
cd ros2_ws
source /opt/ros/galactic/install/setup.bash
colcon build

```
## To Bringup the robot and foxglove

### To run hotspot service file
```
sudo systemctl enable hotspot.service
sudo systemctl start hotspot.service

```
sudo journalctl -fu hotspot.service

```
### To run multinode service file

```
sudo systemctl enable multinode.service
sudo systemctl start multinode.service

```
### debug logs execute below command:
```
sudo journalctl -fu multinode.service

```
### To add foxglove service file
```
sudo systemctl enable foxglovewebsocket.service
sudo systemctl start foxglovewebsocket.service

```
### debug logs execute below command:
```
sudo journalctl -fu foxglovewebsocket.service

```
