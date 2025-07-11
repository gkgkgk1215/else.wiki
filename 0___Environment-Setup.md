# ROS
Install instructions [here](http://wiki.ros.org/noetic/Installation/Ubuntu)

# ROS2
Install instructions [here](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html#id3)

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
conda create -n isaac python=3.10 (for Isaac Sim)
conda create -n minho python=3.8 (for dVRK, etc)
```

Add the following line to `activate.d` file:
`export PYTHONPATH=/opt/ros/noetic/lib/python3/dist-packages:/usr/lib/python3/dist-packages`

```
mkdir -p ~/anaconda3/envs/minho/etc/conda/activate.d
gedit ~/anaconda3/envs/minho/etc/conda/activate.d/env_vars.sh
```

Install dependencies for rospy, catkin
```
pip install pyyaml rospkg
```

Install PyKDL
```
sudo apt-get update
sudo apt-get install python3-pykdl  (normally, PyKDL is already installed in your system if you successfully installed ROS.)

dpkg -L python3-pykdl  (find path that the package is in)
ln -s /usr/lib/python3/dist-packages/PyKDL*.so /home/minho/anaconda3/envs/minho/lib/python3.10/site-packages/
```

For ROS Noetic, you might have an issue with GPG key of ROS repo.
```
sudo apt-key del F42ED6FBAB17C654
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
sudo gedit /etc/apt/sources.list.d/ros-latest.list
sudo apt-get update
```


(DEPRECATED) Copy libraries for ROS, etc
```
cd /usr/lib/python3/dist-packages/
cp sip* rospkg* catkin_pkg* pypars* PyKDL* PyQt5* defusedxml Cryptodome* gnupg* yaml* _yaml* ~/anaconda3/envs/minho/lib/python3.10/site-packages/ -rf
```

Remove env:
```
conda env list
conda deactivate
conda remove --name minho --all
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
export PYTHONPATH=$PYTHONPATH:/home/minho/vsprojects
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





