# Setting up foxglove bridge on robot
To setup foxglove bridge on robot run below commands:
1. Clone ros-foxglove-bridge repo in your ros2 workspace    
`cd <path/to/your/ros_ws/src>`                           
`git clone https://github.com/foxglove/ros-foxglove-bridge.git`     
2. Do rosdep update in your workspace and to install required packages   
`cd <path/to/your/ros2_ws>`      
`rosdep update`   
`rosdep install --ignore-src --default-yes --from-path src`  
3. Finally do colcon build to build foxglove bridge  
`colcon build`  
4. To run foxglove bridge  
`source <path/to/your/ros2_ws/install/setup.bash>`  
`ros2 launch foxglove_bridge foxglove_bridge_launch.xml`  

# Foxglove Studio
Foxglove Studio is an open-source visualization and debugging tool for your robotics data. It is available in a variety of ways to make development as convenient as possible – it can be run as a standalone desktop app, accessed via your browser, or even self-hosted on your own domain.
Clicking "Visualize data" from the [Foxglove dashboard](https://console.foxglove.dev/dashboard) will take you to an "Open data source" dialog.

<img width="457" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/6ad4c92b-226d-4468-8f25-834aba5ae641">

# Connecting to Foxglove Bridge
Click on "Open connection" and further selecting Foxglove Websocket and enter WebSocket URL as ws://192.168.125.1:8765.

<img width="457" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/35bfef3a-914c-448b-bbfd-20522bd33750">
<img width="457" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/591d594d-a661-46b0-957c-fb033943c796">

# Publish Panel selection
After successful connection with robot, in "Search panel" type "Publish" and select the Publish panel.

<img width="441" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/68759b6f-e1fe-48e4-bc86-0e86e5507d8e">

Publish panel will open and select panel on the left-hand side and select the topic name "/arkcommand".

<img width="455" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/6ba18839-41ec-4d18-b872-310e3b8bf685">
<img width="458" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/3f3ce063-d66d-4d94-9768-260201f96496">

Enter true to start the desired operation, and false to stop the desired operation in publish panel.    
Example to start navigation:  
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

# 3D Panel Selection 
After clicking over the 
<img width="17" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/8045c94b-6335-4802-b24a-db2cb950c0e4">
and click over 3D.     
In 3D, click over panel on top left corner and Select *Display Frame* as map.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/5577329e-e8df-49d6-a8d4-e62d531a7af9">

# Enabling topics to visualize on map
Scroll down in the panel section of 3D, select the topic with the eye button on the right of topics available in the *Topics* section. This will enable the topics and make them appear on 3D.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/99a8c379-6c75-494e-8227-a7f2be9985e1">

# Navigation in 3D
To initialize the robot on loaded map, scroll on 3D panel settings inside "Publish" select Type as "Pose estimate". 
Enter topic "/initialpose". 

<img width="204" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/b8c1419d-1aee-444b-a7df-c669ebed9bee">

After this click over the box (colored red) as shown in image 

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/9196529c-1e22-4b51-af17-0187108f6fd0">

To give goal to robot, again open 3D panel settings scroll down to Publish section and select Type as "Pose" and Enter topic "/goal_pose".

<img width="204" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/015426f1-7bb5-4885-a277-5f9dea1f43b7">

On the 3D page (where map is visible), click on the red colored box (shown in image below) and give the goal on the map.

<img width="480" alt="image" src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152971347/e62e88fd-630b-468a-b371-36f8b6fa4b5e">



