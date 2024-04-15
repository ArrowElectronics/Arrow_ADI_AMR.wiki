# Arrow SmartRover AMR Reference Design

## Proof-of-Concept Design: Autonomous Mobile Robot (AMR) with Accurate Indoor Positioning and Navigation

<br><br>

![AMR_reference_design](https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/AMR_reference_design_1200x500blue-.png?raw=true)

<br><br>

The Arrow SmartRover AMR reference design simplifies the development of autonomous mobile robots by providing a ready-to-use platform for testing robot navigation, object detection, collision avoidance, and indoor scene mapping capabilities. It combines ADI sensor fusion technology with Trinamic motor drivers to ensure safe and efficient movement. The software stack is built on the Robot Operating System (ROS2) framework, making it easy to integrate with existing robotics systems.

### Benefits of using the Arrow SmartRover AMR Reference Platform:

* **Accelerated development:** Provides a ready-to-use platform for developing AMRs, significantly reducing time to market.
* **Reduced costs:** Offers a cost-effective solution, providing all essential hardware and software components for AMR development.
* **Easy integration:** Based on open-source standards, streamlining integration into existing robotics systems.

<br><br>
<div align="center">
<a href="https://eic-adi.s3.us-east-2.amazonaws.com/EIC-ADI/Demo+videos/FAE/Arrow+SmartRover+AMR+Reference+Design+_Jan31.mp4" target="_blank"><img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/AMR%20Smartrover%20Thumbnail_New.jpg" width="700" alt-text="AMR SmartRover"></a>
</div>
<br><br>



## System Block Diagram
<br><br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/System%20Block%20Diagram.jpg" width="1000" alt-text="System Block Diagram">
<br><br>

<table>
<thead>
<tr>
<th><h3>Part Number</h3><br></th>
<th><h3>Description</h3><br></th>
<th><h3>Datasheet</h3><br></th>
</tr>
</thead>
<tbody>
<!-- Processing -->
<tr>
<td colspan="3" style="text-align: center; background-color: #f2f2f2;" align="center"><h3>Processing</h3><br></td>
</tr>
<tr>
<td style="width: 25%;"><a href="https://www.arrow.com/en/products/945-13766-0007-000/nvidia">945-13766-0007-000</a><br><b>Kit for IN, TW Regions</b>
</td>
<td style="width: 50%;" rowspan="3">NVIDIA® Jetson Orin™ Nano Developer Kit</td>
<td style="width: 25%;" rowspan="3"><a href="https://static6.arrow.com/aropdfconversion/c86fa1f5ba62313c39be3db382525230e675c8b/jetson-orin-datasheet-nano-developer-kit-2659382-r3.pdf">Download</a></td>
</tr>
<tr>
<td style="width: 25%;"><a href="https://www.arrow.com/en/products/945-13766-0007-000/nvidia">945-13766-0000-000</a><br><b>Kit for US, CA, CN, JP, PH Regions</b></td>
</tr>
<tr>
<td style="width: 25%;"><a href="https://www.arrow.com/en/products/945-13766-0005-000/nvidia">945-13766-0005-000</a><br> <b>Kit for EU, UK, RS, SG, VN, HK, KR, MY, IL Regions</b></td>
</tr>
<tr>
<td style="width: 25%;"><a href="https://www.arrow.com/en/products/rb5-vision-kit/thundercomm">RB5 VISION KIT</a></td>
<td style="width: 50%;">Qualcomm® QRB5165 SoC for IoT</td>
<td style="width: 25%;"><a href="https://static6.arrow.com/aropdfconversion/4b2282577da8a59a20445f163c5407f07d15694b/pgurl_8a3a6c19-9bf5-4dfa-b990-58dbdc943e8b.pdf">Download</a></td>
</tr>
<tr>
<td style="width: 25%;"><a href="https://www.arrow.com/en/products/search?cat=&amp;q=MAX32650&amp;r=true">MAX32650</a></td>
<td style="width: 50%;">Ultra-Low-Power Analog Devices Arm® Cortex®-M4 with FPU-Based MCU</td>
<td style="width: 25%;"><a href="https://static6.arrow.com/aropdfconversion/68d19c60a77d9409a09665c9d3ecde47bf4c0fbb/max32650-max32652.pdf">Download</a></td>
</tr>
<!-- Sensors -->
<tr>
<td colspan="3" style="text-align: center; background-color: #f2f2f2;" align="center"><h3>Sensors</h3><br></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/eval-adtf3175d-nxz/analog-devices">Eval-ADTF3175D-NXZ</a></td>
<td>Time of Flight Evaluation Kit</td>
<td><a href="https://www.arrow.com/en/products/eval-adtf3175d-nxz/analog-devices">Learn More</a></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/adis16470amlzx/analog-devices">ADIS16470</a></td>
<td>Wide Dynamic Range, Miniature MEMs IMU</td>
<td><a href="https://static6.arrow.com/aropdfconversion/b943ef96d142b2ec56fb55beb57e4100a0b9ef9a/adis16470.pdf">Download</a></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/search?cat=&q=ADT7301&r=true">ADT7301</a></td>
<td>MicroPower Digital Temperature Sensor</td>
<td><a href="https://static6.arrow.com/aropdfconversion/c552bc18e4375096db6506e428d3f5df5b681f86/450080536944672adt7301.pdf">Download</a></td>
</tr>
<!-- Motion Control -->
<tr>
<td colspan="3" style="text-align: center; background-color: #f2f2f2;" align="center"><h3>Motion Control</h3><br></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/tmc5240atj/analog-devices">TMC5240</a></td>
<td>Smart Integrated Stepper Driver and Controller</td>
<td><a href="https://static6.arrow.com/aropdfconversion/aed28f90546521d5c7e088bff36cc2e9deeebc66/tmc5240_datasheet_rev_0.pdf">Download</a></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/qsh4218-51-10-049-10k/analog-devices">QSH4218-51-10-049-10K</a></td>
<td>NEMA 17 stepper motor</td>
<td><a href="https://static6.arrow.com/aropdfconversion/f331a3609cbb2434bfd436d330d1add2aef5249d/qsh4218-x-10k_datasheet_rev1.40.pdf">Download</a></td>
</tr>

<!-- Power -->
<tr>
<td colspan="3" style="text-align: center; background-color: #f2f2f2;" align="center"><h3>Power</h3><br></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/search?q=MAX25302&r=true">MAX25302</a></td>
<td>Low Noise LDO Linear Regulators</td>
<td><a href="https://static6.arrow.com/aropdfconversion/e6182bc02860a66c96530501d7a2341690909ac8/max25302a-max25302b.pdf">Download</a></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/search?cat=&q=LTC7805&r=true">LTC7805</a></td>
<td>Low I<sub>Q</sub>, Synchronous Step-Down Controller</td>
<td><a href="https://static6.arrow.com/aropdfconversion/3b7d5c76be95e1b23d3bdfb1a92781b741065dcb/ltc7805.pdf">Download</a></td>
</tr>
<tr>
<td><a href="https://www.arrow.com/en/products/ltc4359hdcbtrmpbf/analog-devices?region=europe&utm_source=FindChips&utm_medium=Aggregator&utm_term=InvListing-Product&utm_content=Arrow-Region&utm_campaign=FindChips-2023">LTC4359</a></td>
<td>Ideal Diode Controller</td>
<td><a href="https://static6.arrow.com/aropdfconversion/4532bf12831d4d30cab4098e3675556555711fa7/ltc4359.pdf">Download</a></td>
</tr>
</tbody>
</table>
