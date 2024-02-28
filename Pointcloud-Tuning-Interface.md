# Pointcloud Tuning Interface 

This interface is used for removing ground noise.

If you need to tune the pointcloud as per ToF position at AMR. Kindly follow below steps.

To start the pointcloud tuning we have to enable the TOF data and URDF data as true and publish the same, the other should be false.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-1.png" width="600"></div><br>

Add publish panel and configure topic name `ptcloudcommand` , Message Schema name `ark_msg/msg/PTCLOUDFILTER` 

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-2.png" width="600"></div><br>

Next step is we need to configure default values of  Pointcloud range.

Default Pointcloud Range Values- 
```
x_min=-1.0, x_max=1.0

y_min=-2.0, y_max=0.35

z_min=0.69, z_max=2.0
```

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-3.png" width="600"></div><br>

If you need to tune as ground noise, then set "y_max" value

If you need to tune as per specific object's size i.e. Golf ball, then set "z_min" value 

After setting value and publishing command. It will affect value in 5-8 seconds.

