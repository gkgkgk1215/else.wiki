### CUDA install

* Check compatibility:  https://docs.nvidia.com/deploy/cuda-compatibility/#minor-version-compatibility
* Select CUDA Version that fits your graphics driver and download it.
* Use binary install as .deb automatically install the new graphics driver which we do not want to. 
* For both the SRI desktop and laptop (ASUS ROG GU603ZX with NVIDIA Geforce 3080 Ti), Cuda 11.0 is compatible: https://developer.nvidia.com/cuda-11.0-download-archive


* Stop lightdm (GUI) and login to console (Ctrl+Alt+F1)

```bash
sudo service lightdm stop
```

* Remove previous CUDA before installation
```bash
sudo apt-get --purge remove 'cuda*'
sudo apt-get autoremove --purge 'cuda*'
```

* Go to the download path and run.
```bash
chmod +x cuda_9.0.176_384.81_linux.run
sudo ./cuda_9.0.176_384.81_linux.run
```

* Follow guidelines of CUDA installer
* **Select 'No' when asked to install the graphics driver.**


* Edit .bashrc

```bash
export PATH=$PATH:/usr/local/cuda-9.0
export PATH=$PATH:/usr/local/cuda-9.0/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-9.0/lib64 
```

### Verify CUDA
```bash
git clone https://github.com/NVIDIA/cuda-samples
cd ~/cuda-samples/Samples/0_Introduction/asyncAPI/
make
./asyncAPI
```

* Successfully installed if you can see the below messages.

```bash
[./asyncAPI] - Starting...
GPU Device 0: "Ampere" with compute capability 8.6

CUDA device [NVIDIA GeForce RTX 3080 Ti Laptop GPU]
time spent executing by the GPU: 11.00
time spent by CPU in CUDA calls: 5.32
CPU executed 90042 iterations while waiting for GPU to finish
```

* or just type `nvcc --version' or `nvidia-smi`

* Change configuration of "Software & Updates"
