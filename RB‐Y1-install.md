* Test on Ubuntu 24.04, Jazzy, Python 3.12

# Install SDK

* Official repo: https://github.com/RainbowRobotics/rby1-ros2

```bash
sudo apt install python3-pip
conda activate minho
pip install rby1-sdk
```

# Install ROS2 package

* Official repo: https://github.com/RainbowRobotics/rby1-ros2

```bash
cd ~/ros2_ws/src
git clone https://github.com/RainbowRobotics/rby1-ros2.git
sudo apt install ros-jazzy-xacro ros-jazzy-hardware-interface ros-jazzy-moveit-msgs
cd .. & colcon build --symlink-install
```


