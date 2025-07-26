# Notes

* Search suitable version of linux drivers on the NVIDA webpage

* **(Caution) apt installer includes CUDA 12.2 version, not officially supported by PyTorch**

* Binary installer is recommended for the use of PyTorch

* "apt installer" includes CUDA installation. CUDA 12.2 is included in 535.

* **It is recommended to install ROS prior to install graphics driver.**

# Pre-setup

* Uninstall any previously installed Nvidia drivers & Nouveau driver

```bash
sudo apt remove --purge `^nvidia.*` && sudo apt autoremove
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

* Reboot Ubuntu

* Before login, Screen Choose “Recovery mode” on the grub menu.

* And then chose “root console”

* Open module blacklist as admin:

```bash
$ sudo nano /etc/modprobe.d/blacklist.conf
```

* Add this line in the end: `blacklist nouveau`

* Uninstall any previously installed Nvidia drivers:

```bash
$ sudo apt-get --purge remove nvidia-*
```

* Disable the Kernel Nouveau.

```bash
$ echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
$ update-initramfs -u
```

* Reboot Ubuntu again and enter “root console” following the above steps.

* Change to init 3

```bash
init 3
```

* Install the Driver:

```bash
sudo apt-get install build-essential
sudo ./NVIDIA-XXXXX.run
```

* (Not tested) You can add the following options.
```bash
sudo ./NVIDIA-Linux-x86_64-535.183.01.run --ui=none --no-questions --accept-license --disable-nouveau --no-cc-version-check --install-libglvnd
```

* Reboot your computer and you’re good to go.. 🙂

**Reference**: https://altinukshini.wordpress.com/2011/07/28/how-to-install-nvidia-drivers-in-ubuntu-linux/


# ASUS ROG G835LW

* Date: 2025. 7. 26

* Driver: RTX 5080 Laptop

* using apt (not working):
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


* using binary

*Download and install:  Linux x64 (AMD64/EM64T) Display Driver 570.172.08 | Linux 64-bit

```bash
sudo apt install build-essential
cd ~/Downloads
chmod +x NVIDIA-Linux-x86_64-570.172.08.run
sudo ./NVIDIA-Linux-x86_64-570.172.08.run
```

* 

