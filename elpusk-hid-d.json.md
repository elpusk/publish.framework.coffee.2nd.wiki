이 파일은 [[elpusk-hid-d.exe]](linux 에서는 elpusk-hid-d) 가 실행 될 때 필요한 설정 값을 저장하고. [[elpusk-hid-d.exe]] 가 시작하면서 자동으로 로딩 된다.

[JSON](https://ko.wikipedia.org/wiki/JSON) 형식을 사용하고,

기본 파일 내용은 아래와 같다.

```json
{
  "name": "elpusk-hid-d",
  "version": "2.0",
  "description": "secure websocket server and device manager",
  "date": "06262025",

  "log_enable": "true",
  "log_days": 3,

  "port": 443,
  "msec_timeout_ws_server_wait_for_websocket_upgrade_req_of_client": 7000,
  "msec_timeout_ws_server_wait_for_idle": -1,
  "msec_timeout_ws_server_wait_for_ssl_handshake_complete": 5000
}
```
- name : 확장자를 제외한 실행 파일 이름.
- version : 이 초기화 파일의 형식 버전.
- description : 추가 정보.
- date : 초기화 파일의 형식 생성 날짜 MMDDYYYY
- log_enable : "true" 이면, 로그 파일을 생성(기본값), "false" 이면, 로그 파일 없음.
- log_days : 프로그램이 시작 될 때, 이 값 이전 날짜의 로그 파일은 자동 삭제.
- port : [[elpusk-hid-d.exe]] 에 의해 실행되는 secure websocket server 가 사용하는 포트.
- msec_timeout_ws_server_wait_for_websocket_upgrade_req_of_client : mm second timeout 값으로, HTTP 연결 후, 클라이언트가 HTTP 프로토콜을 사용하여 서버에 현재 HTTP 연결을 웹소켓 프로토콜로 전환해 달라는 요청이 올 때 까지 기다리는 시간.( -1 은 timeout 값이 무한대 )
- msec_timeout_ws_server_wait_for_idle : mm second timeout 값으로, secure websocket 연결 후, 서버와 클라이언트 간 송수신이 없을 수 있는 시간.
- msec_timeout_ws_server_wait_for_ssl_handshake_complete : mm second timeout 값으로, SSL/TLS handshake 완료에 걸리는 시간.