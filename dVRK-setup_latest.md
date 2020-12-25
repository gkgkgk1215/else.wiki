# Linux
* [Ubuntu 20.04 LTS (Focal Fossa)](http://releases.ubuntu.com/20.04/)
* Change update setting (Ubuntu 20.04 download and install software automatically

# ROS
* [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)

# dVRK library
* Reference: Johns Hopkins wiki for cisst/saw library

### Install Dependencies ([refer](https://github.com/jhu-cisst/cisst/wiki/Compiling-cisst-and-SAW-with-CMake#13-building-using-catkin-build-tools-for-ros))

`sudo apt-get install libxml2-dev libraw1394-dev libncurses5-dev qtcreator swig libopenigtlink-dev flite sox espeak cmake-curses-gui cmake-qt-gui libopencv-dev git subversion gfortran libcppunit-dev fluid libqt5xmlpatterns5-dev`

`sudo apt-get install qt5-default python3-catkin-tools python3-osrf-pycommon`


### Initializing your catkin workspace
```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin init
```
### Get the sources

```bash
cd ~/catkin_ws/src
git clone https://github.com/jhu-cisst/cisst-saw --recursive
git clone https://github.com/jhu-dvrk/dvrk-ros
git clone https://github.com/jhu-dvrk/dvrk-gravity-compensation
```
or you can clone from another repository, which includes the UCB settings.
```bash
cd ~/catkin_ws/src
git clone https://github.com/gkgkgk1215/cisst-saw
git clone https://github.com/gkgkgk1215/dvrk-ros
```

### Configure and build ([refer](https://github.com/jhu-cisst/cisst/wiki/Compiling-cisst-and-SAW-with-CMake#configure-and-build))
```bash
cd ~/catkin_ws
# create a profile named release with _release extension
catkin config --profile release -x _release
# switch to newly created release profile
catkin profile set release
# set default CMake build type
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
# build
catkin build
# set environment variables - MAKE SURE YOU SOURCE THE RIGHT FILE (debug vs. release)
source devel_release/setup.bash
```
### Install Firewire adapter ([refer](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Development-Environment#firewire-adapter))

# Install V-REP simulator
* Download VREP version(Pro): [Link](https://www.coppeliarobotics.com/downloads)
```bash
mv CoppeliaSim_Pro_V4_1_0_Ubuntu20_04 ~/VREP`
```

* Download models and scenes for dVRK
```bash
git clone https://github.com/unina-icaros/dvrk-vrep.git
cd dvrk-vrep
mv V-REP_models/ dvrk_models/ && mv dvrk_models/ ~/VREP/models/
mv V-REP_scenes/ dvrk_scenes/ && mv dvrk_scenes/ ~/VREP/scenes/
```

### Install ROS Interface
```bash
cd ~/catkin_ws/src
git clone --recursive https://github.com/CoppeliaRobotics/simExtROSInterface.git sim_ros_interface
cd ~/catkin_ws && catkin_build
```
