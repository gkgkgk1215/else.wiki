reference: https://altinukshini.wordpress.com/2011/07/28/how-to-install-nvidia-drivers-in-ubuntu-linux/

# From file (.run)

1. First, go to the Nvidia website and download the newest Nvidia driver compatible with your graphics card series.

2. Reboot Ubuntu

3. Before login, Screen Choose “Recovery mode” on the grub menu.

4. And then chose “root console”

5. Open module blacklist as admin:

```bash
$ sudo nano /etc/modprobe.d/blacklist.conf
```

add this line in the end:
`blacklist nouveau`


6. Uninstall any previously installed Nvidia drivers:

```bash
$ sudo apt-get --purge remove nvidia-*
```

7. Disable the Kernel Nouveau.

```bash
$ echo options nouveau modeset=0 | sudo tee -a /etc/modprobe.d/nouveau-kms.conf
$ update-initramfs -u
```

Final Steps.

8. Reboot Ubuntu again and follow step 3 & 4 again.

9.Change to init 3

```bash
$ init 3
```

10. Install the Driver:

```bash
$ sudo sh NVIDIA-XXXXX.run
```

Reboot your computer and you’re good to go.. 🙂