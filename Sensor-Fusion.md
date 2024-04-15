For AMR it is important to estimate its current position, velocity, and acceleration information. Generally, these values are estimated through wheel encoders. However, due to wheel slip or sensor noises sometimes relying on one sensor could lead to erroneous estimations. 

To compensate for the limitations of single sensors, measurements from multiple sensors can be combined in a way that results in better state estimation of the dynamic system. 
The process of combining multiple sensor data to reduce uncertainty or improve accuracy in the state estimation of a dynamic system is called Sensor Fusion.

This demo enables sensor fusion of ADIS16470 IMU with wheel encoder in order to estimate better odometry (i.e. position and orientation) of an AMR. Here a ROS based package is used to fuse wheel odometry with IMU readings and it generates a filtered odometry. 

The following image shows how with and without sensor fusion odometry looks when AMR was moved in closed loop motion. It is visible that when AMR was moved in closed loop motion and stops near to its initial position, the wheel odometry (RED COLOR) estimation was deteriorated largely from its actual position. While the sensor fused odometry (YELLOW COLOR) was giving far better estimation of AMR’s actual motion.

<br><br>
<div align="center">
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/sensor%20fusion.png" width="700" alt-text="AMR SmartRover">
</div>
<br><br>

Both odometry are published in different ROS2 topics such as

Wheel odometry: **/omnimecbot/odom**

Sensor fusion odometry: **/odometry/filtered**


<br><br>
<div align="center">
<p><b>To perform sensor fusion and check its impact, watch this video</p>

<a href="https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/FAE/FAE+Kit+Demos/%5B0007%5D+SensorfuseOdometryComparision.mp4" target="_blank"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Sensor-Fusion.png" width="700" alt-text="AMR SmartRover"></a>
</div>
<br><br>
