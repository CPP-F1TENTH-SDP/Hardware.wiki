## Getting Started
All the information that is going to be covered on how to set up the Jetson Nano Developer Kit for the first time can be found on [Nvidia's Website](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit). But most of the information you need should be covered here.

### Components that are needed:
1. Jetson Nano Developer Kit
2. Micro-USB (5W) or Barrel Jack Connector (10W) for Power Supply
   *  NOTE: If you use 5W mode with the micro-USB, the jetson will disable two of the CPU cores AND GPU cores
3. Minimum 32 GB UHS-1 micro-SD card for boot and storage
4. Monitor (HDMI or DisplayPort)
5. Mouse and Keyboard
6. Ethernet Connection (Optional)
7. Micro-SD card reader (if your computer does not have a microSD slot)

### Writing the Image to the microSD Card
1. [Download](https://developer.nvidia.com/jetson-nano-sd-card-image) the Image
2. Write your image into the microSD. 
   * [Click Here](https://github.com/CPP-F1TENTH-SDP/Hardware/wiki/Write-Image-for-Windows) for Windows
   * [Click Here](https://github.com/CPP-F1TENTH-SDP/Hardware/wiki/Write-Image-for-MACOS) for MacOS
   * [Click Here](https://github.com/CPP-F1TENTH-SDP/Hardware/wiki/Write-Image-for-LINUX) for Linux

### Initial Setup
1. Insert the microSD card with the image already written on into the Nano's slot
2. Plug in HDMI/Display Port cable
3. Plug in the Mouse and Keyboard
4. Plug in Micro-USB/Barrel Jack Connector
   * NOTE: There is a jumper near the Barrel Jack Connector, if you are going to be using the Barrel Jack for power, make sure pin J48 has that jumper on both pins. This makes the Jetson Nano get power from the Barrel Jack instead of the micro-USB port.  
5. A green LED should turn on next to the Micro-USB port
6. A prompt should pop up asking for some basic set-up information. Get that all finished and you should be greeted by the Nvidia Jetson Nano Desktop (Ubuntu 18.04).



