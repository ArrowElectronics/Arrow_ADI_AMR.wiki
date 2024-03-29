

## 1. Power ON

Power on the robot by pressing the switch with a power symbol on the backside of the robot. This will start the robot and initialize all the necessary hardware and software packages.

After the robot is initialized, you may see robot in **ESTOP** pressed condition which can be verified by seeing the **OLED** placed at back of robot on left side or by seeing the LEDs on controller board.


### Both LEDs are Showing Red Indicating that the Robot's E-stop is Pressed

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Power%20ON%20-Red.jpg" width="400"></div><br>

### Both LEDs are Showing Blue, Indicating that the Robot's Motor is Engaged and Ready to Move

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Power%20ON%20-blue.jpg" width="400"></div><br>

### OLED Displaying Information

The OLED display currently shows the battery status of the robot, indicating whether the Master is UP or DOWN (Orin is communicating or not), the SSID and password of the network created by the robot, the IP address of the Wi-Fi hotspot, and, the Ethernet connection (if available), and shows the temperature inside the robot.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/OLED%20displaying%20information.jpg" width="800"></div>
<br>


## 2. Connecting to Robot Over Hotspot

After the robot has booted up and the SSID and password are visible on the robot's OLED display, we can connect to the robot. The same SSID will be visible on your PC.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Hotspot-1.png" width="350"></div>
<br>

Connect to it and use the password which is displayed in OLED.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Hotspot-2.png" width="350"></div>
<br>

Once it is connected, we can start foxglove. If the master is showing down or SSID is not visible in your PC please see our troubleshooting page. 

## 3. Connecting to Foxglove

First, step is to install the foxglove application on the host machine. Follow the installation steps for Windows/Linux/MacOS provided at this link (https://foxglove.dev/download).

Start the foxglove application and click on **“Open connection“** at the lower side of the application. Make sure your device is connected to the Robot's Wi-Fi hotspot.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-openconnection.png" width="650"></div>
<br>

And further select Foxglove WebSocket and enter WebSocket URL as `ws://192.168.125.1:8765` and click on the **“open”** option at the lower right corner.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-websocket.png" width="650"></div>
<br>

### Publish Panel Selection

Once the connection is established, it will show the screen as follows with current time and date. 

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-1.png" width="650"></div>
<br>

> **Note:** If there are any previously opened panels are visible as shown below, click on three dots and remove all the panels.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-2.png" width="650"></div>
<br>

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-display-3.png" width="650"></div>
<br>

After removing all the panels, the home screen will be visible as shown in the image below.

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

Now select the topic name **"/arkcommand"** which will show application name on the panel on the right side.

<br>
<div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Foxglove-publish-pannel-3.png" width="650"></div>
<br>

There are five operations given (teleop, lidar, slam_navigation, tof, and urdf). Enter **“true”** to start the desired operation, and **“false”** to stop the desired operation in publish panel.

<div align="center">
<br>

<p><b>Watch this video for more information</p>

<a href="https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/FAE/FAE+Kit+Demos/%5B0001%5D+Getting+started+-+connecting+with+Foxglove+GUI.mp4 "><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Connecting_with_foxglove-tn.png" width="500"></a>
<br>

</div><br>