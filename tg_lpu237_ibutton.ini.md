이 파일은 [[tg_lpu237_ibutton.dll]](linux 에서는 libtg_lpu237_ibutton.so) 가 실행 될 때 필요한 설정 값을 저장하고. [[tg_lpu237_ibutton.dll]] 가 시작하면서 자동으로 로딩 된다.

Windows ini 파일 형식을 사용하고,

기본 파일 내용은 아래와 같다.
```ini
[common]
name = "tg_lpu237_ibutton"
version = "2.0"
description = "lpu237 ibutton functionality dynamic library"
date = "06262025"

[log]
enable = 1
;Delete logs older than "days" days at startup
days = 3

;loglevel = 3 - Deprecated from version 6.0 or later.
;logtimestemp = 1 - Deprecated from version 6.0 or later.
;logtimetick = 1 - Deprecated from version 6.0 or later.

; IO control
[control]
; 0 - default(if the coffee manager v2.0 or later  is running, use it, else use directIO),  1 - use directIO. 2 - use coffee manager v2.0 or later
io = 0

; websocket
[websocket]
msec_timeout_ws_client_wait_for_connect_api = 200000
msec_timeout_ws_client_wait_for_async_connect_complete_in_wss = 5000
msec_timeout_ws_client_wait_for_ssl_handshake_complete = 6000
msec_timeout_ws_client_wait_for_websocket_handshake_complete_in_wss = 5000
msec_timeout_ws_client_wait_for_idle_in_wss = -1 ; infinite timeout

msec_timeout_ws_client_wait_for_websocket_handshake_complete_in_ws = 30000
msec_timeout_ws_client_wait_for_idle_in_ws = -1 ; infinite timeout
msec_timeout_ws_client_wait_for_async_connect_complete_in_ws = 500
```
- common section
  - name : 확장자를 제외한 실행 파일 이름.
  - version : 이 초기화 파일의 형식 버전.
  - description : 추가 정보.
  - 초기화 파일의 형식 생성 날짜 MMDDYYYY
- log section
  - enable : 1 이면, 로그 파일을 생성(기본값), 0 이면, 로그 파일 없음.
  - days : 프로그램이 시작 될 때, 이 값 이전 날짜의 로그 파일은 자동 삭제.
- control section
  - io : Windows 에서만 의미가 있고, [[tg_lpu237_ibutton.dll]] 가 장비와 통신하는 방식을 결정.
    + 0 : [[elpusk-hid-d.exe]] 가 실행 중이면, [[elpusk-hid-d.exe]] 를 이용하여 장비와 통신, 아니면, Windows API 를 이용해서 장비와 직접 통신.
    + 1 : Windows API 를 이용해서 장비와 직접 통신.
    + 2 : [[elpusk-hid-d.exe]] 를 이용하여 장비와 통신.
- websocket section
  - msec_timeout_ws_client_wait_for_connect_api : mm second. secure websocket server 와 연결하는 걸리는 총 시간.
  - msec_timeout_ws_client_wait_for_async_connect_complete_in_wss : mm second. secure websocket server 와 TCP 연결하는 걸리는 총 시간.
  - msec_timeout_ws_client_wait_for_ssl_handshake_complete : mm second timeout 값으로, handshake 완료에 걸리는 시간.
  - msec_timeout_ws_client_wait_for_websocket_handshake_complete_in_wss : mm second timeout 값으로, SSL/TLS handshake 완료에 걸리는 시간.
  - msec_timeout_ws_client_wait_for_idle_in_wss :  mm second timeout 값으로, secure websocket 연결 후, 서버와 클라이언트 간 송수신이 없을 수 있는 시간.( -1 은 timeout 값이 무한대 )
