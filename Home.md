Welcome to the publish.framework.coffee.2nd wiki!

# coffee manager(v2.x)

This project aims to implement a platform for communication with custom USB HID devices using a secure WebSocket protocol.

coffee manager will only be built for Windows x86, x64, Debian 12 x64, and Ubuntu 24.04 LTS.

<img width="705" height="364" alt="image" src="https://github.com/user-attachments/assets/8707add3-fc98-4a11-b1ad-2daafc4eb04c" />


# Files installed in the distribution version
* Executable files- [[elpusk-hid-d.exe]], [[coffee_service.exe]]
* Library files - [[tg_lpu237_dll.dll]], [[tg_lpu237_ibutton.dll]],  [[tg_lpu237_fw.dll]]
* Initialization files - [[elpusk-hid-d.json]], [[tg_lpu237_dll.ini]], [[tg_lpu237_ibutton.ini]], [[coffee_service.json]]
* Certificate-related files - [[coffee_server.crt]], [[coffee_server.key]]

# The folder structure after installation is as follows:
## Windows11 : coffee-manager-2nd_2.0_amd64.msi, coffee-manager-2nd_2.0_x86.msi
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\elpusk-hid-d
  * [[elpusk-hid-d.json]] : [[elpusk-hid-d.exe]] Initialization file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\data\\server\\
  * [[coffee_server.crt]] : server([[elpusk-hid-d.exe]]) certificate.
  * [[coffee_server.key]] : server([[elpusk-hid-d.exe]]) private key file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\root\\
  * Root folder of the virtual drive for [[elpusk-hid-d.exe]].
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\root\\temp\\
  * Temporary folder used by [[elpusk-hid-d.exe]].
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\elpusk-hid-d\\log
  * Log file storage for [[elpusk-hid-d.exe]].
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\coffee_service\\
  * [[coffee_service.json]] : [[coffee_service.exe]] Initialization file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\coffee_service\\log
  * Log file storage for [[coffee_service.exe]].
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_dll\\
  * [[tg_lpu237_dll.ini]] tg_lpu237_dll.dll Initialization file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_dll\\log
  * Log file storage for [[tg_lpu237_dll.dll]].
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_ibutton\\
  * [[tg_lpu237_ibutton.ini]] tg_lpu237_ibutton.dll Initialization file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_ibutton\\log
  * Log file storage for [[tg_lpu237_ibutton.dll]].

* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_fw\\
  * [[tg_lpu237_fw.ini]] tg_lpu237_fw.dll Initialization file.
* %ProgramData%\\elpusk\\00000006\\coffee_manager\\tg_lpu237_fw\\log
  * Log file storage for [[tg_lpu237_fw.dll]].

* %ProgramFiles%\\elpusk\\00000006\\coffee_manager\\bin\\
  * [[elpusk-hid-d.exe]] : Server and device manager file.
  * [[coffee_service.exe]] : Service program that manages the execution status of [[elpusk-hid-d.exe]].
* %ProgramFiles%\\elpusk\\00000006\\coffee_manager\\dll\\x86 : 32 bits [dll](https://en.wikipedia.org/wiki/Dynamic-link_library) only
  * [[tg_rom.dll]] : It consists of functions that support the rom file format and is used in [[tg_lpu237_fw.dll]].
  * [[tg_lpu237_dll.dll]] : A library to support reading msr in coffee manager. 
  * [[tg_lpu237_fw.dll]] : A library that supports the lpu237 bootloader using [[tg_rom.dll]].
  * [[tg_lpu237_ibutton.dll]] : A library to support reading i-button in coffee manager.  
* %ProgramFiles%\\elpusk\\00000006\\coffee_manager\\dll\\x64 : 64 bits [dll](https://en.wikipedia.org/wiki/Dynamic-link_library) only
  * [[tg_rom.dll]] : It consists of functions that support the rom file format and is used in [[tg_lpu237_fw.dll]].
  * [[tg_lpu237_dll.dll]] : A library to support reading msr in coffee manager. 
  * [[tg_lpu237_fw.dll]] : A library that supports the lpu237 bootloader using [[tg_rom.dll]].
  * [[tg_lpu237_ibutton.dll]] : A library to support reading i-button in coffee manager.  

## Debian12 : coffee-manager-2nd_2.0_amd64.deb
* installation : `dpkg -i coffee-manager-2nd_2.0_amd64.deb`
* uninstallation : `sudo dpkg -P coffee-manager-2nd`
* /usr/share/elpusk/programdata/00000006/coffee_manager/elpusk-hid-d
  * [[elpusk-hid-d.json]] : [[elpusk-hid-d]] 초기화 파일.
* /usr/share/elpusk/programdata/00000006/coffee_manager/data/server/
  * [[coffee_server.crt]] : 서버([[elpusk-hid-d]]) 의 certificate.
  * [[coffee_server.key]] : 서버([[elpusk-hid-d]]) 의 private key file.
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/
  * [[elpusk-hid-d]]의 virtual drive 의 root 폴더.
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/temp/
  * [[elpusk-hid-d]]에서 사용 하는 임시 폴더.
* /var/log/elpusk/00000006/coffee_manager/elpusk-hid-d/
  * [[elpusk-hid-d]] 로그 파일 저장.
* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_dll/
  * [[tg_lpu237_dll.ini]] libtg_lpu237_dll.so 초기화 파일.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_dll/
  * [[libtg_lpu237_dll.so]] 로그 파일 저장.(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_dll/
  * [[libtg_lpu237_dll.so]] 로그 파일 저장.(executed by another)

* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[tg_lpu237_ibutton.ini]] libtg_lpu237_ibutton.so 초기화 파일.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[libtg_lpu237_ibutton.so]] 로그 파일 저장.(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[libtg_lpu237_ibutton.so]] 로그 파일 저장.(executed by another)

* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_fw/
  * [[tg_lpu237_fw.ini]] libtg_lpu237_fw.so 초기화 파일.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_fw/
  * [[libtg_lpu237_fw.so]] 로그 파일 저장.(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_fw/
  * [[libtg_lpu237_fw.so]] 로그 파일 저장.(executed by another)

* /usr/share/elpusk/program/00000006/coffee_manager/bin/
  * [[elpusk-hid-d]] : 서버 및 장비 관리자 파일.
* /usr/share/elpusk/program/00000006/coffee_manager/so/ : SO file 만
  * [[libtg_rom.so]] : [[libtg_lpu237_fw.so]] 에서 사용하는 so file 로 rom 파일을 편하게 사용 할 수 있는 함수를 지원.
  * [[libtg_lpu237_dll.so]] : windows의 기존 [[tg_lpu237_dll.dll]] 기능에 대응 하는 so file. 
  * [[libtg_lpu237_fw.so]] : lpu237 bootloader를 사용 할 수 있는 so file. 내부적으로 [[libtg_rom.so]]를 바인딩해서 사용함.
  * [[libtg_lpu237_ibutton.so]] : windows의 기존 [[tg_lpu237_ibutton.dll]] 기능에 대응 하는 so file.

# 문제점
* [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 에서 사용 하려면, [firefox](https://ko.wikipedia.org/wiki/모질라_파이어폭스) 설정을 변경해야 함.
* 제거 시, `sudo dpkg -P coffee-manager-2nd` 하면, 제거 실패 할 때 있음. htop 으로 보면, elpusk-hid-d 가 계속 살아 있음.  다시 시도 하면, 제거 됨.  

# 현재 기능
* lpu237 장비만 인식.
* wss 로 connect, disconnect, get device list, open close, send, receive, transmit, cancel 사용 가능.
* 인스톨시 self-signed root ca 인증서 자동 발급 후, 자동 등록 가능.
