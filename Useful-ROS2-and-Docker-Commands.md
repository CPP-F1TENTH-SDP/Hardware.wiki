## ROS2 Commands
**Colcon (After Colcon, sourcing maybe needed again)**
```
colcon build
```

**Sourcing (Need to do this to use ros2 commands)**
```
source /opt/ros/foxy/setup.bash
source install/local_setup.bash
```

**Ros2 Run**
```
ros2 run [package][node]
```
```
ros2 run wall_follow wall_follow
```

Ros2 Launch Sim
```
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

## Docker Commands
**Rocker Container Start Up**
```
. ~/rocker_venv/bin/activate
```
```
rocker --x11 --volume .:/sim_ws/src/f1tenth_gym_ros/home/f1tenth/Desktop/f1tenth_gym_ros --name f1tenth --image-name f1tenth_gym_ros -- f1tenth_gym_ros
```

**Check Docker Containers (First one checks running containers and seconds shows all containers)**
```
docker ps
```
```
docker ps -a
```

**Build Docker Image**
```
docker build [docker image name]
```

**Copy files from Host Machine to Docker Container**
```
docker cp [Host Dir of File] [name of id or container]:[Dir of Container]
```

**Start and Stop Container**
```
docker start [container name or id]
```
```
docker stop [container name or id]
```

**Access running Docker container through a new terminal**
```
docker exec -it [container name or id] bash
```
```
docker exec -it f1tenth bash
```

**Running a docker container WITHOUT rocker***
```
docker run --name [name of container] -it [docker image]
```
```
docker run -it [docker image]
```

**Tmux-For multiple terminal**
```
tmux
```
[Here](https://tmuxcheatsheet.com/) is the tmux cheat sheet.
