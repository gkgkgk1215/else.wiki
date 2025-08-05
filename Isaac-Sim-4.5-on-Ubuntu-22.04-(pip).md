# Isaac Sim

* Reference:  https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/pip_installation.html

* Install Isaac Sim 4.5
```bash
conda create -n env_isaaclab python=3.10
conda activate env_isaaclab

pip install torch==2.7.0 torchvision==0.22.0 --index-url https://download.pytorch.org/whl/cu128

pip install --upgrade pip

pip install 'isaacsim[all,extscache]==4.5.0' --extra-index-url https://pypi.nvidia.com
```

* The installation path can be queried with the command ```pip show isaacsim```.

* Verification
```bash
conda activate env_isaaclab

# note: you can pass the argument "--help" to see all arguments possible.
isaacsim

# experience files can be absolute path, or relative path searched in isaacsim/apps or omni/apps
isaacsim isaacsim.exp.full.kit
```

# Isaac Lab

* Installation
```bash
sudo apt install git cmake build-essential
cd ~ && git clone https://github.com/isaac-sim/IsaacLab.git
cd ~/IsaacLab && ./isaaclab.sh --install
```

* Verification
```bash
# Option 1: Using the isaaclab.sh executable
# note: this works for both the bundled python and the virtual environment
./isaaclab.sh -p scripts/tutorials/00_sim/create_empty.py

# Option 2: Using python in your virtual environment
python scripts/tutorials/00_sim/create_empty.py
```

* Train your robot
```bash
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Ant-v0 --headless
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task=Isaac-Velocity-Rough-Anymal-C-v0 --headless
```

# Orbitsurgical

* Reference:  https://github.com/orbit-surgical/orbit-surgical

* Add the following lines to ".bashrc"
```bash
# Set the IsaacLab_PATH environment variable to point to your Isaac Lab installation directory
export IsaacLab_PATH="${HOME}/IsaacLab"
```

* Installation
```bash
cd ~ && git clone https://github.com/orbit-surgical/orbit-surgical
cd orbit-surgical && ./orbitsurgical.sh
```