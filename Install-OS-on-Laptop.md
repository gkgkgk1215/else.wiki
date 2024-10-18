# Ubuntu 파티션 설정

1. 설치할 때 “Something else”를 선택하여 파티션 작업 진행

2. 디스크 디바이스 선택

3. 파티션 종류
   * 부트 파티션 – 리눅스 부팅 시스템 파일들이 설치된다. (/boot)
   * 루트 파티션 – 주로 시스템 프로그램 관련 파일들이 설치된다. (/)
   * 스왑 파티션 – 시스템 스왑 영역 (swap)
   * 홈 파티션 – 사용자 데이터 영역 (/home)
   * var 파티션 – 시스템 데이터 영역으로 각종 로그 파일, 설치 프로그램 임시 파일 등이 생성되는 영역 (/var)

4. 파티션 나누기, 설정
   * efi : 500M
     주(primary), 시작(beginning), efi
     (내 경우, efi 가 설정되어야지만 파티션 작업 진행됨)
   * 부트 : 500M
     주(primary), 시작(beginning), Ext4 저널링 파일시스템, /boot
   * 스왑 : 메모리 2배 : 20G
     주(primary), 시작(beginning), 스왑(Swap area)
   * 루트 : 64G
     논리(Logical), 시작(beginning), Ext4 저널링 파일시스템, /
     (나중에라도 더 많은 파티션을 할당할 수 있도록 논리를 선택)
   * 홈 : 나머지
     논리(Logical), 시작(beginning), Ext4 저널링 파일시스템, /home

# 윈도우에서 파티션 삭제

1. PC에서 DiskPart를 엽니다.

   * "Windows 키 + R"을 눌러 실행 대화 상자를 엽니다.
   * diskpart를 입력하고 "확인"을 클릭하여 검은 색 명령 프롬프트 창을 엽니다.

2. EFI 시스템 파티션 ID를 변경하고 데이터 파티션으로 설정

   * list disk(컴퓨터의 모든 디스크를 표시합니다.)
   * sel disk 0(작업해야하는 디스크를 식별합니다. 여기서 0은 디스크 문자를 나타냅니다.)
   * list partition(선택한 디스크의 모든 파티션과 EFI 시스템 파티션을 표시합니다.)
   * sel partition 1(삭제할 EFI 파티션을 선택합니다. 여기서 1은 EFI의 볼륨 번호를 나타냅니다.)
   * SET ID = ebd0a0a2-b9e5-4433-87c0-68b6b72699c7
   * 이렇게하면 EFI 시스템 파티션을 삭제할 수 있습니다. 하드 드라이브에서이 파티션을 제거하려면 다음 단계를 계속하십시오.

3. 명령 줄로 EFI 파티션 삭제

   * list partition(하드 드라이브의 모든 볼륨을 표시합니다.)
   * sel partition 1(제거 할 파티션을 식별합니다. 여기서 1은 볼륨 문자를 나타냅니다.)
   * delete partition override(Windows 디스크에서 EFI 파티션을 제거합니다.)

4. EFI 삭제 프로세스 완료

   * 마지막으로 'DiskPart가 선택한 파티션을 성공적으로 삭제했습니다'라는 메시지가 표시되면 "exit"를 입력하여 창을 닫습니다.

# GRUB 복구

   - Try Ubuntu.
   - Open terminal and make sure you are connected to the internet.
   - sudo add-apt-repository ppa:yannubuntu/boot-repair
   - sudo apt-get update
   - sudo apt-get install boot-repair
   - Open menu-bootrepair-recommended repair
   - After a while, "yes", then "ok"

# Nouveau

   - 우분투 리눅스에서 X Org Server와 연관
   - NVIDIA계열의 그래픽 카드(특히 노트북에서 문제가 자주 있음)를 사용하는 제품에서 추가 드라이버로 기본 Live CD에도 들어가는 드라이버라고 함.
   - 이 드라이버가 NVIDIA 제품과 호환성이 매우 좋지 않아 X Server 로드를 방해하고, 심지어는 Kernel Panic을 일으키기도 한다고 함.
   - UEFI로 부팅하게 될 경우, Install Ubuntu나 Trying Ubuntu with Install 메뉴에서 키보드 E를 누르면 위 화면처럼 부팅 옵션을 수정할 수 있는 화면을 보여줍니다. 위 화면과 실제 내용이 다를 수 있지만 흡사합니다. 여기서 quiet splash 부분 옆에 nomodeset을 추가로 입력한 후 키보드 F10을 눌러 부팅합니다.
   - 또는, 부팅 메뉴-recovery에서 failsafeX 메뉴를 선택한 후 OK합니다. 그러면 nouveau OFF 상태로 부팅됩니다.
   - vim 혹은 nano 등의 에디터를 이용하여 /etc/modprobe.d/blacklist-nouveau.conf 라는 이름의 파일을 생성하고 다음 내용을 추가하면 영구적으로 끌 수 있음.

[ref] https://blog.neonkid.xyz/66

# Trouble Shooting

   - 우분투 듀얼부팅 설치 도중 GRUB을 설치할 수 없다는 fatal 에러가 발생하며 설치가 중단됨. (부팅 디스크의 형태 MBR, GPT에 상관없이)
   - ASUS ROG GU603ZX 노트북에서 BIOS를 업데이트한 이후 우분투 20.04 설치 성공. (정확한 원인은 파악할수 없었음)
   - 이후에도 동일하게 fatal 에러가 발생하였음. 노트북에 두 개의 disk가 있는데(2GB, 1GB), 그 중 disk2에 설치만 하면 실패함. disk1에 윈도우와 함께 설치하니 성공.

   - 위의 노트북에서 그래픽 카드는 sudo apt-get install nvidia-driver-535 버젼이 가장 좋음. 470 버젼은 듀얼 모니터가 동작하지 않음.
   - 리눅스용 그래픽 카드는 NVIDIA 홈페이지에서 다운받을 수 있지만, 홈페이지에서 버젼만 확인한 이후 apt로 설치하는 것이 안전함.

   - 윈도우 11 설치 이후 네트워크 카드가 사운드 카드가 동작하지 않는 이슈가 발생함.
   - 알고보니,BIOS에 네트워크, 사운드 등을 LOCK 시키는 옵션이 있는데, 이 옵션들이 동작하고 있었음. 이것을 UNLOCK 시키니 문제가 해결됨.
   - 윈도우 설치시 설치할 디스크가 보이지 않는 문제: BIOS에서 Intel VMT라는 기능을 끄니 보이기 시작함.

   - 산업용PC (Advantech)에 우분투 설치시 부팅디스크(SANDISK, 512GB) 인식이 안되는 문제가 있었음. 부팅 디스크 제작시 파티션 방식을 MBR에서 GPT로 변경했고, USB 3.0 포트에 꽂아 디스크를 만들었더니 인식이 되었음. (원인은 둘중 하나)
   - 




