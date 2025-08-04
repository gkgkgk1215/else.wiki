# Check Chipset

```bash
sudo lshw -C network
lspci -nnk | grep -A3 -i network
```

# Wired

*  Realtek RTL8125 유선 랜카드 드라이버 설치 방법 (Ubuntu 기준)

* Essential package install:
```bash
sudo apt update
sudo apt install build-essential dkms linux-headers-$(uname -r) git
```

* Realtime driver download and extract:  https://www.realtek.com/Download/List?cate_id=584

* Install:
```bash
cd ~/Downloads/r8125-9.016.00/
sudo ./autorun.sh
sudo reboot
```


# Wifi
* ASUS ROG G835LW에서는 AX211 모델이라고 함. 드라이버 및 펌웨어 설치가 필요

* Kernel update:
```bash
sudo add-apt-repository ppa:cappelikan/ppa 
sudo apt update 
sudo apt install -y mainline 
```

* Download and update kernel 6.5

* Reboot the updated kernel

* Download firmware:
```bash
mkdir ~/tmp
cd ~/tmp
git clone https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
sudo cp linux-firmware/iwlwifi-gl-c0-fm-c0-8*.ucode /lib/firmware/
ls /lib/firmware/iwlwifi-gl-c0-fm-c0-8*.ucode

sudo update-initramfs -u
sudo reboot
```

* Check the module load:
```bash
modprobe iwlwifi
sudo dmesg | grep iwl
modprobe iwlmei
sudo dmesg | grep iwl
```



## For kernel 5.13 (not working)

* ``backport-iwlwifi-dkms``는 구형 커널에서 최신 무선 칩셋을 쓰기 위한 방법입니다.

* 해당 드라이버를 설치하려면 인텔에서 배포하는 최신의 dkms를 적용해야하는데 아래의 지원 목록에 따르면 AX211 모델은 커널 버전 5.14에 적용되므로 커널 버전 5.13인 20.04 버전에서는 설치되지 않는다고 함:

 https://wireless.docs.kernel.org/en/latest/en/users/drivers/iwlwifi.html

* Download the proper dkms and install: 

https://archive.ubuntu.com/ubuntu/pool/universe/b/backport-iwlwifi-dkms/

[backport-iwlwifi-dkms_9858-0ubuntu3_all.deb](https://archive.ubuntu.com/ubuntu/pool/universe/b/backport-iwlwifi-dkms/backport-iwlwifi-dkms_9858-0ubuntu3_all.deb)

```bash
cd ~/Downloads
sudo dpkg -i backport-iwlwifi-dkms_9858-0ubuntu3_all.deb
```



## For kernel 5.15 (not working)

* If you installed HWE kernel from the cmd ``sudo apt install --install-recommends linux-generic-hwe-20.04``, your kernel should be 5.15.0-139-generic (you can check by ``uname -r``)

* 이 칩셋은 리눅스 커널 5.15 이상 + 전용 펌웨어 파일(iwlwifi-ty-a0-gf-a0-*.ucode)이 있어야 작동합니다.
 
* Ubuntu 20.04 + HWE 커널(현재 5.15.0-139)이면 커널은 괜찮지만, 펌웨어가 없으면 작동하지 않습니다. 

* 따라서 펌웨어를 다운받아야 함. 아래의 사이트로 접속하여 ``iwlwifi-ty-a0-gf-a0-73.ucode`` 파일을 검색하여 개별 다운로드.

https://gitlab.com/kernel-firmware/linux-firmware/

* Update firmware:
```bash
cd ~/Downloads
sudo cp iwlwifi-ty-a0-gf-a0-73.ucode /lib/firmware/
sudo update-initramfs -u
sudo reboot
```


✅ 리눅스에서 AX211을 제대로 쓰려면?

✔️ 필수 조건 2가지:

iwlwifi 모듈 (Intel 무선 드라이버)

iwlmei 모듈 (AX211 전용 Management Engine Interface 연동 모듈) ✅ 중요



❗ 왜 커널 업그레이드가 필요한가?

**기존 커널(예: 5.15)**에는 iwlmei 모듈이 포함되지 않았음

AX211은 iwlmei가 없으면 드라이버가 완전히 로드되지 않아 Wi-Fi 사용 불가

따라서, iwlmei를 포함하는 **최신 커널 (6.2 이상)**이 필수

