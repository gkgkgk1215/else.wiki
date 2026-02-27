# ROS
Install instructions [here](http://wiki.ros.org/noetic/Installation/Ubuntu)

Since ROS Noetic is deprecated, when you `sudo apt-get update`, you might have an issue with GPG key of ROS repo.
```
sudo apt-key del F42ED6FBAB17C654
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
sudo gedit /etc/apt/sources.list.d/ros-latest.list
sudo apt-get update
```

# ROS2 (Humble for 22.04)
Install instructions [here](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html#id3)

* **DO NOT** ``sudo apt upgrade``

# ROS2 (Jazzy for 24.04)
Install instructions [here](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html#system-setup)

* **DO NOT** ``sudo apt upgrade``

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
conda create -n minho python=3.8 (for dVRK, etc)

conda install -n base -c conda-forge mamba (for mainly ROS2)
mamba install --override-channels -c conda-forge libstdcxx-ng=14 libgcc-ng=14 -y (for ROS2)
```

You can copy libraries for ROS, etc. (only for ROS, not ROS2)
```
cd /usr/lib/python3/dist-packages/
cp sip* rospkg* catkin_pkg* pypars* PyKDL* PyQt5* defusedxml Cryptodome* gnupg* yaml* _yaml* ~/anaconda3/envs/minho/lib/python3.8/site-packages/ -rf
```

Remove env:
```
conda env list
conda deactivate
conda remove -n minho --all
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
```bash
sudo snap install pycharm-community --classic
```

or

```
# 다운로드 폴더로 이동
cd ~/Downloads

# Toolbox 직접 다운로드 (URL은 최신 버전에 따라 바뀔 수 있음)
wget https://download.jetbrains.com/toolbox/jetbrains-toolbox-2.2.3.20090.tar.gz

# 압축 해제
tar -xzf jetbrains-toolbox-2.2.3.20090.tar.gz

# libfuse 설치
sudo apt update
sudo apt install libfuse2

# 실행
./jetbrains-toolbox-2.2.3.20090/jetbrains-toolbox
```

* install

```bash
# /usr/local/bin에 'pycharm'이라는 이름으로 링크 생성
sudo ln -s ~/.local/share/JetBrains/Toolbox/apps/pycharm/bin/pycharm.sh /usr/local/bin/pycharm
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


# GitHub Auth Login
```bash
sudo apt install gh
gh auth login
```


