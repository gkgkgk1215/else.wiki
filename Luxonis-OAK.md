* Model: OAK-D-SR

## Install

### Udev rules

```bash
echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="03e7", MODE="0666"' | sudo tee /etc/udev/rules.d/80-movidius.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### OAK Viewer

* Download OAK Viewer in the webpage and install.

```bash
sudo dpkg -i viewer.deb
```

* Launch in the start-up menu.



