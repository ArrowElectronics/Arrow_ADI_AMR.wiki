# Install MaximSDK:
Clone MaximSDK from ADI git repo for building FAE-Kit firmware.<br />
```
https://github.com/Analog-Devices-MSDK/msdk
```
![pcb_jtag](https://github.com/ArrowElectronics/Arrow_ADI_AMR/assets/152590090/b37bf77c-4c35-49d1-a7d0-bf6e8d210503)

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
If not available then copy 60-openocd.rules to /etc/udev/rules.d/ from source repo.<br />
Reload udev rules:<br />
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```
### Flash MCU firmware using OpenOCD

If MaximSDK is installed:
```
cd fae-kit/mcu-firmware/
make clean all
./flash-fw.sh
```
Look for omni_mec_bot.elf inside fae-kit/mcu-firmware/build/
```
openocd -f interface/cmsis-dap.cfg -f target/max32650.cfg  -c  "program omni_mec_bot.elf verify exit reset"
```

