# catkin build
```
sudo apt install python3-catkin-tools python3-osrf-pycommon
```

# Install Open3D
* Easiest way to install open3d
```bash
pip install open3d
```

* Easiest way to install cmake (not tested)
```bash
sudo snap install cmake --classic
```

* [Update Cmake](https://cmake.org/download/)

Download shell script from the website and run.

chmod +x /opt/cmake-3.*your_version*.sh (chmod makes the script executable)

sudo bash /opt/cmake-3.*your_version.sh* (you'll need to press y twice)

The script installs to /opt/cmake-3.*your_version* so in order to get the cmake command, make a symbolic link:

sudo ln -s /opt/cmake-3.*your_version*/bin/* /usr/local/bin

Test your results with cmake --version

* [Open3D from source](http://www.open3d.org/docs/release/compilation.html#ubuntu-macos)


# Virtual Env (deprecated)
In Ubuntu <20.04
```bash
sudo apt-get install python-pip
pip install --user virtualenv
sudo apt-get install python3-pip
pip3 install --user virtualenv
virtualenv ~/venv
```
In Ubuntu 20.04 (Focal Fossa),
```
sudo apt install python3-virtualenv
```

If you want to install both Python2 and Python3 in virtualenv, there's a trick.
```
virtualenv venv --python=python
virtualenv venv --python=python3
virtualenv venv2 --python=python3
virtualenv venv2 --python=python
```
Just copy binary files in venv2/bin/pythonx to venv/bin/pythonx.


# OpenCV (deprecated)
* For Ubuntu 16.04,
* The following install commands should be done inside the virtual environment to prevent collision with ROS package.
* Please be careful to use 'sudo' as it targets the path '/usr/bin' or '/usr/local/bin', not virtual environment.
```bash
which pip
~/venv/bin/pip install opencv-python
~/venv/bin/pip install opencv-contrib-python
```
* For Ubuntu 20.04, just copy "cv2 library" file from '/usr/lib/python3/dist-packages' to your virtual environment folder, otherwise it gives errors.

* Check if the installed OpenCV is working
```bash
python
import cv2
```
* There might be a confliction problem of qt lib with the existing one. It can be easily solved by removing 'qt' directory.
```bash
cd /venv/lib/python3.8/site-packages/cv2
rm qt -rf
```

# Install pip for python2
```bash
sudo apt update
sudo apt-get install python2
curl https://bootstrap.pypa.io/get-pip.py --output get-pip.py
sudo python2 get-pip.py
```
Reference: [Link](https://linuxize.com/post/how-to-install-pip-on-ubuntu-20.04/)

# Resolve time difference between Ubuntu and Windows
```
timedatectl set-local-rtc 1
```
Reference: [Link](http://www.webupd8.org/2014/09/dual-boot-fix-time-differences-between.html)

# Simple Screen Recorder
```bash
sudo add-apt-repository ppa:maarten-baert/simplescreenrecorder
sudo apt-get update
sudo apt-get install simplescreenrecorder
```
# Kolour Paint
```bash
sudo apt-get update
sudo apt-get install kolourpaint4
```
# 2x2 workspace (for Ubuntu 20.04)
```bash
sudo apt-get install gnome-tweak-tool
sudo apt install chrome-gnome-shell
```
Install [GNOME Shell Extensions](https://extensions.gnome.org/extension/1485/workspace-matrix/)

# Video player codec install
Install [codec](https://linuxhint.com/install_multimedia_codecs_ubuntu/)
```bash
sudo apt-get update
sudo apt install ubuntu-restricted-extras
```

# Else
* MATLAB

# Install ros_numpy module
```bash
sudo apt-get install ros-noetic-numpy
```

# dpkg locked by another process

```bash
sudo killall apt apt-get
sudo rm /var/lib/apt/lists/lock
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock*

lsof /var/lib/dpkg/lock
ps cax | grep PID
sudo dpkg --configure -a
```

# Install gnuplot
```bash
sudo apt-get install gnuplot libgnuplot-iostream-dev
```

# Install Different Versions of GCC 
```bash
gcc --version
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-13 g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 110 --slave /usr/bin/g++ g++ /usr/bin/g++-13
sudo update-alternatives --config gcc
```

# 한글 입력기


*우분투 24.04에서 IBus의 포커스 이슈는 연구용으로 IDE를 많이 쓰시는 분들에게 정말 치명적이죠. Fcitx5는 IBus보다 가볍고, 특히 한/영 전환 시 창 포커스를 잃거나 입력기가 멈추는 현상이 훨씬 적어 리눅스 유저들 사이에서 '필수 이주 코스'로 통합니다.

* RTX 5090급 장비를 사용하시는 만큼, 시스템의 반응성을 최대한 살릴 수 있도록 Fcitx5 설치 및 설정 방법을 단계별로 가이드해 드립니다.

1. Fcitx5 및 한글 패키지 설치
터미널(Ctrl + Alt + T)을 열고 아래 명령어를 입력하여 필요한 패키지들을 설치합니다.

```bash
sudo apt update
sudo apt install fcitx5 fcitx5-hangul fcitx5-frontend-gtk3 fcitx5-frontend-gtk2 fcitx5-frontend-qt5 kde-config-fcitx5
```

* fcitx5-hangul: 한글 입력 핵심 엔진입니다.

* frontend 패키지들: VS Code(GTK)나 Qt 기반 앱들에서 입력기가 잘 작동하도록 돕습니다.

2. 기본 입력기 프레임워크 변경
시스템의 기본 입력기를 IBus에서 Fcitx5로 바꿔줘야 합니다.

* 터미널에 im-config를 입력합니다.

* 설정창이 뜨면 OK -> Yes를 차례로 누릅니다.

* 목록에서 fcitx5를 선택하고 OK를 누릅니다.

3. Fcitx5 환경 설정 (한글 추가)

* 이제 Fcitx5에서 실제로 한글을 쓸 수 있게 설정해야 합니다.

* 컴퓨터를 재부팅하거나 로그아웃 후 다시 로그인합니다. (설정 적용을 위해 필수입니다.)

* 앱 목록에서 **"Fcitx 5 Configuration"**을 실행합니다.

* Input Method 탭에서 좌측의 Hangul을 찾아 가운데 화살표를 눌러 우측(Current Input Method)으로 옮깁니다.

* Tip: 목록에 안 보이면 하단의 'Only Show Current Language' 체크를 해제하고 검색하세요.

* 우측 목록 순서를 1. Keyboard-English(US), 2. Hangul 순서로 배치합니다.

4. 한/영 전환 키 설정

* 같은 설정창 상단의 Global Options 탭으로 이동합니다.

* Trigger Input Method 항목에서 오른쪽 버튼을 누르고, 교수님이 편하신 한/영 전환 키(예: 오른쪽 Alt키 혹은 한/영 키)를 입력합니다.

5. (중요) GNOME 확장 프로그램 설치

* 우분투 24.04는 상단 바에 Fcitx5 아이콘을 자동으로 띄워주지 않는 경우가 많습니다. 현재 어떤 언어인지 확인하기 위해 확장 프로그램 설치를 권장합니다.

* 추천 확장 프로그램: [Kimpanel](https://www.google.com/search?q=https://extensions.gnome.org/extension/442/kimpanel/)

* 설치하면 상단 바에서 한/영 상태를 직관적으로 확인할 수 있습니다.
