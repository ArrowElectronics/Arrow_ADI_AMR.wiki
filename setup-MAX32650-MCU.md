# How to build firmware using MaximSDK

## OpenOCD Installation(Maxim Integrated)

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

Clone FAE-Kit repo and build firmware using MaximSDK.<br />
Look for omni_mec_bot.elf inside fae-kit/mcu-firmware/build/
```
openocd -f interface/cmsis-dap.cfg -f target/max32650.cfg  -c  "program omni_mec_bot.elf verify exit reset"
```

