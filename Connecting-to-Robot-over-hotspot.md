# Connecting to Robot over hotspot
After robot is booted up and SSID is visible in OLED of robot, we can connect to robot. The same SSID will be visible in you PC.

<img width="271" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/0089ddb3-d955-4c14-ab22-1f6eb8affc9c">

Connect to it and use the password which is displayed in OLED.
 
<img width="269" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/cdaed72d-b885-4884-9fe9-bf72515debb6">

Once it is connected we can start the foxglove.

<img width="263" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/a6eb2980-e6e9-458b-aa2b-859eb5049654">

## OLED is showing master down
SSH into robot after connecting to hotspot, open command prompt below command
```
ssh adi-robotics-kit@192.168.125.1
```
After that enter the same password you entered to connect it to hotspot. Once you ssh into the system enter below command to restart the services.
```
sudo systemctl restart multinode.service
sudo systemctl restart foxglovewebsocket.service
```
Once you restart verify if it is working or not by seeing the status or by log
```
sudo systemctl status multinode.service
sudo systemctl status foxglovewebsocket.service
```
OR
```
sudo journalctl -fu multinode
sudo journalctl -fu foxglovewebsocket
```



