### CUDA download
* Select CUDA Version that fits your graphics driver and download it.
 https://developer.nvidia.com/cuda-90-download-archive

### Remove Nouveau driver

```bash
$ sudo apt-get remove nvidia* && sudo apt autoremove
$ sudo apt-get install dkms build-essential linux-headers-generic
```

* Open configuration file and blacklist Nouveau

```bash
$ sudo vi /etc/modprobe.d/blacklist.conf
```

```bash
blacklist nouveau
blacklist lbm-nouveau
options nouveau modeset=0
alias nouveau off
alias lbm-nouveau off
```


6. Uninstall any previously installed Nvidia drivers:

```bash
$ sudo apt-get --purge remove nvidia-*
```

7. Disable the Kernel Nouveau.

```bash
$ echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
$ update-initramfs -u
```

8. Reboot Ubuntu again and follow step 3 & 4 again.

9. Change to init 3

```bash
$ init 3
```

10. Install the Driver:

```bash
$ sudo sh NVIDIA-XXXXX.run
```

Reboot your computer and you’re good to go.. 🙂


**Reference**: http://www.kwangsiklee.com/2017/07/%EC%9A%B0%EB%B6%84%ED%88%AC-16-04%EC%97%90%EC%84%9C-cuda-%EC%84%B1%EA%B3%B5%EC%A0%81%EC%9C%BC%EB%A1%9C-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/