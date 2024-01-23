# Connecting to foxglove
<p>Click on "Open connection" and further selecting Foxglove Websocket and enter WebSocket URL as ws://192.168.125.1:8765.</p>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/27dcafa1-6630-4d59-a097-3d08f190972f" width="700" ><br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/958d1c9d-3dbb-46f1-8b70-ba48dfddc145" width="700">

## Publish Panel selection
<p>After successful connection with robot, in "Search panel" type "Publish" and select the Publish panel.</p><br><br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/10d6f803-99b8-4647-b215-99e9835675f1" width="700">
<p>Publish panel will open and select panel on the left-hand side and select the topic name "/arkcommand".</p>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/886b8982-b4a7-449d-b253-07ef02d96c0c" width="700"><br><br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/147611492/2e5c7f31-82d4-46c9-ad12-6f853261427d" width="700"><br><br>

<p>Enter true to start the desired operation, and false to stop the desired operation in publish panel.<br>
Example to start navigation:</p>
`{
  "teleop": {
    "data": false
  },
  "lidar": {
    "data": true
  },
  "slam_navigation": {
    "data": true
  },
  "tof": {
    "data": true
  },
  "urdf": {
    "data": true
  }
}`