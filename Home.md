Welcome to the publish.framework.coffee.2nd wiki!

# coffee manager(v2.x)

This project aims to implement a platform for communication with custom USB HID devices using a secure WebSocket protocol.

coffee manager will only be built for Windows11 x86, x64, Debian 12 x64, and Ubuntu 24.04 LTS.

<img width="797" height="770" alt="image" src="https://github.com/user-attachments/assets/0f260ea4-3314-4deb-b1c0-f9ed52ac2c15" />

# Files installed in the distribution version
* Executable files- [[elpusk-hid-d.exe]], [[coffee_service.exe]], [[lpu230_update]]
* Library files - [[dev_lib.dll]], [[tg_lpu237_dll.dll]], [[tg_lpu237_ibutton.dll]],  [[tg_lpu237_fw.dll]], [[tg_lpu237_tools.dll]], [[tg_rom.dll]].
* OPOS Service Objects - [[OposLpu230.dll]], [[OposLpu230Lock.dll]].
* Initialization files - [[elpusk-hid-d.json]], [[tg_lpu237_dll.ini]], [[tg_lpu237_ibutton.ini]], [[coffee_service.json]]
* Certificate-related files - [[coffee_server.crt]], [[coffee_server.key]]

# The folder structure after installation is as follows:
## Windows11 : coffee-manager-2nd_2.x_amd64.msi, coffee-manager-2nd_2.x_x86.msi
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
  * [[lpu230_update]] : lpu23x device firmware update program.(from pkg v2.1)

* %ProgramFiles%\\elpusk\\00000006\\coffee_manager\\dll\\x86 : 32 bits [dll](https://en.wikipedia.org/wiki/Dynamic-link_library) only
  * [[dev_lib.dll]] : For device io, this is used in [[elpusk-hid-d.exe]] and [[lpu230_update]]
  * [[tg_rom.dll]] : It consists of functions that support the rom file format and is used in [[tg_lpu237_fw.dll]] and [[lpu230_update]].
  * [[tg_lpu237_dll.dll]] : A library to support reading msr in coffee manager. 
  * [[tg_lpu237_fw.dll]] : A library that supports the lpu237 bootloader using [[tg_rom.dll]].(from pkg v2.11)
  * [[tg_lpu237_ibutton.dll]] : A library to support reading i-button in coffee manager.  
  * [[tg_lpu237_tools.dll]] : A library to support simple lpu237 device setting. 
  * [[OposLpu230.dll]] : MSR Service Object of OPOS.
  * [[OposLpu230Lock.dll]] : KeyLOck Service Object of OPOS.

* %ProgramFiles%\\elpusk\\00000006\\coffee_manager\\dll\\x64 : 64 bits [dll](https://en.wikipedia.org/wiki/Dynamic-link_library) only
  * [[dev_lib.dll]] : For device io, this is used in [[elpusk-hid-d.exe]] and [[lpu230_update]]
  * [[tg_rom.dll]] : It consists of functions that support the rom file format and is used in [[tg_lpu237_fw.dll]] and [[lpu230_update]].
  * [[tg_lpu237_dll.dll]] : A library to support reading msr in coffee manager. 
  * [[tg_lpu237_fw.dll]] : A library that supports the lpu237 bootloader using [[tg_rom.dll]].(from pkg v2.11)
  * [[tg_lpu237_ibutton.dll]] : A library to support reading i-button in coffee manager.  

## Debian12 : coffee-manager-2nd_2.x_amd64.deb
* installation : `sudo dpkg -i coffee-manager-2nd_2.x_amd64.deb`
* uninstallation : `sudo dpkg -P coffee-manager-2nd`
* /usr/share/elpusk/programdata/00000006/coffee_manager/elpusk-hid-d
  * [[elpusk-hid-d.json]] : [[elpusk-hid-d]] Initialization file.
* /usr/share/elpusk/programdata/00000006/coffee_manager/data/server/
  * [[coffee_server.crt]] : server([[elpusk-hid-d]]) certificate.
  * [[coffee_server.key]] : server([[elpusk-hid-d]]) private key file.
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/
  * Root folder of the virtual drive for [[elpusk-hid-d]].
* /usr/share/elpusk/programdata/00000006/coffee_manager/root/temp/
  * Temporary folder used by [[elpusk-hid-d]].
* /var/log/elpusk/00000006/coffee_manager/elpusk-hid-d/
  * Log file storage for [[elpusk-hid-d]].
* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_dll/
  * [[tg_lpu237_dll.ini]] libtg_lpu237_dll.so Initialization file.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_dll/
  * Log file storage for [[libtg_lpu237_dll.so]].(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_dll/
  * Log file storage for [[libtg_lpu237_dll.so]].(executed by another)

* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_ibutton/
  * [[tg_lpu237_ibutton.ini]] libtg_lpu237_ibutton.so Initialization file.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_ibutton/
  * Log file storage for [[libtg_lpu237_ibutton.so]].(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_ibutton/
  * Log file storage for [[libtg_lpu237_ibutton.so]].(executed by another)

* /usr/share/elpusk/programdata/00000006/coffee_manager/tg_lpu237_fw/
  * [[tg_lpu237_fw.ini]] libtg_lpu237_fw.so Initialization file.
* /var/log/elpusk/00000006/coffee_manager/tg_lpu237_fw/
  * Log file storage for [[libtg_lpu237_fw.so]].(executed by root)
* ~/.elpusk/log/00000006/coffee_manager/tg_lpu237_fw/
  * Log file storage for [[libtg_lpu237_fw.so]].(executed by another)

* /usr/share/elpusk/program/00000006/coffee_manager/bin/
  * [[elpusk-hid-d]] : secure websocket server and device manager.
  * [[lpu230_update]] : lpu23x device firmware update program.(from pkg v2.1)
    - lpu230_update is executed by elpusk-hid-d for firmware updates, or it can be run independently.
    - The libraries libdev_lib.so and libtg_rom.so used by lpu230_update must be located either in the same directory as lpu230_update or in /usr/share/elpusk/program/00000006/coffee_manager/so/.
    - lpu230_update must always be executed with root privileges.
    - When lpu230_update is run from /usr/share/elpusk/program/00000006/coffee_manager/bin/, the log file is created at /var/log/elpusk/00000006/coffee_manager/lpu230_update.
    - When executed from any other directory, the log file is created in the same directory as the lpu230_update executable.

* /usr/share/elpusk/program/00000006/coffee_manager/so/ : SO file 만
  * [[libdev_lib.so]] : For device io, this is used in [[elpusk-hid-d]] and [[lpu230_update]]
  * [[libtg_rom.so]] : be used by [[lpu230_update]] and [[libtg_lpu237_fw.so]]. for supporting, rom file operatoin.
  * [[libtg_lpu237_dll.so]] : so file that corresponds to the tg_lpu237_dll.dll of Windows.
  * [[libtg_lpu237_fw.so]] : so file that supports the lpu237 bootloader. It internally binds and uses libtg_rom.so.~~
  * [[libtg_lpu237_ibutton.so]] : so file that corresponds to the tg_lpu237_ibutton.dll of Windows.

# Problems
* To use it in [firefox](https://en.wikipedia.org/wiki/Firefox), you need to manually change [firefox](https://en.wikipedia.org/wiki/Firefox) settings.
  - Even after installing the.deb file, Firefox cannot recognize self-signed certificates due to......
  - Download the self-signed certificate file (e.g., .crt or .cer format).
  - Open Firefox, click the menu (☰) → Settings (or Options → Privacy & Security).
  - Scroll to Certificates, select View Certificates.
  - Go to the Authorities tab → Import → Choose the certificate file.( /usr/local/share/ca-certificates/ca-coffee_server.crt )
  - Check "Trust this CA id Identify websites" in "Downloading Certificate" dialog.
  - Restarts Firefox.(tested v 141.0)

# The current features
* supports lpu237 only.
* connect, disconnect, get device list, open close, send, receive, transmit and cancel can be used to wss.
* A self-signed root CA certificate is automatically issued and registered during installation.
* lpu237 device firmware update.