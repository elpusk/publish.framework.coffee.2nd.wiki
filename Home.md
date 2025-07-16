Welcome to the publish.framework.coffee.2nd wiki!

# coffee manager(v2.x)

이 프로젝트는 security websocket protocol 를 이용하여 사용자 정의 USB HID 장비와 통신하는 플랫폼 구현이 목적입니다.

coffee manager 는 windows x86, x64, debian12 x64, ubuntu 24.04 LTS 용으로만 만들어 질 것입니다.

<img width="705" height="364" alt="image" src="https://github.com/user-attachments/assets/8707add3-fc98-4a11-b1ad-2daafc4eb04c" />


# 배포 버전에서 설치되는 파일은
* 실행 파일 - [[elpusk-hid-d.exe]], [[coffee_service.exe]]
* 라이브러이 파일 - [[tg_lpu237_dll.dll]], [[tg_lpu237_ibutton.dll]]
* 초기화 파일 - [[elpusk-hid-d.json]], [[tg_lpu237_dll.ini]], [[tg_lpu237_ibutton.ini]], [[coffee_service.json]]
* 인증서 관련 파일 - [[coffee_server.crt]], [[coffee_server.key]]

# 인스톨되면 폴더 구조는 아래와 같습니다.
## Windows11 : coffee-manager-2nd_2.0_amd64.msi, coffee-manager-2nd_2.0_x86.msi
* %ProgramData%/elpusk/00000006/coffee_manager/elpusk-hid-d
  * [[elpusk-hid-d.json]] : [[elpusk-hid-d.exe]] 초기화 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/data/server/
  * [[coffee_server.crt]] : 서버([[elpusk-hid-d.exe]]) 의 인증서.
  * [[coffee_server.key]] : 서버([[elpusk-hid-d.exe]]) 의 개인키 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/root/
  * [[elpusk-hid-d.exe]]의 virtual drive 의 root 폴더.
* %ProgramData%/elpusk/00000006/coffee_manager/root/temp/
  * [[elpusk-hid-d.exe]]에서 사용 하는 임시 폴더.
* %ProgramData%/elpusk/00000006/coffee_manager/elpusk-hid-d/log
  * [[elpusk-hid-d.exe]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_manager/coffee_service/
  * [[coffee_service.json]] : [[coffee_service.exe]] 초기화 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/coffee_service/log
  * [[coffee_service.exe]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_manager/tg_lpu237_dll/
  * [[tg_lpu237_dll.ini]] tg_lpu237_dll.dll 초기화 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/tg_lpu237_dll/log
  * [[tg_lpu237_dll.dll]] 로그 파일 저장.
* %ProgramData%/elpusk/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[tg_lpu237_ibutton.ini]] tg_lpu237_ibutton.dll 초기화 파일.
* %ProgramData%/elpusk/00000006/coffee_manager/tg_lpu237_ibutton/log
  * [[tg_lpu237_ibutton.dll]] 로그 파일 저장.
* %ProgramFiles%/elpusk/00000006/coffee_manager/bin/
  * [[elpusk-hid-d.exe]] : 서버 및 장비 관리자 파일.
  * [[coffee_service.exe]] : [[elpusk-hid-d.exe]] 의 실행 상태를 관리하는 서비스 프로그램.
* %ProgramFiles%/elpusk/00000006/coffee_manager/dll/x86 : 32비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리)만
  * [[tg_rom.dll]] : [[tg_lpu237_fw.dll]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 로 rom 파일을 편하게 사용 할 수 있는 함수를 지원.
  * [[tg_lpu237_dll.dll]] : 기존 [[tg_lpu237_dll.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리). 
  * [[tg_lpu237_fw.dll]] : lpu237 bootloader를 사용 할 수 있는 [[native dll]]. 내부적으로 [[tg_rom.dll]]를 바인딩해서 사용함.
  * [[tg_rom.dll]] : rom 파일을 편하게 사용 할 수 있는 함수를 지원하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
  * [[tg_lpu237_ibutton.dll]] : 기존 [[tg_lpu237_ibutton.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 라이브러리. 
* %ProgramFiles%/elpusk/00000006/coffee_manager/dll/x64 : 64비트 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리)만
  * [[tg_rom.dll]] : [[tg_lpu237_fw.dll]] 에서 사용하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리) 로 rom 파일을 편하게 사용 할 수 있는 함수를 지원.
  * [[tg_lpu237_dll.dll]] : 기존 [[tg_lpu237_dll.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리). 
  * [[tg_lpu237_fw.dll]] : lpu237 bootloader를 사용 할 수 있는 [[native dll]]. 내부적으로 [[tg_rom.dll]]를 바인딩해서 사용함.
  * [[tg_rom.dll]] : rom 파일을 편하게 사용 할 수 있는 함수를 지원하는 [dll](https://ko.wikipedia.org/wiki/동적_링크_라이브러리).
  * [[tg_lpu237_ibutton.dll]] : 기존 [[tg_lpu237_ibutton.dll]] 을 coffee manager 기반에서 사용 할 수 있도록 수정한 lpu237 장비를 위한 라이브러리. 

## Debian12 : coffee-manager-2nd_2.0_amd64.deb
* installation : `dpkg -i coffee-manager-2nd_2.0_amd64.deb`
* uninstallation : `sudo dpkg -P coffee-manager-2nd`
* /usr/share/elpusk/programdata/00000006/coffee_manager/elpusk-hid-d
  * [[elpusk-hid-d.json]] : [[elpusk-hid-d]] 초기화 파일.
* /usr/share/elpusk/programdata/00000006/coffee_manager/data/server/
  * [[coffee_server.crt]] : 서버([[elpusk-hid-d]]) 의 인증서.
  * [[coffee_server.key]] : 서버([[elpusk-hid-d]]) 의 개인키 파일.
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/
  * [[elpusk-hid-d]]의 virtual drive 의 root 폴더.
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/temp/
  * [[elpusk-hid-d]]에서 사용 하는 임시 폴더.
* /var/log/elpusk/00000006/coffee_manager/elpusk-hid-d/
  * [[elpusk-hid-d]] 로그 파일 저장.
* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_dll/
  * [[tg_lpu237_dll.ini]] tg_lpu237_dll.so 초기화 파일.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_dll/
  * [[tg_lpu237_dll.so]] 로그 파일 저장.
* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[tg_lpu237_ibutton.ini]] tg_lpu237_ibutton.so 초기화 파일.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[tg_lpu237_ibutton.so]] 로그 파일 저장.
* /usr/share/elpusk/program/00000006/coffee_manager/bin/
  * [[elpusk-hid-d]] : 서버 및 장비 관리자 파일.
* /usr/share/elpusk/program/00000006/coffee_manager/so/ : SO file 만
  * [[tg_rom.so]] : [[tg_lpu237_fw.so]] 에서 사용하는 so file 로 rom 파일을 편하게 사용 할 수 있는 함수를 지원.
  * [[tg_lpu237_dll.so]] : windows의 기존 [[tg_lpu237_dll.dll]] 기능에 대응 하는 so file. 
  * [[tg_lpu237_fw.so]] : lpu237 bootloader를 사용 할 수 있는 so file. 내부적으로 [[tg_rom.so]]를 바인딩해서 사용함.
  * [[tg_rom.so]] : rom 파일을 편하게 사용 할 수 있는 함수를 지원하는 so file.
  * [[tg_lpu237_ibutton.so]] : windows의 기존 [[tg_lpu237_ibutton.dll]] 기능에 대응 하는 so file.

# 문제점
* [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 에서 사용 하려면, [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 설정을 변경해야 함.
* 제거 시, `sudo dpkg -P coffee-manager-2nd` 하면, 제거 실패 할 때 있음. htop 으로 보면, elpusk-hid-d 가 계속 살아 있음.  다시 시도 하면, 제거 됨.  

# 현재 기능
* lpu237 장비만 인식.
* wss 로 connect, disconnect, get device list, open close, send, receive, transmit, cancel 사용 가능.
* 인스톨시 self-signed root ca 인증서 자동 발급 후, 자동 등록 가능.
