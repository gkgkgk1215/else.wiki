* Reference:  https://isaac-sim.github.io/IsaacLab/source/setup/installation/pip_installation.html

## Install Anaconda
* Create environment
```bash
conda create -n minho python=3.10
conda activate minho
```

## Install NVIDIA Driver, CUDA

## Install PyTorch
```bash
(testing) conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch-nightly -c nvidia
pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cu121
```

* Verify PyTorch
```bash
import torch
print(torch.cuda.is_available())
print(torch.__version__)
```

## Install Isaac Sim

* Reference:  https://docs.omniverse.nvidia.com/isaacsim/latest/installation/install_workstation.html

* It is recommended to install through Omniverse.
* "Pip" installation is not working on Ubuntu 20.04 due to the GLIBC version not matching.

## Install Isaac Lab

# Install Isaac Lab