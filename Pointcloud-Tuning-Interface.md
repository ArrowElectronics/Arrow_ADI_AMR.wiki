# Pointcloud Tuning Interface 

This interface is used for removing ground noise.

If you need to tune the pointcloud as per ToF position at AMR. Kindly follow below steps.

To start the Pointcloud tuning we have to enable the TOF data and URDF data as true and publish the same, other should be false.

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-1.png" width="600"></div><br>

Add Publish panel and configure Topic name 'ptcloudcommand' , Message Schema name 'ark_msg/msg/PTCLOUDFILTER' 

<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-2.png" width="600"></div><br>

Next step is We need to configure default values of  Pointcloud range.

Default Point cloud Range Values- 

x_min=-1.0, x_max=1.0 ,


<br><div align="center"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/Pointcloud-2.png" width="600"></div><br>
