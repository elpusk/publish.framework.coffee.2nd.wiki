이 파일은 [[coffee_service.exe]] 가 실행 될때 필요한 설정값을 저장 하고 있다.

형식은 아래와 같다.
``` json
{
  "name": "coffee_service",
  "version": "2.0",
  "description": "Start or stop a elpusk-hid-d",
  "date": "06262025",

  "log_enable": "true",
  "log_days": 3,

  "process_check_interval_sec": 10,
  "command_line": "%ProgramFiles%\\elpusk\\00000006\\coffee_manager\\bin\\elpusk-hid-d.exe",
  "working_directory": "%ProgramFiles%\\elpusk\\00000006\\coffee_manager\\bin"
}
```