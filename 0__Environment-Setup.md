# Graphics Driver (confirmed in Ubuntu 20.04)
Check the recommended drivers
```
ubuntu-drivers devices
sudo apt-get install nvidia-driver-470
```

or

```
sudo apt-get update
sudo ubuntu-drivers autoinstall
```

# ROS
Install instructions [here](http://wiki.ros.org/noetic/Installation/Ubuntu)

# Anaconda Install
Download shell script in the official [webpage](https://www.anaconda.com/products/individual)
```bash
cd ~/Downloads
chmod +x Anaconda3-2020.11-Linux-x86_64.sh
mv Anaconda3-2020.11-Linux-x86_64.sh ~/
cd ~/
./Anaconda3-2020.11-Linux-x86_64.sh
```
Create conda environment (Don't run this line if you want to install DeepLabCut since it create another env.)
```
conda create -n hwangmh python=3.7
```
Copy libraries for ROS (dVRK)
```
cd /lib/python3/dist-packages/
cp sip* rospkg* catkin_pkg* pypars* yaml* ~/anaconda3/envs/hwangmh/lib/python3.7/site-packages/ -rf
```

# PyCharm
* The easiest way to install is,
```bash
sudo add-apt-repository ppa:mystic-mirage/pycharm
sudo apt-get update
sudo apt-get install pycharm-community
```
or official way to install is,
```
sudo snap install pycharm-community --classic
```

# Virtual Env (Deprecated)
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