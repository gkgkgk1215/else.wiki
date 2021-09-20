* The purpose of this documentation is to set up the Franka Emika Panda as quick as possible with the required bash commands.

* For more details, please visit the following official documentations:
* Official website: [website](https://frankaemika.github.io/)
* Official documents: [documents](https://frankaemika.github.io/docs/index.html)

# IP address setting
- Both arms: 172.16.0.2 and 172.16.0.3
- Workstation: 172.16.0.1
- (common) NetMask: 255.255.255.0 (or 24)

# Install libfranka
* Remove the previous lib.
```bash
sudo apt remove "*libfranka*"
```

* Install the dependencies.
```bash
sudo apt install build-essential cmake git libpoco-dev libeigen3-dev
```

* Download the source code.
```bash
cd ~
git clone --recursive https://github.com/frankaemika/libfranka
cd libfranka
```

* Remove the enforced "Real-time" option from "robot.h"
```bash
gedit ~/libfranka/include/franka/robot.h
```
(Line 67) Modify from "RealtimeConfig::kEnforce" to "RealtimeConfig::kIgnore"

* Build
```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . -j4
```

* Test the set-up:
```bash
~/libfranka/build/examples/echo_robot_state 172.16.0.2
~/libfranka/build/examples/echo_robot_state 172.16.0.3
~/libfranka/build/examples/communication_test 172.16.0.2
~/libfranka/build/examples/communication_test 172.16.0.3
~/libfranka/build/examples/cartesian_impedance_control 172.16.0.2
~/libfranka/build/examples/cartesian_impedance_control 172.16.0.3
```

# Install ROS driver

* Create catkin workspace:
```bash
cd ~ && mkdir -p catkin_ws/src && cd catkin_ws
catkin_init_workspace src
```

* Clone the repo from GitHub:
```bash
git clone --recursive https://github.com/frankaemika/franka_ros src/franka_ros
```

* Remove the enforced "Real-time" option from "franka_control_node.yaml"
```bash
gedit ~/catkin_ws/src/franka_ros/franka_control/config/franka_control_node.yaml
```
"realtime_config: enforce" -> "realtime_config: ignore"

* Build the Catkin src:
```bash
rosdep install --from-paths src --ignore-src --rosdistro kinetic -y --skip-keys libfranka
catkin_make -DCMAKE_BUILD_TYPE=Release -DFranka_DIR:PATH=~/libfranka/build
source devel/setup.sh
```

* Test the ROS driver:

[Visualization package]
```bash
roslaunch franka_visualization franka_visualization.launch robot_ip:=172.16.0.2 load_gripper:=true
```

[Cartesian impedance package]
```bash
roslaunch franka_example_controllers cartesian_impedance_example_controller.launch robot_ip:=172.16.0.2 load_gripper:=true
```

[Control package]
```bash
roslaunch franka_control franka_control.launch robot_ip:=172.16.0.2 load_gripper:=true
```
