This program runs as a Windows service and is automatically executed when the computer boots.

The service can start or stop [[elpusk-hid-d.exe]].

# Initialization File
During the initialization process at startup:
- In the release version, the service reads the file(%ProgramData%\elpusk\00000006\coffee_service\coffee_service.json) During the initialization process at startup:

# Log Files
- The log file storage folder is
%ProgramData%\elpusk\00000006\coffee_manager\coffee_service\log.
- The generated log file name follows the format coffee_service-MMDDHHmmss-systemtick-pidx.txt.
For example, if the process runs on March 27, 2015, at 18:35:28 and log creation is enabled, the log file name will be:
%ProgramData%\elpusk\00000006\coffee_manager\coffee_service\log\coffee_service-0327183528-001223671-pid000018800.txt.
- If the log folder does not exist, it will be created automatically.
- When the process runs, any log files older than 3 days are automatically deleted.
