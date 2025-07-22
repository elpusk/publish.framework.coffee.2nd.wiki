elpusk-hid-d is a processor responsible for server and device manager functions.

elpusk-hid-d communicates with the client using the JSON format. 
The data names and values used in this protocol are as follows.
- Windows : elpusk-hid-d.exe
- Linux : elpusk-hid-d
---

# Protocol Data Names and Values

The protocol uses the following data names and values:

- **request_type**: String type, indicates the transmission direction.
  - `"T"`: Sent from client to server.
  - `"R"`: Sent from server to client.
  - `"S"`: Used to trigger system events within the server. Clients will receive these system events.
  - `"I"`: Used internally by the server.

- **session_number**: Numeric type, represents the session number established between server and client.
  - Expressed as a positive integer in hexadecimal, not equal to `0xFFFFFFFF`.

- **packet_owner**: String type, distinguishes whether the request is for the elpusk-hid-d or a specific device.
  - `"M"`: For elpusk-hid-d.
  - `"D"`: For individual devices.

- **device_index**: Numeric type, the index of the device managed by the elpusk-hid-d when the request is device-specific.
  - For device-related commands, a positive integer not equal to 0.
  - For commands unrelated to devices (when `action_code` is uppercase), set to 0.

- **action_code**: String type, specifies the requested action.
  - `"U"`: Used in server responses when the received packet lacks an `action_code`.
  - `"E"`: [[Echo request]] - elpusk-hid-d echoes the received value as-is.
  - `"L"`: [[Get device list request]] - Retrieve the list of available devices.
  - `"S"`: [[Control show request]] - Don't use request.(Deprecated)
  - `"P"`: [[Device plugged-in notification]] - Sent to all clients with `request_type` = "S" when a new device is connected.
  - `"C"`: Used only in the JavaScript library to terminate the connection to the server.
  - `"F"`: [[File operation]] - Perform file operations on the [[elpusk-hid-d virtual drive]].
  - `"A"`: [[Advance operation]] - Perform advanced functions (e.g., setting or reading session names).
  - ~~`"K"`: [[Kernel operation]] - Send commands to the elpusk-hid-d's [[kernel]].~~
  - `"b"`: [[Independent bootloader request]] - Set information or update firmware for an independent bootloader (not triggered by a bootloader execution command), only for lpu237 device.
  - `"o"`: [[Device open request]] - Open a specific device.
  - `"c"`: [[Device close request]] - Close a specific device. If `request_type` = "S", indicates the server automatically closed the device due to removal.
  - `"s"`: [[Device send request]] - Send data to a specific device.
  - `"r"`: [[Device receive request]] - Receive data from a specific device.
  - `"t"`: [[Device transmit request]] - Send and receive data to/from a specific device.
  - `"x"`: [[Device cancel request]] - Cancel an ongoing operation on a specific device.
  - ~~`"0"`: [[Bootloader request]] - Set information or execute the bootloader for the device in use.~~

- **in_id**: Numeric type.
  - For USB HID devices, the report number for data to be received from the device.
  - For non-HID custom USB devices, the pipe number for receiving data.
  - If unspecified, interpreted as 0.

- **out_id**: Numeric type.
  - For USB HID devices, the report number for data to be sent to the device.
  - For non-HID custom USB devices, the pipe number for sending data.
  - If unspecified, interpreted as 0.

- **data_field_type**: String type, specifies the data format of `data_field`.
  - `"H"`: `data_field` is a binary string represented in hexadecimal.
  - `"S"`: `data_field` is a string or string array.

- **data_field**: String, string array, or hexadecimal binary string, represents data sent/received between server and client.
  - elpusk-hid-d sends binary data to clients as a delimiter-free string (e.g., binary `0x00, 0x01, 0x02, 0x03, 0x0A` is sent as `"000102030a"`).
  - Strings are sent as a UTF-8 encoded array with one element.
  - Multiple strings are sent as an array of UTF-8 strings.
  - When clients send binary data, it must be a hexadecimal string. Bytes can be space-separated or concatenated (e.g., `"000102030a"` or `"00 01 02 03 0a"`). The string length must be a multiple of 2 if no delimiters are used.
  - For `data_field_type` = "H", the maximum size is 1,048,576 + 1,024 bytes (1.1 MB) when converted to binary.
  - For `data_field_type` = "S", the maximum size is 1,048,576 + 1,024 characters (1.1 M characters), including two null characters for string termination and one null character per string in an array for separation.

# Common Responses

- **Invalid JSON packet**:
  - `request_type`: `"R"`
  - `session_number`: As received, or `0xFFFFFFFF` if absent.
  - `packet_owner`: As received, or `"M"` if absent.
  - `device_index`: As received, or 0 if absent.
  - `action_code`: As received, or `"U"` if absent.
  - `in_id`: As received, or 0 if absent.
  - `out_id`: As received, or 0 if absent.
  - `data_field_type`: `"S"`
  - `data_field`: String array `["error", "json"]`

- **Session number mismatch**:
  - `request_type`: `"R"`
  - `session_number`: As received.
  - `packet_owner`: As received.
  - `device_index`: As received.
  - `action_code`: As received.
  - `in_id`: As received.
  - `out_id`: As received.
  - `data_field_type`: `"S"`
  - `data_field`: String array `["error", "session"]`

- **Invalid request_type (not "T")**:
  - `request_type`: `"R"`
  - `session_number`: As received.
  - `packet_owner`: As received.
  - `device_index`: As received.
  - `action_code`: As received.
  - `in_id`: As received.
  - `out_id`: As received.
  - `data_field_type`: `"S"`
  - `data_field`: String array `["error", "request_type"]`

# Error Cause Strings

When the server responds with an `"error"` string, it includes an error cause string in a string array. Defined error causes are:

- `"json"`: Invalid JSON packet received from the client.
- `"session"`: Session number mismatch between received packet and current session.
- `"request_type"`: Received `request_type` is not `"T"`.
- `"device_path"`: Device path missing in the received packet.
- `"device_object"`: Requested device is not currently connected.
- `"action_code"`: Unsupported `action_code`.
- `"device_open"`: Failed to open device or device is in use by another session.
- `"device_not_open"`: Device not opened before the command.
- `"device_close"`: Failed to close device or device is already closed.
- `"device_operation"`: Error during device communication.
- `"device_misformat"`: Device firmware update request does not meet specifications.
- `"device_subsystem"`: Error in elpusk-hid-d subsystem execution.
- `"device_busy_for_update"`: Device is undergoing firmware update.
- `"overflow_buffer"`: Send/receive buffer size exceeded.

# System Events

- **Unplugged Device**:
  - **Condition**: Triggered when a connected device, opened by a client, is disconnected.
  - **Sent to**: The client that opened the device.
  - **Event Message**:
    - `request_type`: `"S"`
    - `packet_owner`: `"D"`
    - `action_code`: `"c"` (indicates automatic device close).
    - `data_field_type`: `"S"`
    - `data_field`: String array with one element containing the device path.

- **Plugged-in Device**:
  - **Condition**: Triggered when a new device is connected.
  - **Sent to**: All clients.
  - **Event Message**:
    - `request_type`: `"S"`
    - `session_number`: `0xFFFFFFFF`
    - `packet_owner`: `"M"`
    - `action_code`: `"P"`
    - `data_field_type`: `"S"`
    - `data_field`: String array with one element containing the device path.

# Single Instance
- The processor allows only a single instance.

# Initialization File

- During execution, the processor initializes by reading:
  - Windows : `%ProgramData%\\elpusk\\00000006\\coffee_manager\\elpusk-hid-d\\elpusk-hid-d.json`
  - Linux : `/usr/share/elpusk/programdata/00000006/coffee_manager/elpusk-hid-d/elpusk-hid-d.json`

# Log Files

- **Log Folder**
  - Windows : `%ProgramData%\\elpusk\\00000006\\coffee_manager\\elpusk-hid-d\\log`
  - Linux : `/var/log/elpusk/00000006/coffee_manager/elpusk-hid-d/`
- **Log File Name**: Named as `elpusk-hid-d-MMDDHHmmss-systick9-pid9.txt` (e.g., for March 27, 2015, 18:35:28, systemtick 022684265, process id 000010280,  the file is )
  - Windows : `%ProgramData%\\elpusk\\00000006\\coffee_manager\\log\\elpusk-hid-d-0327183528-022684265-pid000010280.txt`.
  - Linux : `/var/log/elpusk/00000006/coffee_manager/elpusk-hid-d/elpusk-hid-d-0327183528-022684265-pid000010280.txt`
- **Folder Creation**: The log folder is automatically created if it does not exist.
- **Log Retention**: Log files older than 3 days are automatically deleted upon processor execution.

# Certificate Files

- **Server Certificate**:
  - Windows
    + **Release Mode**: `%ProgramData%\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.crt`
    + **Debug Mode**: `C:\\job\\library.cpp.lpu230\\shared\\data_for_debug\\cert\\coffee_server.crt`
  - Linux
    + **Release Mode**: `/usr/share/elpusk/programdata/00000006/coffee_manager/data/server/coffee_server.crt`
    + **Debug Mode**: `/home/tester/projects/LiElpuskHidDaemon/bin/x64/Debug/coffee_server.crt`

- **Server Private Key**:
  - Windows
    + **Release Mode**: `%ProgramData%\\elpusk\\00000006\\coffee_manager\\data\\server\\coffee_server.key`
    + **Debug Mode**: `C:\\job\\library.cpp.lpu230\\shared\\data_for_debug\\cert\\coffee_server.key`
  - Linux
    + **Release Mode**: `/usr/share/elpusk/programdata/00000006/coffee_manager/data/server/coffee_server.key`
    + **Debug Mode**: `/home/tester/projects/LiElpuskHidDaemon/bin/x64/Debug/coffee_server.key`

