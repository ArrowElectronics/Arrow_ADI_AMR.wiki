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
sudo systemctl enable multinode.service
sudo systemctl restart multinode.service

debug logs:
sudo journalctl -fu multinode.service


## To Bringup the robot and foxglove
### To add hotspot service file
```
sudo cp hotspot.service /lib/systemd/system/.
sudo cp hotspot.sh /usr/bin/.
sudo systemctl enable hotspot.service
sudo systemctl start hotspot.service
```
### To add multinode service file
```
sudo cp multinode.service /lib/systemd/system/.
sudo systemctl enable multinode.service
sudo systemctl start multinode.service
```
### To add foxglove service file
```
sudo cp foxglovewebsocket.service /lib/systemd/system/.
sudo systemctl enable foxglovewebsocket.service
sudo systemctl start foxglovewebsocket.service
```

