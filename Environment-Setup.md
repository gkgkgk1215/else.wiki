# Graphics Driver (confirmed in Ubuntu 20.04)
```
sudo ubuntu-drivers autoinstall
```

# Virtual Env
```bash
sudo apt-get install python-pip
pip install --user virtualenv
sudo apt-get install python3-pip
pip3 install --user virtualenv
virtualenv ~/venv
```
in Ubuntu 20.04 (Focal Fossa)
```
sudo apt install python3-virtualenv
```

# OpenCV (deprecated)
* The following install commands should be done inside the virtual environment to prevent collision with ROS package.
* Please be careful to use 'sudo' as it targets the path '/usr/bin' or '/usr/local/bin', not virtual environment.
```bash
which pip
~/venv/bin/pip install opencv-python
~/venv/bin/pip install opencv-contrib-python
```
* Check if the installed OpenCV is working
```bash
python
import cv2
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
sudo snap install [pycharm-professional|pycharm-community] --classic
```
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

# Else
* MATLAB