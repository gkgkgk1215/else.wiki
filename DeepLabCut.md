[Official webpage](http://www.mousemotorlab.org/deeplabcut)

[GitHub](https://github.com/DeepLabCut/DeepLabCut)

DeepLabCut is compatible with Python 3.7 !!

1. Install Anaconda, NVIDIA driver, CUDA
2. clone repo
```bash
git clone https://github.com/DeepLabCut/DeepLabCut.git
```
3. create conda environments
```bash
cd ~/pycharmprojects/DeepLabCut/codna-environments/
conda env create -f DLC-CPU.yaml
or
conda env create -f DLC-GPU.yaml
```
4. test with DLC GUI
```bash
import deeplabcut
deeplabcut.launch_dlc()
```