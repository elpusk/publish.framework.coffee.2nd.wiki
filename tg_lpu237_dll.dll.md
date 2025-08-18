This dynamic library provides LPU237 MSR functionality to native applications.

- the starting version is from v6.0.( secure websocket client type )
  - Windows : tg_lpu237_dll.dll ( 32 bits and 64 bits )
  - Linux : libtg_lpu237_dll.so ( 64 bits )
- Mutually exclusive use : To communicate with an LPU237, if one process opens a communication channel using `LPU237_open()`, another process cannot open a communication channel.

# prototype 
## unsigned long _CALLTYPE_ LPU237_dll_on()
- win & linux 
- initialize this library.
- this function must be called before using another ,only one time. 

## unsigned long _CALLTYPE_ LPU237_dll_off()
- win & linux
- deinitialize this library.
- this function must be called before terminating a application to release all resource of thi s library,only one time. 

## unsigned long _CALLTYPE_ LPU237_get_list(wchar_t* ssDevPaths)
- win & linux
- get all connected lpu237 msr path.

## unsigned long _CALLTYPE_ LPU237_get_list_w(wchar_t* ssDevPaths);
- win
- deprecated, the new project don't use this function.
- get all connected lpu237 msr path.

## unsigned long _CALLTYPE_ LPU237_get_list_a(char* ssDevPaths);
- win
- deprecated, the new project don't use this function.
- get all connected lpu237 msr path.

## HANDLE _CALLTYPE_ LPU237_open(const wchar_t* sDevPath);
- win & linux
- open a lpu237 msr communication channel with device path exclusively.

## HANDLE _CALLTYPE_ LPU237_open_w(const wchar_t* sDevPath);
- win
- deprecated, the new project don't use this function.
- open a lpu237 msr communication channel with device path exclusively.

## HANDLE _CALLTYPE_ LPU237_open_a(const char* sDevPath);
- win
- deprecated, the new project don't use this function.
- open a lpu237 msr communication channel with device path exclusively.

## unsigned long _CALLTYPE_ LPU237_close(HANDLE hDev);
- win & linux
- close a lpu237 msr communication channel.

## unsigned long _CALLTYPE_ LPU237_enable(HANDLE hDev);
- win & linux
- when msr reading event is occurred, receive a magnetic card data.

## unsigned long _CALLTYPE_ LPU237_disable(HANDLE hDev);
- win & linux
- although a msr reading event is occurred, ignore a magnetic card data.

## unsigned long _CALLTYPE_ LPU237_cancel_wait_swipe(HANDLE hDev);
- win & linux
- cancel the waiting a msr reading event.

## unsigned long _CALLTYPE_ LPU237_wait_swipe_with_waits(HANDLE hDev);
- win
- deprecated, the new project don't use this function.
- starts the waiting a msr reading event with sync style.

## unsigned long _CALLTYPE_ LPU237_wait_swipe_with_callback(HANDLE hDev, type_callback pFun, void* pParameter);
- win & linux
- starts the waiting a msr reading event with callabck async style.

## unsigned long _CALLTYPE_ LPU237_wait_swipe_with_message(HANDLE hDev, HWND hWnd, UINT nMsg);
- win
- deprecated, the new project don't use this function.
- starts the waiting a msr reading event with Windows message style.

## unsigned long _CALLTYPE_ LPU237_get_data(unsigned long dwBufferIndex, unsigned long dwIsoTrack, unsigned char* sTrackData);
- win & linux
- get the received  magnetic card data.

## unsigned long _CALLTYPE_ LPU237_get_id(HANDLE hDev, unsigned char* sId);
- win & linux
- get the opened device UID.


# header file( included file - [[mp_os_type.h]])
```cpp
#pragma once

#include <mp_os_type.h>

/*!
*	return value definition.
*/
#define	LPU237_DLL_RESULT_SUCCESS			0		//! processing success.
#define	LPU237_DLL_RESULT_ERROR			0xFFFFFFFF	//! processing error.( maybe system or communication error ); (-1)
#define	LPU237_DLL_RESULT_CANCEL			0xFFFFFFFE	//! processing is canceled by another reqest.(-2)
#define	LPU237_DLL_RESULT_ERROR_MSR	0xFFFFFFFD	//! msr reading error (-3)

#define	LPU237_DLL_RESULT_ICC_INSERTED	0xFFFFFFFC	//! msr reading error (-4)
#define	LPU237_DLL_RESULT_ICC_REMOVED	0xFFFFFFFB	//! msr reading error (-5)

/*!
*	the callback function type.
*	this type will be used in LPU237_wait_swipe_with_callback()
*/
typedef	void (_CALLTYPE_* type_callback)(void*);

#ifndef _WIN32
extern "C" {
#endif
	/*!
	* function
	*	Create lpu237 work thread.
	*
	* parameters
	*
	* return
	*  	LPU237_DLL_RESULT_SUCCESS : only.
	*
	*/
	unsigned long _CALLTYPE_ LPU237_dll_on();

	/*!
	* function
	*	Terminate lpu237 work thread.
	*
	* parameters
	*
	* return
	*  	LPU237_DLL_RESULT_SUCCESS : only.
	*
	*/
	unsigned long _CALLTYPE_ LPU237_dll_off();

	/*!
	* function
	*	find a connected lpu237 devices.
	*
	* parameters
	*	ssDevPaths : [in/out] Multi string of devices paths
	*
	* return
	*	if ssDevPaths = NULL, return requested memory size [unit byte]
	*	else the number of connected lpu237 device.
	*/
	unsigned long _CALLTYPE_ LPU237_get_list(wchar_t* ssDevPaths);

	/*!
	* function
	* 	Windows OS only.
	*	equal to LPU237_get_list.
	*  LPU237_get_list' unicode version
	*
	*	return
	*		if ssDevPaths = NULL, the number of character.(including NULL). one character size = 2 bytes
	*		else the number of connected lpu237 device.
	*/
	unsigned long _CALLTYPE_ LPU237_get_list_w(wchar_t* ssDevPaths);

	/*!
	* function
	* 	Windows OS only.
	*	equal to LPU237_get_list.
	*  LPU237_get_list' Multi Byte Code Set version
	*
	*	return
	*		if ssDevPaths = NULL, the number of character.(including NULL). one character size = 1 bytes
	*		else the number of connected lpu237 device.
	*/
	unsigned long _CALLTYPE_ LPU237_get_list_a(char* ssDevPaths);

	/*!
	* function
	*	open lpu237 device.
	*
	* parameters
	*	sDevPath : [in] device path
	*
	* return
	*	if success, return device handle.
	*	else return INVALID_HANDLE_VALUE
	*/
	HANDLE _CALLTYPE_ LPU237_open(const wchar_t* sDevPath);

	/*!
	* function
	* 	Windows OS only.
	*	LPU237_open' unicode verision.
	*
	* parameters
	*	sDevPath : [in] device path
	*
	* return
	*	if success, return device handle.
	*	else return INVALID_HANDLE_VALUE
	*/
	HANDLE _CALLTYPE_ LPU237_open_w(const wchar_t* sDevPath);

	/*!
	* function
	* 	Windows OS only.
	*	LPU237_open' MBCS version.
	*
	* parameters
	*	sDevPath : [in] device path
	*
	* return
	*	if success, return device handle.
	*	else return INVALID_HANDLE_VALUE
	*/
	HANDLE _CALLTYPE_ LPU237_open_a(const char* sDevPath);

	/*!
	* function
	*	close lpu237 device.
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*
	* return
	*	if success, return LPU237_DLL_RESULT_SUCCESS
	*	else return LPU237_DLL_RESULT_ERROR
	*/
	unsigned long _CALLTYPE_ LPU237_close(HANDLE hDev);

	/*!
	* function
	*	change to lpu237 reader to ready for reading a magnetic card.
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*
	* return
	*	if success, return LPU237_DLL_RESULT_SUCCESS
	*	else return LPU237_DLL_RESULT_ERROR
	*
	*/
	unsigned long _CALLTYPE_ LPU237_enable(HANDLE hDev);

	/*!
	* function
	*	change to lpu237 reader to ignore reading a magnetic card.
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*
	* return
	*	if success, return LPU237_DLL_RESULT_SUCCESS
	*	else return LPU237_DLL_RESULT_ERROR
	*
	*/
	unsigned long _CALLTYPE_ LPU237_disable(HANDLE hDev);

	/*!
	* function
	*	stop operation of LPU237_wait_swipe_with_waits(), LPU237_wait_swipe_with_callback() and LPU237_wait_swipe_with_message().
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*
	* return
	*	if success, return LPU237_DLL_RESULT_SUCCESS
	*	else return LPU237_DLL_RESULT_ERROR
	*
	*/
	unsigned long _CALLTYPE_ LPU237_cancel_wait_swipe(HANDLE hDev);

	/*!
	* function
	*	Windows OS only.
	*	waits to swip a magnetic card on lpu237.
	*	this function dosen't return until swiping  a magnetic card on lpu237.
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*
	* return
	* 	if error, return LPU237_DLL_RESULT_ERROR
	*	else buffer index number of magnetic card data.
	*	( this buffer index number is parameter of LPU237_get_data() )
	*/
	unsigned long _CALLTYPE_ LPU237_wait_swipe_with_waits(HANDLE hDev);


	/*!
	* function
	*	wait to swip a magnetic card on lpu237.
	*	this function return immediately.
	*	and when user swipe  a magnetic card on lpu237, execute the callback funtion(pFun) with parameter(pParameter) .
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*	pFun : [in] callback funtion' poniter.
	*	pParameter : [in] callback funtion' parameter( pFun' parameter )
	*
	* return
	* 	if error, return LPU237_DLL_RESULT_ERROR
	*	else buffer index number of magnetic card data.
	*	( this buffer index number is parameter of LPU237_get_data() )
	*/
	unsigned long _CALLTYPE_ LPU237_wait_swipe_with_callback(HANDLE hDev, type_callback pFun, void* pParameter);

	/*!
	* function
	* 	Windows OS only.
	*	wait to swip a magnetic card on lpu237.
	*	this function return immediately.
	*	and when user swipe  a magnetic card on lpu237, post user defined meesage(nMsg) to window(hWnd).
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*	hWnd : [in] window handle.
	*	nMsg : [in] user defined meesage( pFun' parameter )
	*
	* return
	* 	if error, return LPU237_DLL_RESULT_ERROR
	*	else buffer index number of magnetic card data.
	*	( this buffer index number is parameter of LPU237_get_data() )
	*/
	unsigned long _CALLTYPE_ LPU237_wait_swipe_with_message(HANDLE hDev, HWND hWnd, UINT nMsg);

	/*!
	* function
	*	getting the magnetic card data.
	*
	* parameters
	*	dwBufferIndex : [in] buffer index number of magnetic card data.
	*							return value of LPU237_wait_swipe_with_waits(), LPU237_wait_swipe_with_callback() or LPU237_wait_swipe_with_message().
	*	dwIsoTrack : [in] magnetic card' track number - 1, 2 or 3
	*	sTrackData : [in/out] A pointer to the buffer that read the magnetic card data.
	*					this value can be NULL(0).
	*
	* return
	*  	LPU237_DLL_RESULT_ERROR : error in a magnetic card reading operation.
	*					may be error between your PC and lpu237 reader.
	*	LPU237_DLL_RESULT_CANCEL : A magnetic card reading operation is canceled by
	*					LPU237_cancel_wait_swipe(), LPU237_wait_swipe_with_waits(), LPU237_wait_swipe_with_callback() or LPU237_wait_swipe_with_message().
	*	the number of track data : succession of a magnetic card reading operation.
	*
	*/
	unsigned long _CALLTYPE_ LPU237_get_data(unsigned long dwBufferIndex, unsigned long dwIsoTrack, unsigned char* sTrackData);

	/*!
	* function
	*	get device unique ID.
	*
	* parameters
	*	hDev : [in] device handle( return value of LPU237_open() )
	*	sId : [in/out] A pointer to the buffer that save the device ID.
	*			this value can be NULL(0).
	*
	* return
	* 	if error, return LPU237_DLL_RESULT_ERROR
	*	else the size of ID.[unit byte]
	*/
	unsigned long _CALLTYPE_ LPU237_get_id(HANDLE hDev, unsigned char* sId);
```
# simple transaction diagram
<img width="788" height="800" alt="image" src="https://github.com/user-attachments/assets/f305942a-d077-435e-8864-e405068b86c4" />
