## Updating and Downloading Tools
**Update the System**
```
sudo apt update
sudo apt upgrade
````

**Installing Gedit (Text Editor)**
```
sudo apt install gedit
```

**Installing VIM (More Advanced Text Editor)**
```
sudo apt install vim
```


## Docker
Docker is already preinstalled with the NVIDIA JetPack SDK (which came with the image). From previous installs, it also seems like nvidia-docker2 also comes with the JetPack SDK. But just in case [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) is the install guide.

But what needs to be installed is [rocker](https://github.com/osrf/rocker). This is a tool used to run Docker images and is used here for GUI forwarding. The F1tenth simulator will not work without it.