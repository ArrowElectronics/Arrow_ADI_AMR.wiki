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

<p>Enter true to start the desired operation, and false to stop the desired operation in publish panel.</p>

## 3D Panel Selection 
After clicking over the 
<img width="17" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/8045c94b-6335-4802-b24a-db2cb950c0e4">
and click over 3D.     
In 3D, click over panel on top left corner and Select *Display Frame* as map.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/5577329e-e8df-49d6-a8d4-e62d531a7af9">

## Enabling topics to visualize on map
Scroll down in the panel section of 3D, select the topic with the eye button on the right of topics available in the *Topics* section. This will enable the topics and make them appear on 3D.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/99a8c379-6c75-494e-8227-a7f2be9985e1"><br>
## Teleop using joystick
True the teleop command in publish command, it will the start teleoperation. Press the home button on joystick remote. It will show 2 blue LEDs when connected.
In order to move the robot in forward, backward, sideways use the left side of joystick and for implace rotation use the right side of joystick.

## Navigation in 3D
To initialize the robot on loaded map, scroll on 3D panel settings inside "Publish" select Type as "Pose estimate". 
Enter topic "/initialpose". 

<img width="204" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/b8c1419d-1aee-444b-a7df-c669ebed9bee">

After this click over the box (colored red) as shown in image 

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/9196529c-1e22-4b51-af17-0187108f6fd0">

To give goal to robot, again open 3D panel settings scroll down to Publish section and select Type as "Pose" and Enter topic "/goal_pose".

<img width="204" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/015426f1-7bb5-4885-a277-5f9dea1f43b7">

On the 3D page (where map is visible), click on the red colored box (shown in image below) and give the goal on the map.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/e62e88fd-630b-468a-b371-36f8b6fa4b5e">
