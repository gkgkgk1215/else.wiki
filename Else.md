# catkin build
```
sudo apt install python3-catkin-tools python3-osrf-pycommon
```

# Install Open3D
* Easiest way to install open3d
```bash
pip install open3d
```

* Easiest way to install cmake (not tested)
```bash
sudo snap install cmake --classic
```

* [Update Cmake](https://cmake.org/download/)

Download shell script from the website and run.

chmod +x /opt/cmake-3.*your_version*.sh (chmod makes the script executable)

sudo bash /opt/cmake-3.*your_version.sh* (you'll need to press y twice)

The script installs to /opt/cmake-3.*your_version* so in order to get the cmake command, make a symbolic link:

sudo ln -s /opt/cmake-3.*your_version*/bin/* /usr/local/bin

Test your results with cmake --version

* [Open3D from source](http://www.open3d.org/docs/release/compilation.html#ubuntu-macos)


# Virtual Env (deprecated)
In Ubuntu <20.04
```bash
sudo apt-get install python-pip
pip install --user virtualenv
sudo apt-get install python3-pip
pip3 install --user virtualenv
virtualenv ~/venv
```
In Ubuntu 20.04 (Focal Fossa),
```
sudo apt install python3-virtualenv
```

If you want to install both Python2 and Python3 in virtualenv, there's a trick.
```
virtualenv venv --python=python
virtualenv venv --python=python3
virtualenv venv2 --python=python3
virtualenv venv2 --python=python
```
Just copy binary files in venv2/bin/pythonx to venv/bin/pythonx.


# OpenCV (deprecated)
* For Ubuntu 16.04,
* The following install commands should be done inside the virtual environment to prevent collision with ROS package.
* Please be careful to use 'sudo' as it targets the path '/usr/bin' or '/usr/local/bin', not virtual environment.
```bash
which pip
~/venv/bin/pip install opencv-python
~/venv/bin/pip install opencv-contrib-python
```
* For Ubuntu 20.04, just copy "cv2 library" file from '/usr/lib/python3/dist-packages' to your virtual environment folder, otherwise it gives errors.

* Check if the installed OpenCV is working
```bash
python
import cv2
```
* There might be a confliction problem of qt lib with the existing one. It can be easily solved by removing 'qt' directory.
```bash
cd /venv/lib/python3.8/site-packages/cv2
rm qt -rf
```

# Install pip for python2
```bash
sudo apt update
sudo apt-get install python2
curl https://bootstrap.pypa.io/get-pip.py --output get-pip.py
sudo python2 get-pip.py
```
Reference: [Link](https://linuxize.com/post/how-to-install-pip-on-ubuntu-20.04/)

# Resolve time difference between Ubuntu and Windows
```
timedatectl set-local-rtc 1
```
Reference: [Link](http://www.webupd8.org/2014/09/dual-boot-fix-time-differences-between.html)

# Simple Screen Recorder
```bash
sudo add-apt-repository ppa:maarten-baert/simplescreenrecorder
sudo apt-get update
sudo apt-get install simplescreenrecorder
```
# Kolour Paint
```bash
sudo apt-get update
sudo apt-get install kolourpaint4
```
# 2x2 workspace (for Ubuntu 20.04)
```bash
sudo apt-get install gnome-tweak-tool
sudo apt install chrome-gnome-shell
```
Install [GNOME Shell Extensions](https://extensions.gnome.org/extension/1485/workspace-matrix/)

# Video player codec install
Install [codec](https://linuxhint.com/install_multimedia_codecs_ubuntu/)
```bash
sudo apt-get update
sudo apt install ubuntu-restricted-extras
```

# Else
* MATLAB

# Install ros_numpy module
```bash
sudo apt-get install ros-noetic-numpy
```

# dpkg locked by another process

```bash
sudo killall apt apt-get
sudo rm /var/lib/apt/lists/lock
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock*

lsof /var/lib/dpkg/lock
ps cax | grep PID
sudo dpkg --configure -a
```

# Bluetooth Mouse Lag

```bash
sudo apt-get install blueman bluez-utils bluez bluetooth
sudo /etc/init.d/bluetooth restart
```

* Assume that no connections are made/paired/stored in **/var/lib/bluetooth**
* Temporarily remove all hacks/whatever described in this thread.
* Reboot
* Your /sys/kernel/debug/bluetooth/hci0/conn_* parameters should (be restored to) look like (at the time of writing this [Linux 16.04.6]):
```
conn_latency: 0
conn_max_interval: 40
conn_min_interval: 24
```
* Command the following line to modify minimal inverval
`# echo 6 > /sys/kernel/debug/bluetooth/hci0/conn_min_interval`
* **Pair/Trust/Connect** as usual
* That's it!

* Now look in **/var/lib/bluetooth/XX:XX:XX:XX:XX:XX/ZZ:ZZ:ZZ:ZZ:ZZ:ZZ/info file**. It should contain interesting section:
```
...
[ConnectionParameters]
MinInterval=6
MaxInterval=9
Latency=44
Timeout=216
...
```
* If it doesn't, let's copy and paste it and reboot.
* [Reference](https://bbs.archlinux.org/viewtopic.php?pid=1860951#p1860951)