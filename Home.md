# Arrow SmartRover AMR Reference Design

## Proof-of-Concept Design: Autonomous Mobile Robot (AMR) with Accurate Indoor Positioning and Navigation

<br><br>

![AMR_reference_design](https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/AMR_reference_design_1200x500-New.png)

<br><br>

The Arrow SmartRover AMR reference design simplifies the development of autonomous mobile robots by providing a ready-to-use platform for testing robot navigation, object detection, collision avoidance, and indoor scene mapping capabilities. It combines ADI sensor fusion technology with Trinamic motor drivers to ensure safe and efficient movement. The software stack is built on the Robot Operating System (ROS2) framework, making it easy to integrate with existing robotics systems.

### Benefits of using the Arrow SmartRover AMR Reference Platform:

* **Accelerated development:** Provides a ready-to-use platform for developing AMRs, significantly reducing time to market.
* **Reduced costs:** Offers a cost-effective solution, providing all essential hardware and software components for AMR development.
* **Easy integration:** Based on open-source standards, streamlining integration into existing robotics systems.


## System Block Diagram
<br><br>
<img src="https://github.com/ArrowElectronics/Arrow_ADI_AMR/blob/lalitha-oruganti-patch-1/Git%20Images/System%20Block%20Diagram.jpg" width="1000" alt-text="System Block Diagram">
<br><br>



<table style="width: 100%;">
<thead>
<tr>
<th style="width: 25%;">Part Number</th>
<th style="width: 50%;">Description</th>
<th style="width: 25%;">Datasheet</th>
</tr>
</thead>
<tbody>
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
</tbody>
</table>



### Sensors

| Part Number             | Description                                          | Datasheet            |
|-------------------------|------------------------------------------------------|----------------------|
| [Eval-ADTF3175D-NXZ](https://www.arrow.com/en/products/eval-adtf3175d-nxz/analog-devices) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Time of Flight Evaluation Kit  | [Learn More](https://www.arrow.com/en/products/eval-adtf3175d-nxz/analog-devices) |
| [ADIS16470](https://www.arrow.com/en/products/adis16470amlzx/analog-devices) | Wide Dynamic Range, Miniature MEMs IMU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Download](https://static6.arrow.com/aropdfconversion/b943ef96d142b2ec56fb55beb57e4100a0b9ef9a/adis16470.pdf) |
| [ADT7301](https://www.arrow.com/en/products/search?cat=&q=ADT7301&r=true) | MicroPower Digital Temperature Sensor | [Download](https://static6.arrow.com/aropdfconversion/c552bc18e4375096db6506e428d3f5df5b681f86/450080536944672adt7301.pdf) |


### Motion Control

| Part Number             | Description                                          | Datasheet            |
|-------------------------|------------------------------------------------------|----------------------|
| [TMC5240](https://www.arrow.com/en/products/tmc5240atj/analog-devices) | Smart Integrated Stepper Driver and Controller &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Download](https://static6.arrow.com/aropdfconversion/aed28f90546521d5c7e088bff36cc2e9deeebc66/tmc5240_datasheet_rev_0.pdf)  |
| [QSH4218-51-10-049-10K](https://www.arrow.com/en/products/qsh4218-51-10-049-10k/analog-devices) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | NEMA 17 stepper motor  | [Download](https://static6.arrow.com/aropdfconversion/f331a3609cbb2434bfd436d330d1add2aef5249d/qsh4218-x-10k_datasheet_rev1.40.pdf) |


### Power

| Part Number             | Description                                          | Datasheet            |
|-------------------------|------------------------------------------------------|----------------------|
| [MAX25302](https://www.arrow.com/en/products/search?q=MAX25302&r=true) | Low Noise LDO Linear Regulators | [Download](https://static6.arrow.com/aropdfconversion/e6182bc02860a66c96530501d7a2341690909ac8/max25302a-max25302b.pdf) |
| [LTC7805](https://www.arrow.com/en/products/search?cat=&q=LTC7805&r=true) | Low I<sub>Q</sub>, Synchronous Step-Down Controller &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | [Download](https://static6.arrow.com/aropdfconversion/3b7d5c76be95e1b23d3bdfb1a92781b741065dcb/ltc7805.pdf) |
| [ADT7301](https://www.arrow.com/en/products/search?cat=&q=ADT7301&r=true) | Ideal Diode Controller | [Download](https://static6.arrow.com/aropdfconversion/4532bf12831d4d30cab4098e3675556555711fa7/ltc4359.pdf) |