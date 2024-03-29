

This interface is used for removing ground noise.

If you need to tune the pointcloud as per ToF position at AMR. Kindly follow below steps.

To start the pointcloud tuning we have to enable the TOF data and URDF data as true and publish the same, the other should be false.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-1.png" width="600"></div><br>

Add publish panel and configure topic name `ptcloudcommand`, Message Schema name `ark_msg/msg/PTCLOUDFILTER` 

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-2.png" width="600"></div><br>

Next step is we need to configure default values of pointcloud range.

Default Pointcloud Range Values- 
```
x_min=-1.0, x_max=1.0

y_min=-0.2, y_max=0.19

z_min=0.40, z_max=2.0
```

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-3.png" width="600"></div><br>

If you are seeing ground noise in map, then decrease "y_max" value by 0.01

After setting value and publishing command. It will affect value in 5-8 seconds.

<div align="center">
<br>

<p><b>Watch this video for more information</p>

<a href="https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/FAE/FAE+Kit+Demos/%5B0005%5D+Pointcloud+tuning+demo.mp4 "><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud%20tuning%20interface-tn.png" width="600"></a>
<br>

</div><br>