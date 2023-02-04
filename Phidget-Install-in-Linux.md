- Reference: https://www.phidgets.com/docs/OS_-_Linux#Non-Root-1

- Code Samples in Python:  https://www.phidgets.com/?view=code_samples&lang=Python

- Install Python module
```bash
conda activate minho
pip install Phidget22
```

- Install libphidget22


```bash
wget -qO- http://www.phidgets.com/gpgkey/pubring.gpg | sudo apt-key add - && sudo bash -c "echo 'deb http://www.phidgets.com/debian bullseye main' > /etc/apt/sources.list.d/phidgets.list"
sudo apt-get update
sudo apt-get install libphidget22
```