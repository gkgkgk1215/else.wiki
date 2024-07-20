* Reference:  https://isaac-sim.github.io/IsaacLab/source/setup/installation/pip_installation.html

## Install NVIDIA Driver, CUDA

## Install PyTorch
```bash
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch-nightly -c nvidia
```

## Install Anaconda
* Create environment
```bash
conda create -n minho python=3.10
conda activate minho
```

* Verify PyTorch
```bash
import torch
print(torch.cuda.is_available())
```