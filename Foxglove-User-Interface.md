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

# 3D Panel Selection
Click on icon marked inside red box shown in image below then click on 3D.

# 