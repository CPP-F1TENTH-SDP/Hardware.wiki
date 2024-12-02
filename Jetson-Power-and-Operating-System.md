# Jetson Nano
Jetson Nano Start Guide: https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit

## Power
The Jetson Nano needs a power supply of at least 5V=2A and can handle up to 5V=4A. Depending on the power supply you choose, the Jetson Nano's power inputs are either Micro USB or a DC barrel jack.

For more detailed information on power recommendations and inputs, refer to: https://forums.developer.nvidia.com/t/power-supply-considerations-for-jetson-nano-developer-kit/71637.

### Recommended Power Modes
* Micro USB: 5W
* Barrel Jack: MAXN (10W)

This page details the Jetson Nano's 2 power modes: https://docs.nvidia.com/jetson/archives/l4t-archived/l4t-3275/index.html#page/Tegra%20Linux%20Driver%20Package%20Development%20Guide/power_management_nano.html#wwpID0E0FL0HA

### Tested Voltage for MAXN Power Mode
To ensure smooth operation of the Jetson Nano, it's recommended to use a slightly higher voltage or current. During testing, an adjustable DC power supply of 24V=3A was used. The results suggest increasing the voltage slightly from 5V to 5.15V or 5.25V to avoid the "System throttled due to over-current" warning. This includes the power needed to run a keyboard and mouse. Additional testing is needed to determine the minimum voltage and current to prevent the system from throttling with no peripherals.

Additional information here: https://forums.developer.nvidia.com/t/system-throttled-due-to-over-current/158055/10

## Operating System
The original operating system provided by Nvidia is Ubuntu 18.04. However, this is slightly outdated for ROS2 Foxy, which the F1Tenth project is based on and requires Ubuntu 20.04

### Ubuntu 20.04 Install
1. Navigate to https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image and scroll down until you see "Installation".
2. Read through the requirements and download the image provided from their "Sync".
3. After the file or files are downloaded, unzip it and flash the SD card using [Rufus](https://rufus.ie/en/) or [balenaEtcher](https://etcher.balena.io/).
4. Slot the SD card back into the Jetson Nano and Ubuntu 20.04 is now installed.
5. Boot up the Jetson and run these commands:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get autoremove
```
After these steps, the Jetson Nano will be running Ubuntu 20.04 with the most up-to-date applications.

Refer to this page to manually upgrade Ubuntu 18.04 to 20.04: https://qengineering.eu/install-ubuntu-20.04-on-jetson-nano.html