# Notes

* Search suitable version of linux drivers on the NVIDA webpage

* **(Caution) apt installer includes CUDA, but not officially supported by PyTorch**

* Binary installer is recommended for the use of PyTorch

* For RTX 5090 in Ubuntu 24.04.3, working binary is "NVIDIA-Linux-x86_64-570.195.03.run"
  --> This driver is unstable and causes a critical issue of sudden blackout
  --> This is known to be compatible and stable version: Driver Version: 550.90.12
  --> 550.90.12는 현재의 커널 버전 (6.14)와 맞지 않아. 커널을 다운그레이드. 하지만 에러가 발생. Ubuntu 24.04.3은 커널이 6.14임.
  --> 결국 Ubuntu 24.04 (Kernel 6.8)을 재설치함.
  --> (실패) 550.90.12 + Ubuntu 24.04 (Kernel 6.8)
  --> 580 + Ubuntu 24.04.2 (Kernel 6.14)


```bash
# 1. PPA 추가
sudo add-apt-repository ppa:graphics-drivers/ppa -y
sudo apt update

# 2. 550.90.12 드라이버 설치
sudo apt install nvidia-driver-550

# optional (CUDA reinstall with proper version)
sudo /usr/local/cuda/bin/cuda-uninstaller
sudo rm -rf /usr/local/cuda*
sudo apt install nvidia-cuda-toolkit

```



# Pre-setup

* Uninstall any previously installed Nvidia drivers & Nouveau driver

```bash
sudo apt remove --purge ^nvidia.* && sudo apt autoremove
sudo apt install build-essential linux-headers-$(uname -r) dkms
```

* Open configuration file and blacklist Nouveau

```bash
sudo gedit /etc/modprobe.d/blacklist.conf
```

* Add this line in the end: blacklist nouveau

```bash
blacklist nouveau
blacklist lbm-nouveau
options nouveau modeset=0
alias nouveau off
alias lbm-nouveau off
```

* Disable the Kernel Nouveau and kernel rebuild.

```bash
echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
sudo update-initramfs -u
```

* Reboot system

```bash
sudo reboot
```

# Samsung NT900-X5N (using apt)

* Model: Geforce 940MX


### Install NVIDIA graphics driver
* Stop lightdm (GUI) and login to console (Ctrl+Alt+F1)

```bash
sudo service lightdm stop
```

* Install the appropriate driver. To check the recommended drivers,
```bash
sudo ubuntu-drivers devices
```

* For the SRI desktop, nvidia-455 is compatible.

```bash
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-driver-460 (for my laptop)
```

* Reboot system and check the installed driver after rebooting.

```bash
sudo reboot
nvidia-smi
```

# ASUS ROG GU603ZX (from source)

* Date:  2024. 07. 21

* Mode: RTX 3080 Ti

* First, go to the Nvidia website and download the newest Nvidia driver compatible with your graphics card series.

* For RTX 3080 Ti, "NVIDIA-Linux-x86_64-535.183.01.run"


* Select “Recovery mode” on the grub menu and “root console”.

* Change to init 3

```bash
init 3
```

* Install the Driver:

```bash
sudo apt-get install build-essential
sudo ./NVIDIA-XXXXX.run
```

* Reboot your computer and you’re good to go.. 🙂

**Reference**: https://altinukshini.wordpress.com/2011/07/28/how-to-install-nvidia-drivers-in-ubuntu-linux/


# ASUS ROG G835LW

* Date: 2025. 7. 26

* Driver: RTX 5080 Laptop

## Using apt (not working):
```bash
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
cat /proc/driver/nvidia/version

sudo apt remove --purge '^nvidia.*'
sudo apt autoremove
sudo reboot

sudo ubuntu-drivers list --gpgpu
sudo apt install build-essential linux-headers-$(uname -r) dkms
sudo ubuntu-drivers install
sudo reboot
```


## Using binary

* **Pre-setup**

* Download:  Linux x64 (AMD64/EM64T) Display Driver 570.172.08 | Linux 64-bit

* Reboot and select “Recovery mode” on the grub menu and “root console”.

* Change to init 3

```bash
init 3
```

* Install the Driver (all working in 570.133, 570.172, 575.64):

GPT 추천:  NVIDIA-Linux-x86_64-595.99.02.run

```bash
sudo apt install build-essential
cd ~/Downloads
chmod +x NVIDIA-Linux-x86_64-570.172.08.run
sudo ./NVIDIA-Linux-x86_64-570.172.08.run -m=kernel-open
```

* When uninstall the driver, the same process until "init 3"
```bash
sudo /usr/bin/nvidia-uninstall
```

