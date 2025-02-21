- Open Abb Driver: https://github.com/robotics/open_abb
- AUTOLAB Wrapper: https://berkeleyautomation.github.io/yumipy/install/install.html#rapid-server-installation

## About RobotStudio

- RobotStudio는 ABB 로봇을 프로그래밍하고 시뮬레이션할 수 있는 소프트웨어입니다. 가상 환경에서 로봇을 프로그래밍하고 테스트할 수 있어 실제 로봇을 조작하기 전에 오류를 줄이고 최적화할 수 있습니다.

- RobotWare is a family of controller software with powerful functions for controlling robots and peripheral equipment.

- Default Version of RobotWare is 6.15.07.00 in SurGLab (2025. 1.)


## RAPID Server Installation (Only Supports on Windows)

- RAPID Server is a module that allows user to remotely control the ABB robot.

- There is other methods such as RWS(Robot Web Service), ROS2+FastDDS, OPC UA(open62541),  but scripting RAPID is faster than others.

- If your controller allows EGM(Externally Guided Motion), it should be the best way for teleoperation with 1~10ms delay time.

It can be installed through Online Mode of RobotStudio.

To install the RAPID Server on the ABB YuMi:


1. Connect YuMi (XP23 Service Port) to your machine via an Ethernet cable
2. Set IP address
     > IP address: 192.168.125.2

     > Subnet mask: 255.255.255.0

     > Default Gateway: 192.168.125.1

3. Download ABB Robot Studio (Only supports Windows):

 https://new.abb.com/products/robotics/software-and-digital/downloads

4. In FlexPendant, Switch YuMi to Manual Mode

5. Open Robot Studio > Controller > Add Controller > Connect to Controller

6. Select the activated controller > OK > Log in as Default User

7. In the controller tree, Right click > Request Write Access > Grant Access at FlexPendant

8. Download repo:  https://github.com/BerkeleyAutomation/yumipy

   - Unzip RAPID/YuMi_Backup_Stable.zip

9. Controller > Backup > Restore Backup > Select the unzipped folder

   - Proceed with restoring backup


## Trouble Shooting

### Controller in System Failure

- Robot Studio > Connect Controller > Right Click > I-Restart (various options, I start is factory reset)

- If select factory reset, you will need to set up for the gripper:  Menu > Smart Gripper > Activate Grippers

- After activating gripper, you will need to reboot the FlexPendant

## Three-position Enabling Device is Inactive

- Release Emergency Stop button :)

##



