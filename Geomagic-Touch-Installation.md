# Linux Version
* [Ubuntu 18.04.5 LTS (Bionic Beaver)](https://releases.ubuntu.com/18.04.5/)

# Download Drivers
* [Software from official website](https://support.3dsystems.com/s/article/OpenHaptics-for-Linux-Developer-Edition-v34?language=en_US)
* [My Dropbox](https://www.dropbox.com/sh/je9ijq1ujvkwi0i/AAC4V3TF5oo6Ghe4sEUBFdT_a?dl=0)

### Touch Device Driver
* Please read "Installation+Instructions"
* Faster way:
```bash
sudo cp ~/TouchDriver2019_2_15_Linux/TouchDriver2019_2_14/bin/* /usr/bin
sudo cp ~/TouchDriver2019_2_15_Linux/TouchDriver2019_2_14/usr/lib/* /usr/lib
```

* Install QT and create a directory to configure:
```bash
sudo apt-get update
sudo apt-get install qt5-default
sudo mkdir /usr/share/3DSystems/config -p
```

* Add the following line to the end of ".bash":
```bash
export GTDD_HOME=/usr/share/3DSystems
```

* Check the environmental variable:
```bash
source ~/.bashrc && echo $GTDD_HOME
```

* Logout and login again for the environmental variable to take effect use the command:
```bash
gnome-session-quit
```

* Set permission so the folder is accessible to all users.
```bash
sudo chmod 777 /usr/share/3DSystems/config
```

* Connect the Haptic Device. Use this script to find out which port has been assigned to the device:
```bash
bash ~/TouchDriver2019_2_15_Linux/TouchDriver2019_2_14/ListUSBHapticDevices
```

* Set permission to the port
```bash
sudo chmod 777 /dev/ttyACM0 (ACM1, ACM2, ACM3, etc)
```


### Openhaptics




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
