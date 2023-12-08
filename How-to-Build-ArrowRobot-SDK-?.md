# overview
The MaximSDK is a cross platform library for the Analog Devices depth cameras based on the ADSD3100 TOF Signal Processor. It provides support for data processing on the embedded processor platform as well as for USB, Ethernet, Offline or Wi-Fi to connect to a host computer. This flexibility enables evaluation across a wide range of use cases and environments.

The SDK provides an API to control the ToF camera, AB stream and depth data. Windows support are built into the SDK as well as sample code and wrappers for various languages including Python and C/C++.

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

