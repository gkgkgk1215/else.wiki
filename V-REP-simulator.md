
# Install V-REP simulator
* Download VREP version and extract: [Link](https://www.coppeliarobotics.com/downloads)
```bash
mv ~/Downloads/CoppeliaSim_Pro_V4_1_0_Ubuntu20_04 ~/VREP
echo "export COPPELIASIM_ROOT_DIR=/home/hwangmh/VREP/" >> ~/.bashrc
source ~/.bashrc
```

* Download models and scenes for dVRK
```bash
git clone https://github.com/unina-icaros/dvrk-vrep.git
cd dvrk-vrep
mv V-REP_models/ dvrk_models/ && mv dvrk_models/ ~/VREP/models/
mv V-REP_scenes/ dvrk_scenes/ && mv dvrk_scenes/ ~/VREP/scenes/
```

### Install libPlugin
```bash
git clone https://github.com/CoppeliaRobotics/libPlugin.git
cd libPlugin/
cp * ~/VREP/programming/libPlugin/ -rf
```


### Install ROS Interface
```bash
sudo apt-get install python3-pip
pip3 install xmlschema
sudo apt install xsltproc
```
```bash
cd ~/catkin_ws/src
git clone --recursive https://github.com/CoppeliaRobotics/simExtROSInterface.git sim_ros_interface
cd ~/catkin_ws && catkin build
```
