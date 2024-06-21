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