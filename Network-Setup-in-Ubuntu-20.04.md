## Check Chipset

```bash
lspci -nnk | grep 0280 -A3

sudo lshw -C network
```

## For kernel 5.13

* 해당 드라이버를 설치하려면 인텔에서 배포하는 최신의 dkms를 적용해야하는데 아래의 지원 목록에 따르면 AX211 모델은 커널 버전 5.14에 적용되므로 커널 버전 5.13인 20.04 버전에서는 설치되지 않는다고 함:

 https://wireless.docs.kernel.org/en/latest/en/users/drivers/iwlwifi.html

* Download the proper dkms and install: 

https://archive.ubuntu.com/ubuntu/pool/universe/b/backport-iwlwifi-dkms/

[backport-iwlwifi-dkms_9858-0ubuntu3_all.deb](https://archive.ubuntu.com/ubuntu/pool/universe/b/backport-iwlwifi-dkms/backport-iwlwifi-dkms_9858-0ubuntu3_all.deb)

```bash
cd ~/Downloads
sudo dpkg -i backport-iwlwifi-dkms_9858-0ubuntu3_all.deb
```

# For kernel 5.15

* If you installed HWE kernel from the cmd ``sudo apt install --install-recommends linux-generic-hwe-20.04``, your kernel should be 5.15.xx (``uname -r``)




