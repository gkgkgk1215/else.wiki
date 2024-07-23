# Graphics Driver
* My laptop: ASUS ROG GU603ZX uses NVIDIA Geforce 3080 Ti

* Search suitable version of linux drivers on the NVIDA webpage

* **(Caution) apt installer includes CUDA 12.2 version, not officially supported by PyTorch**

* Binary installer is recommended for the use of PyTorch

* For ASUS laptop (Rtx 3080 ti), download "NVIDIA-Linux-x86_64-535.183.01.run"

* 535 supports RTX 3080 ti (laptop) driver:

```bash
sudo apt-get install nvidia-driver-535
```

* "apt installer" includes CUDA installation. CUDA 12.2 is included in 535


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
conda create -n minho python=3.8 (deprecated)
conda create -n minho python=3.10 (for Isaac Sim)
```
Copy libraries for ROS, etc
```
cd /usr/lib/python3/dist-packages/
cp sip* rospkg* catkin_pkg* pypars* yaml* PyKDL* PyQt5* defusedxml Cryptodome* gnupg* ~/anaconda3/envs/minho/lib/python3.10/site-packages/ -rf
```

# VS Code
* Download .deb files from the website:  https://code.visualstudio.com/download

```bash
cd ~/Downloads
sudo dpkg -i code_1.91.1-1720564633_amd64.deb
```

* Install Extensions:  Python, etc
* Select interpreter using Ctrl+Shift+P (Command Palette)

* Add environment variables to .bash file
```bash
export PYTHONPATH=$PYTHONPATH:/home/minho/pythonprojects
```

# PyCharm
```
sudo snap install pycharm-community --classic
```

# QT creator ros
```bash
sudo apt purge qtcreator
```

* Download offline installer:
https://ros-qtc-plugin.readthedocs.io/en/latest/_source/How-to-Install-Users.html

https://www.dropbox.com/scl/fi/jxvmrnwrc4sbq4zegjeeo/qtcreator-ros-bionic-latest-offline-installer.run?rlkey=mllsy3igb6xrrg9qs49josnxg&dl=0

Right click above the file -- Permissions -- Allow executing files as program

Double click and complete the installer

```bash
echo 'export PATH=$PATH:/home/surglab/QtCreator/latest/bin' >> ~/.bashrc
```

* ROS Workspace in QtCreator

Reference:  https://ola-page.tistory.com/43

New Project -- Other Project -- ROS Workspace -- Choose

Name: minho,  Build System: CatkinMake,  Workspace Path: /home/minho/catkin_ws -- Next -- Finish





