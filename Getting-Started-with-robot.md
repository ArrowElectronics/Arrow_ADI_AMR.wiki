# Starting Robot
## Power ON
Power on Robot by pressing the switch on backside of robot with power symbol, this will start the robot and initialize all the necessary hardware and software packages. <br> After the robot is initialized you may see robot in estop pressed condition which can be verified by seeing the OLED placed at back of robot on left side or by seeing the LED's on board.

### Both LEDs is showing RED robot's estop is pressed
<img src=https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/f7f8d724-7263-4c3d-88db-86d1b9948272 width="500">

### Both LEDs is showing blue robot's motor is engaged and ready to move
<img src=https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/ca38dbb4-b7ac-4d3d-a933-0aacaebd35ff width="500">

## OLED displaying Information
OLED will currently be displaying  the battery status of the robot, either Master is UP or DOWN (Orin is communicating or Not), SSID and password of the network created by the robot, IP of wifi-hotspot and ethernet (if available).
