#  윈도우에 WSL2 설치

* 참고: https://velog.io/@ung6860/%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BDWindows11-WSL2-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0

1. 시작--Windows 기능 켜기/끄기--Linux용 Windows 하위 시스템과 Windows 하이퍼바이져 플랫폼 체크함 (윈도우 다시시작)

2. PowerShell을 관리자 권한으로 열어서 아래와 같이 입력:
```bash
wsl --install
```

* 우분투 설치

```bash
wsl --list --online

# 특정 버전
wsl --install -d Ubuntu-20.04
```

* 재부팅

* 우분투 콘솔 실행

* 서로간의 파일 이동이 필요한 경우, 우분투 콘솔에서 아래와 같이 입력:

```bash
explorer .
```

* 설치된 우분투 삭제
```bash
wsl --list --all
wsl --unregister [distribution]
```

또는 윈도우 앱 삭제와 동일하게 삭제가 가능함


# ROS 설치

https://wiki.ros.org/noetic/Installation/Ubuntu


# Anaconda
* Install Anaconda
```bash
wget https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh
chmod +x Anaconda3-2024.10-1-Linux-x86_64.sh
```

* 나머지는 리눅스와 동일

https://github.com/gkgkgk1215/else/wiki/0___Environment-Setup

* PyCharm은 설치한 후 WSL과 연동하여 사용

# Intel Graphics Card

https://docs.openvino.ai/2024/get-started/configurations/configurations-intel-gpu.html

https://www.intel.com/content/www/us/en/docs/oneapi/installation-guide-linux/2023-0/configure-wsl-2-for-gpu-workflows.html

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends curl gpg gpg-agent
curl https://repositories.intel.com/graphics/intel-graphics.key | sudo gpg --dearmor --output /usr/share/keyrings/intel-graphics.gpg
echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/intel-graphics.gpg] https://repositories.intel.com/graphics/ubuntu focal-legacy main' | sudo tee /etc/apt/sources.list.d/intel.gpu.focal.list
sudo apt-get update
sudo apt-get install -y --no-install-recommends intel-opencl-icd intel-level-zero-gpu level-zero
```

# WSL2 삭제하고 재설치

https://joosblog.tistory.com/307

