* **If possible, I recommend installing ROS prior to the followings.**

### Pre-setup

* Uninstall any previously installed Nvidia drivers & Nouveau driver

```bash
sudo apt-get remove nvidia* && sudo apt autoremove
sudo apt-get install dkms build-essential linux-headers-generic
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

### Install NVIDIA graphics driver
* Tested with my laptop (Samsung NT900-X5N, Geforce 940MX)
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


### Install PyTorch

* Find Version suitable for CUDA Version.

https://pytorch.org/get-started/previous-versions/

For CUDA 9.0,

```bash
pip install torch==1.1.0
pip install torchvision==0.3.0
```

* Downgrade the version of pillow.

```bash
pip uninstall pillow
pip install pillow==6.1
```