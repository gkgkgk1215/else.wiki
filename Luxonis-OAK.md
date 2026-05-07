* Model: OAK-D-SR

# Install

### Udev rules

```bash
echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="03e7", MODE="0666"' | sudo tee /etc/udev/rules.d/80-movidius.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### DepthAI V3

```bash
git clone https://github.com/luxonis/depthai-core.git && cd depthai-core
python3 -m venv venv
source venv/bin/activate
# Installs library and requirements
python3 examples/python/install_requirements.py


### OAK Viewer

* Download OAK Viewer in the webpage and install.

```bash
sudo dpkg -i viewer.deb
```

* Launch in the start-up menu.



