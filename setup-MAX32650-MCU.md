# Overview
**MAX32650**<br />
The [MAX32650FTHR](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/max32650fthr.html#overview-features-and-benefits) EV kit provides a platform for evaluating the capabilities of the MAX32650 ultra-low-power memory-scalable microcontroller designed specifically for high-performance, battery-powered applications.
***
**MaximSDK**<br />
The Maxim Microcontrollers SDK (MSDK), now a part of [Analog Devices](https://www.analog.com/en/index.html), contains the necessary software and tools to develop firmware for the [MAX32xxx and MAX78xxx Microcontrollers](https://www.analog.com/en/parametricsearch/10984). That includes register and system startup files to enable low-level development for its [supported parts](https://analog-devices-msdk.github.io/msdk/USERGUIDE/#supported-parts). It also provides higher-level peripheral driver APIs (written in C) alongside various utilities, third-party libraries, Board Support Packages (BSPs), and a set of example programs for each microcontroller.

# Install MaximSDK:
Clone MaximSDK from ADI git repo for building FAE-Kit firmware.
Follow [[MAX32650|https://analog-devices-msdk.github.io/msdk/USERGUIDE/]] userguide for more details.<br />
```
https://github.com/Analog-Devices-MSDK/msdk
```
If MaximSDK is successfully built on the system, There is no need to install OpenOCD, As OpenOCD will be installed as part of its packages.<br /><br />

## OpenOCD Installation(Maxim Integrated)
If MaximSDK build is not possible then here is the manual setup for OpenOCD.<br />
***

Libraries required for OpenOCD:
```
sudo apt install libhidapi-dev
sudo apt install libusb-dev
```

OpenOCD setup:
```
git clone https://github.com/MaximIntegratedMicros/openocd.git && cd openocd/
./bootstrap
./configure --enable-cmsis-dap
make && sudo make install
```
check for openocd rules file in /etc/udev/rules.d/.<br />
If it's not available on the given path, Copy "60-openocd.rules" file to /etc/udev/rules.d/ from source repo.<br />
Reload udev rules:<br />
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```
### Flash MCU firmware using OpenOCD
Before flashing the device, Make sure programmer(Flashing device) is connected to the PCB, As shown in Figure below.<br /><br />
![pcb_jtag](https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152590090/21b07fd4-83de-4b88-936e-dc7f55293565)<br />
If MaximSDK is installed:
```
cd fae-kit/mcu-firmware/
make clean all
./flash-fw.sh
```
If MaximSDK is not built on the system, Look for omni_mec_bot.elf inside fae-kit/mcu-firmware/build/ and run below command.
```
openocd -f /usr/local/share/openocd/scripts/interface/cmsis-dap.cfg -f /usr/local/share/openocd/scripts/target/max32650.cfg  -c  "program omni_mec_bot.elf verify exit reset"
```

