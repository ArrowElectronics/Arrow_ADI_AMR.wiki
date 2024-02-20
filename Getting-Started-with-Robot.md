# Getting Started with Robot
## 1. Power ON

Power on Robot by pressing the switch on backside of robot with power symbol, this will start the robot and initialize all the necessary hardware and software packages.

After the robot is initialized, you may see robot in **ESTOP** pressed condition which can be verified by seeing the **OLED** placed at back of robot on left side or by seeing the LEDs on controller board.


### Both LEDs is showing RED robot Estop is pressed

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Power%20ON%20-Red.jpg" width="400"></div><br>

### Both LEDs is showing blue robot's motor is engaged and ready to move

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Power%20ON%20-blue.jpg" width="400"></div><br>

### OLED Displaying Information

OLED will currently be displaying the battery status of the robot, either Master is UP or DOWN (Orin is communicating or not), SSID and password of the network created by the robot, IP of Wi-Fi-hotspot and ethernet (if available) and shows temperature inside the robot.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/OLED%20displaying%20information.jpg" width="800"></div>
<br>


## 2. Connecting to Robot over hotspot

After the robot is booted up and the SSID and password is visible in OLED of robot, we can connect to robot. The same SSID will be visible in your PC.
<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Hotspot-1.png" width="350"></div>
<br>

Connect to it and use the password which is displayed in OLED.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Hotspot-2.png" width="350"></div>
<br>

Once it is connected, we can start foxglove, if master is showing down or SSID is not visible in your PC please see our troubleshooting page. 

## 3. Connecting to Foxglove

First, step is to install the Foxglove application on Host machine. Follow Windows/Linux/MacOS installation steps given in this link (https://foxglove.dev/download)

Start the foxglove application and click on **“Open connection“** at the lower side of application. Make sure your device is connected to Robot WiFI hotspot.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-openconnection.png" width="650"></div>
<br>

And further selecting Foxglove WebSocket and enter WebSocket URL as `ws://192.168.125.1:8765` and click on **“open”** option at lower right corner.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-websocket.png" width="650"></div>
<br>

### Publish Panel selection

Once the connection is established, it will show the screen as follows with current time and date. 

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-1.png" width="650"></div>
<br>

> **Note:** If there are previously opened panels are visible as shown below, click on three dots and remove all the panels.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-2.png" width="650"></div>
<br>

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-3.png" width="650"></div>
<br>

Once all the panels are removed the home will be visible as shown in below image.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-pannels.png" width="650"></div>
<br>

To start a demo, follow these steps to add a **“Publish”** panel. 

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-publish-pannels.png" width="650"></div>
<br>

Once the panel is added you will see the image as below.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-publish-pannel-2.png" width="650"></div>
<br>

Now select the topic name **"/arkcommand"** which will show application name on the panel at right side.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-publish-pannel-3.png" width="650"></div>
<br>

There are five operations given (teleop, lidar, slam_navigation, tof, urdf). Enter **“true”** to start the desired operation, and **“false”** to stop the desired operation in publish panel.