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

* Verification
```bash
conda activate env_isaaclab

# note: you can pass the argument "--help" to see all arguments possible.
isaacsim

# experience files can be absolute path, or relative path searched in isaacsim/apps or omni/apps
isaacsim isaacsim.exp.full.kit
```

# Isaac Lab

* 
```bash
sudo apt install git cmake build-essential
cd ~ && git clone https://github.com/isaac-sim/IsaacLab.git
cd ~/IsaacLab && ./isaaclab.sh --install
```
