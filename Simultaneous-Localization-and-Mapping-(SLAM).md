# Simultaneous Localization and Mapping (SLAM)

Simultaneous localization and mapping attempts to make a robot or other autonomous vehicle map an unfamiliar area while, at the same time, determining where within that area the robot itself is located.

To run SLAM, we first need to start its dependencies, i.e. LIDAR and URDF. LIDAR is used to create the environment map, while URDF shows the robot model on the map.

To start the above two dependencies, it is same as we have done for start the teleoperation by setting the data parameters to “true”.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/SLAM-1.png" width="600"></div><br>

After you have successfully entered true in LIDAR and URDF true the SLAM navigation command as shown above and, publish it using the button at the lower right corner.

To visualize the map and robot you must add the 3D panel for the same, this can be done by clicking over add panel icon at left top with plus sign and click over 3D panel. Now select 3D panel by clicking on “3D” and Select Display Frame as “map”.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/SLAM-2.png" width="600"></div><br>

### Enabling Topics to Visualize on Map

Scroll down in the panel section of 3D, select the topic with the eye button on the right of topics available in the Topics section. This will enable the topics to appear on 3D panel. Select 'robot description' and 'map' to visualize the robot on the map, as shown below.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/SLAM-3.png" width="600"></div><br>

<div align="center">
<br>

<p><b>Watch this video for more information</p>

<a href="https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/FAE/FAE+Kit+Demos/%5B0003%5D+slam+and+navigation+using+foxglove+GUI.mp4"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/SLAM-tn.png" width="600"></a>
<br>

</div><br>