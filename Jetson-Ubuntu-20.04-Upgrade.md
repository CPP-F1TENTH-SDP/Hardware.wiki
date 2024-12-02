## Operating System
The original operating system provided by Nvidia is Ubuntu 18.04. However, this is slightly outdated for ROS2 Foxy, which the F1Tenth project is based on and requires Ubuntu 20.04

Password: _**jetson**_

## Ubuntu 20.04 Install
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