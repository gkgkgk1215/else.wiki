### Install drivers from a download file

* First, go to the Nvidia website and download the newest Nvidia driver compatible with your graphics card series.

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
$ init 3
```

* Install the Driver:

```bash
$ sudo sh NVIDIA-XXXXX.run
```

* If the "gcc" error occurs, install gcc referring to the following bash.

* Reboot your computer and you’re good to go.. 🙂


# Install Different Versions of GCC 
```bash
gcc --version
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-13 g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 110 --slave /usr/bin/g++ g++ /usr/bin/g++-13
sudo update-alternatives --config gcc
```


**Reference**: https://altinukshini.wordpress.com/2011/07/28/how-to-install-nvidia-drivers-in-ubuntu-linux/