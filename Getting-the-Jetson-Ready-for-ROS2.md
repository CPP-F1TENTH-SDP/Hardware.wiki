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
These are both very useful text editors. They will be helpful when editing code, writing bash scripts, etc.

To open these files with gedit:
```
gedit file1.txt
```
To open a file with vim:
```
vim file1.txt
```


## Setting Up F1Tenth Docker Image
```
git clone https://github.com/f1tenth/f1tenth_gym_ros
```
```
cd f1tenth_gym_ros
```
```
docker build -t f1tenth_gym_ros -f Dockerfile .
```



## Docker and Rocker
Docker is already preinstalled with the NVIDIA JetPack SDK (which came with the image). From previous installs, it also seems like nvidia-docker2 also comes with the JetPack SDK. But just in case [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) is the install guide.

But what needs to be installed is [rocker](https://github.com/osrf/rocker). This is a tool used to run Docker images and is used here for GUI forwarding. The F1tenth simulator will not work without it.

**Installing Rocker**
1. Run the following command
```
sudo apt-get install python3-venv
```
⚠️ If python3-venv is not being installed try:
```
sudo apt-get update
```
```
sudo apt-get install libpython3-dev
```
```
sudo apt-get install python3-venv
```
2. After python3-venv is installed, run the following:
```
mkdir -p ~/rocker_venv
python3 -m venv ~/rocker_venv
cd ~/rocker_venv
. ~/rocker_venv/bin/activate
pip install wheel
pip install git+https://github.com/osrf/rocker.git
```