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
* constructs inner object instane.

## void _CALLTYPE_ dev_lib_destructor(void* p_instance);
## int _CALLTYPE_ dev_lib_is_ini(void* p_instance);
## typedef std::tuple<std::string, unsigned short, unsigned short, int, std::string> type_tuple_dev_lib_usb_id;
## typedef std::set< type_tuple_dev_lib_usb_id> type_set_tuple_dev_lib_usb_id;
## type_set_tuple_dev_lib_usb_id* _CALLTYPE_ dev_lib_hid_enumerate(void* p_instance);
## void _CALLTYPE_ dev_lib_hid_enumerate_free(type_set_tuple_dev_lib_usb_id*p_tuple);
## std::tuple<bool, int, bool>* _CALLTYPE_ dev_lib_is_open(void* p_instance, const char* path);
## void _CALLTYPE_ dev_lib_is_open_free(std::tuple<bool, int, bool>*p_tuple);
## int _CALLTYPE_ dev_lib_api_open_path(void* p_instance, const char* path);
## void _CALLTYPE_ dev_lib_api_close(void* p_instance, int n_primitive_map_index);
## int _CALLTYPE_ dev_lib_api_set_nonblocking(void* p_instance, int n_primitive_map_index, int nonblock);
## int _CALLTYPE_ dev_lib_api_get_report_descriptor(void* p_instance, int n_primitive_map_index, unsigned char* buf, size_t buf_size);
## int _CALLTYPE_ dev_lib_api_write(void* p_instance, int n_primitive_map_index, const unsigned char* data, size_t length, int next);
## int _CALLTYPE_ dev_lib_api_read(void* p_instance, int n_primitive_map_index, unsigned char* data, size_t length, size_t n_report);
## const wchar_t* _CALLTYPE_ dev_lib_api_error(void* p_instance, int n_primitive_map_index);

## void _CALLTYPE_ dev_lib_set_req_q_check_interval_in_child(void* p_instance, long long n_interval_mmsec);
## void _CALLTYPE_ dev_lib_set_hid_write_interval_in_child(void* p_instance, long long n_interval_mmsec);
## void _CALLTYPE_ dev_lib_set_hid_read_interval_in_child(void* p_instance, long long n_interval_mmsec);

## long long _CALLTYPE_ dev_lib_get_req_q_check_interval_in_child(void* p_instance);
## long long _CALLTYPE_ dev_lib_get_hid_write_interval_in_child(void* p_instance);
## long long _CALLTYPE_ dev_lib_get_hid_read_interval_in_child(void* p_instance);
