* Test on Ubuntu 24.04, Jazzy, Python 3.12

# Install SDK (Python)

* Official repo: https://github.com/RainbowRobotics/rby1-ros2

```bash
sudo apt install python3-pip
conda activate minho
pip install rby1-sdk
```

# Install SDK (C++) (Failed, not completed)

* To install rb-y1 ros2 package, you need to install C++ SDK. Otherwise, several files such as "robot.h" is missing.
* Official repo: https://github.com/RainbowRobotics/rby1-ros2


```bash
conda activate minho
cd ~ && git clone --recurse-submodules http://github.com/RainbowRobotics/rby1-sdk.git && cd rby1-sdk
pip install conan
conan install . -s build_type=Release -b missing -of build
cmake --version

(For CMake >= 3.23)
cd ~/rby1-sdk
cmake --preset conan-release -D BUILD_EXAMPLES=ON
(현재 이 단계에서 에러가 남. conan preset 파일이 없다고 함. 잠깐 여기서 보류)
(우선 robot.h를 ROS2 package로 옮겨 해결해보자)

cmake --build --preset conan-release

# Install
cmake --build --preset conan-release --target install


```


# Install ROS2 package

* Official repo: https://github.com/RainbowRobotics/rby1-ros2

```bash
cd ~/ros2_ws/src
git clone https://github.com/RainbowRobotics/rby1-ros2.git
sudo apt install ros-jazzy-xacro ros-jazzy-hardware-interface ros-jazzy-moveit-msgs
cd .. & colcon build --symlink-install --packages-skip rby1_hardware rby1_bringup
(두 패키지에서 에러가 나서 우선 스킵)
```


