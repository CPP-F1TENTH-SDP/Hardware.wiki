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
Rocker is now installed

## Running F1tenth Container with Rocker
The following command will activate the rocker environment:
```
. ~/rocker_venv/bin/activate
```

Below is an example rocker command with the f1tenth_gym_ros image being located in the Desktop directory:
```
rocker --x11 --volume .:/sim_ws/src/f1tenth_gym_ros/home/f1tenth/Desktop/f1tenth_gym_ros --name f1tenth -- f1tenth_gym_ros
```

Now source. This will allow you to run commands like *ros2 run* or *ros2 launch*:
```
source /opt/ros/foxy/setup.bash
source install/local_setup.bash
```

Test the F1tenth simulator with the following command (it might take some time to boot up the first time after startup).
```
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

If the simulator launches and you can interact with it, you're done! Everything was installed successfully!

## IMPORTANT NOTES ON ROCKER
As of Spring of 2024, rocker created containers are destroyed after they are closed. Using --nocleanup as an argument keeps the container saved BUT after the Jetson Nano is turned off or restarted, the container is completely empty. From some research, it seems like the issue lies with the --volume argument. Please see if this problem can be resolved. [Here](https://github.com/osrf/rocker) is the rocker repository again in case.

But as of right now, every new package needs to be copied into the new containers' src directory and colcon built to be able to run. The next section will touch on how to install new packages into a container.

## Installing New Packages into F1tenth Container
For this section, the wall_follow package will be used as an example of the package being copied to the container.

1.Open a new terminal and run the following command to make sure the container is running:
```
docker ps
```
or
```
docker ps -a
```

2. If the container is running, use that same terminal or a new one to run the following copy command. The layout goes as follows: docker cp [package dir (on host machine)] [name of container]:[container dir]
```
docker cp  /home/f1tenth/Desktop/wall_follow f1tenth:/sim_ws/src
```
After the package is copied, run colcon build and source after:
```
colcon build
```
```
source /opt/ros/foxy/setup.bash
source install/local_setup.bash
```

Now wall_follow should be accessible:
```
ros2 run wall_follow wall_follow
```