This dynamic library provides USB HID device IO to [[elpusk-hid-d.exe]] and [[lpu230_update]].
* the starting version is from v1.0.
  - Windows : dev_lib.dll ( 32 bits and 64 bits )
  - Linux : libdev_lib.so ( 64 bits )
* Don't use this library except this project manager.

# prototype

## int _CALLTYPE_ dev_lib_on(void *p_log)
* win & linux
* initialize this library.
* this function must be called before using another ,only one time.

## int _CALLTYPE_ dev_lib_off()
* win & linux
* deinitialize this library.
* this function must be called before terminating a application to release all resource of thi s library,only one time.

## std::mutex* _CALLTYPE_ dev_lib_get_mutex()
* win & linux
* get muetx of lib. Don't free return memory.

## void* _CALLTYPE_ dev_lib_constrcutor(int n_remove_all_zero_in_report)
* win & linux
* constructs inner object instane(api_brige).
* n_remove_all_zero_in_report
  - 1 - Discard the received values if the report contains only zeros.
  - 0 - Don't discard.
* return - address of api_brige instance.

## void _CALLTYPE_ dev_lib_destructor(void* p_instance)
* win & linux
* desctructs inner object instane(api_brige).
* p_instance - the return of dev_lib_constrcutor().

## int _CALLTYPE_ dev_lib_is_ini(void* p_instance)
* win & linux
* Check its initialization status.
* p_instance - the return of dev_lib_constrcutor().
* return
  - 1 - ini success.
  - 0 - ini failure.

## typedef std::tuple<std::string, unsigned short, unsigned short, int, std::string> type_tuple_dev_lib_usb_id;
* usb id tuple
  - 1'st - std::string, device path,
  - 2'nd - unsigned short, usb vendor id,
  - 3'th - unsigned short, usb product id,
  - 4'th - int, usb interface number,
  - 5'th - std::string, extra data

## typedef std::set< type_tuple_dev_lib_usb_id> type_set_tuple_dev_lib_usb_id;
* set of usb id tuple

## type_set_tuple_dev_lib_usb_id* _CALLTYPE_ dev_lib_hid_enumerate(void* p_instance)
* win & linux
* get connected information of devices.
* p_instance - the return of dev_lib_constrcutor().
* return - address of "set usb id tuple".

## void _CALLTYPE_ dev_lib_hid_enumerate_free(type_set_tuple_dev_lib_usb_id*p_tuple)
* win & linux
* free dev_lib_hid_enumerate() return.
* p_tuple - dev_lib_hid_enumerate() return.

## std::tuple<bool, int, bool>* _CALLTYPE_ dev_lib_is_open(void* p_instance, const char* path)
* win & linux
* Check its open-status.
* p_instance - the return of dev_lib_constrcutor().
* path - primitive type device path.
* return
  - std::get<0> - true : open ok, false : not open.
  - std::get<1> - the opened device of the index of inner map.
  - std::get<2> - true : exclusive open, false : shared open or not open.

## void _CALLTYPE_ dev_lib_is_open_free(std::tuple<bool, int, bool>*p_tuple)
* win & linux
* free memory of the tuple returned by dev_lib_is_open().
* p_tuple - pointer of the tuple returned by dev_lib_is_open()

## int _CALLTYPE_ dev_lib_api_open_path(void* p_instance, const char* path)
* win & linux
* open device. 
  - In windows, open with FILE_SHARE_READ|FILE_SHARE_WRITE flag.
  - In linux, open by libusb_open().
* p_instance - the return of dev_lib_constrcutor().
* path - primitive type device path.
* return 
  - -1 - error( including already open status )
  - else - the primitive type inner map index of map(m_map_hid_dev)

## void _CALLTYPE_ dev_lib_api_close(void* p_instance, int n_primitive_map_index);
* win & linux
* close device. internally, hid_close() will be called.
* p_instance - the return of dev_lib_constrcutor().
* n_primitive_map_index - the return of dev_lib_api_open_path().(m_map_hid_dev)

## int _CALLTYPE_ dev_lib_api_set_nonblocking(void* p_instance, int n_primitive_map_index, int nonblock);
* win & linux
set blocking mode.(hid_set_nonblocking())
* p_instance - the return of dev_lib_constrcutor().
* nonblock
  - 0 - blocking mode.
  - 1 - nonblocking mode.
* return - 0 : success, -1 : error.

## int _CALLTYPE_ dev_lib_api_get_report_descriptor(void* p_instance, int n_primitive_map_index, unsigned char* buf, size_t buf_size);
* win & linux
* get report descriptor.(hid_get_report_descriptor())
* p_instance - the return of dev_lib_constrcutor().
* n_primitive_map_index - primitive type map index(m_map_hid_dev)
* buf - the buffer of returned report descriptor.
* buf_size - the size of buf(unit byte)
* return -1 : error, else : the size of saved data(on buf).

## int _CALLTYPE_ dev_lib_api_write(void* p_instance, int n_primitive_map_index, const unsigned char* data, size_t length, int next);
* win & linux
* send data to device.(hid_write())
* p_instance - the return of dev_lib_constrcutor().
* n_primitive_map_index - primitive type map index(m_map_hid_dev)


## int _CALLTYPE_ dev_lib_api_read(void* p_instance, int n_primitive_map_index, unsigned char* data, size_t length, size_t n_report);
* win & linux
* p_instance - the return of dev_lib_constrcutor().
* data - the buffer of tx data.
* length - the size of data(unit byte)
* next - type_next_io : _mp::type_next_io type
* return -1 : error, else : the size of sent data(on buf).

## const wchar_t* _CALLTYPE_ dev_lib_api_error(void* p_instance, int n_primitive_map_index);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## void _CALLTYPE_ dev_lib_set_req_q_check_interval_in_child(void* p_instance, long long n_interval_mmsec);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## void _CALLTYPE_ dev_lib_set_hid_write_interval_in_child(void* p_instance, long long n_interval_mmsec);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## void _CALLTYPE_ dev_lib_set_hid_read_interval_in_child(void* p_instance, long long n_interval_mmsec);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## long long _CALLTYPE_ dev_lib_get_req_q_check_interval_in_child(void* p_instance);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## long long _CALLTYPE_ dev_lib_get_hid_write_interval_in_child(void* p_instance);
* win & linux
* p_instance - the return of dev_lib_constrcutor().

## long long _CALLTYPE_ dev_lib_get_hid_read_interval_in_child(void* p_instance);
* win & linux
* p_instance - the return of dev_lib_constrcutor().
