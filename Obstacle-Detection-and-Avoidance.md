## Obstacle Detection and Avoidance

To perform obstacle detection and avoidance during the navigation, make sure the ToF is started. 

To start the TOF we again have to true the TOF data and publish the same.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Obstacle-detection-1.png" width="600"></div><br>

Enable the topics (/global_costmap, /local_costmap, /cloud) as shown below.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Obstacle-detection-2.png" width="600"></div><br>

After that we have to do pose estimation to tell the robot position in map this can be done same as we have done it for navigation. 

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Obstacle-detection-3.png" width="600"></div><br>

After that give goal and finish the navigation.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Obstacle-detection-4.png" width="600"></div><br>

When an obstacle is detected by ADI-TOF it will be reflected in map as shown in below image.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Obstacle-detection-5.png" width="600"></div><br>

If the color of the obstacle and object in map is not same as shown above is due to color scheme not being selected, this can be done by clicking on the arrow at global_costmap and local_costmap selecting color scheme as costmap from map.
