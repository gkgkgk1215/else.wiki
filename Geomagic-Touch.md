### Linux Version
* Tested for Ubuntu 20.04, 18.04.

### Download Drivers
* OpenHaptics for Linux Developer Edition v3.4
* [Software from official website](http://gkgkgk1215.synology.me:5000/sharing/rXybF2IBa)
* or you can ask the owner

# Install Touch Device Driver (USB-COMPort-Version)
* [Installation Guide](https://www.dropbox.com/s/cto17jzac2u6ytp/TDD_Installation%2BInstructions_2022.pdf?dl=0)
* Faster way:
Extract the downloaded files and move the two folders("openhaptics" and "TouchDriver") to the home folder
```bash
sudo cp ~/TouchDriver2022_04_04/bin/* /usr/bin/
sudo cp ~/TouchDriver2022_04_04/usr/lib/* /usr/lib
```

* Install QT and create a directory to configure:
```bash
sudo apt-get update
sudo apt-get install qt5-default
sudo mkdir /usr/share/3DSystems/config -p
```

* Add the following line to the end of ".bash":
```bash
export GTDD_HOME=/usr/share/3DSystems
```

* Check the environmental variable:
```bash
source ~/.bashrc && echo $GTDD_HOME
```

* Logout and login again for the environmental variable to take effect use the command:
```bash
gnome-session-quit
```

* Set permission so the folder is accessible to all users.
```bash
sudo chmod -R 777 /usr/share/3DSystems/
```

* Connect the Haptic Device. Use this script to find out which port has been assigned to the device:
```bash
bash ~/TouchDriver2022_04_04/ListUSBHapticDevices
```

* Set permission to the port
```bash
sudo chmod 777 /dev/ttyACM0 (ACM1, ACM2, ACM3, etc)
```

* You may find it easier to add yourself to the “dialout” permissions group, which, on most systems,
should give you access to com port devices without having to CHMOD each time.

```bash
sudo adduser minho dialout
```
or
```bash
sudo gedit /etc/udev/rule.d/99-gtd.rules
```

and add the following lines:
```bash
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="2988", ATTRS{idProduct}=="0302", MODE="777"
```

Reboot the system.

(Just for reference, the following commands are needed when applying udev rules:
```bash
udevadm info -a -n /dev/ttyACM1
sudo udevadm control --reload-rules && sudo service udev restart && sudo udevadm trigger
```



* Configure Touch Devices
```bash
/usr/bin/Touch_Setup
```

* Calibrate Touch Devices
```bash
/usr/bin/Touch_Diagnostic
```

* Disclaimer: Every time user disconnects and re connects the USB device or the system to which the device is connected goes into hibernation or sleep mode, the user needs to set read/write/execute (Chmod 777) permissions to the COM port.


# Install Touch Device Driver (USB-HID Version)

* Download the latest Touch Device Driver from the 3D Systems website:

  [OpenHaptics for Linux Developer Edition v3.4](https://support.3dsystems.com/s/article/OpenHaptics-for-Linux-Developer-Edition-v34?language=en_US)

  Download:

  [Touch Device Driver v2025.12.10](https://s3.us-east-1.amazonaws.com/dl.3dsystems.com/binaries/support/downloads/Sensable/3DS/TouchDriver_2025_12_10+1.tgz)

* Faster way:  
Extract the downloaded files and move the `openhaptics` and `TouchDriver_2025_12_10` folders to the home folder.

```bash
cd ~/TouchDriver_2025_12_10/
sudo cp usr/lib/* /usr/lib/
sudo cp rules.d/*.rules /etc/udev/rules.d/
sudo udevadm control --reload
```

Reboot the computer and the Touch device will be ready to use.

* Install QT:

```bash
sudo apt-get update
sudo apt-get install qt5-default
```

* Configure devices:

```bash
~/TouchDriver_2025_12_10/bin/Touch_AdvancedConfig
```

If configuration fails, try to configure the devices one by one.

It seems that the HID devices save the configuration within the device, so there is no need to reconfigure the device every time the OS is reinstalled.

Also, there is no need to authorize the device using `chmod ...` after every boot.


# Install Openhaptics
* Simply, run install script
```bash
sudo ~/openhaptics_3.4-0-developer-edition-amd64/install
```

* Reboot the computer before running the device

# Install ncurses library (graphics library)
This is required to run geomagic touch rospackage.

```bash
sudo apt-get update
sudo apt-get install libncurses5-dev libncursesw5-dev
```

* ROS wrapper for Geomagic Touch
```bash
cd ~/catkin_ws/src
git clone https://github.com/gkgkgk1215/omni.git
cd ..
catkin_make
...
```

* For ROS2,
```bash
cd ~/ros2_ws/src
git clone https://github.com/gkgkgk1215/omni_ros2
cd ..
colcon build --symlink-install
...
```

* If libncurses.so.5 error occurs,
```bash
find /usr/lib/ -name *ncurses*

sudo apt update
sudo apt install libncurses5

or

sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6.2 /usr/lib/libncurses.so.5
sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6.2 /usr/lib/libtinfo.so.5

(for ROS2 in Ubuntu 24.04)
sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6.4 /usr/lib/libncurses.so.5
sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6.4 /usr/lib/libtinfo.so.5
```
