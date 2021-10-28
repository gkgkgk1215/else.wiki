## Dynamixel Wizard 2.0

[Official Webpage](https://emanual.robotis.com/docs/kr/software/dynamixel/dynamixel_wizard2/)
Download the file [here](https://www.robotis.com/service/download.php?no=1671)


Authorize to run the file and install following the wizard
```bash
sudo chmod 775 DynamixelWizard2Setup_x64
./DynamixelWizard2Setup_x64
```

Put your account to the group to access to the USB port
```bash
sudo usermod -aG dialout <your_account_id>
reboot
```

### Dynamixel SDK

Option1: Git command
```bash
cd ~
git clone https://github.com/ROBOTIS-GIT/DynamixelSDK.git
```

Option2: Install ROS library (C++ library and Python module)
```bash
sudo apt-get install ros-[ROS Distribution]-dynamixel-sdk
```
