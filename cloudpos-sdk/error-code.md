# Error code

## Common Error Codes

Below is a list of common error codes that developers may encounter when working with the Android application for Smart POS devices. Understanding these error codes is essential for effective troubleshooting.

| Code   | Description                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------- |
| -251   | JNI error, normal error.                                                                          |
| -252   | JNI error, invalid argument.                                                                      |
| -253   | JNI error, no implement.                                                                          |
| -254   | JNI error, device has opened.                                                                     |
| -255   | JNI error, device not opened.                                                                     |
| -75520 | No key in this field.                                                                             |
| -65792 | PinPad cancel.                                                                                    |
| -65538 | PinPad timeout.                                                                                   |
| -65676 | Terminal certificate is not correct.                                                              |
| -74496 | Wrong length of key.                                                                              |
| 76800  | Duplicate key.                                                                                    |
| 75520  | <ol><li>Master key or Dukpt key has not injected.</li><li>Session key has not injected.</li></ol> |

## Error Codes in C Interface

When dealing with error codes in the C interface, it's crucial to follow the steps outlined below to identify and address issues effectively. 1. Get the Absolute Value and Convert to HEX:

* Obtain the absolute value of the error code.
* If the absolute value is greater than 10000, convert it to HEX as Byte0Byte1Byte2Byte3.

2\. Check Hardware and Software Errors:

* Examine the right three bytes (Byte1Byte2Byte3).
* Byte1 represents the hardware type, Byte2 represents the hardware error, and Byte3 represents the software error.
* If Byte2 is not equal to 0, it indicates a hardware error.
* If Byte2 is 0 and Byte3 is not 0, it indicates a software error.

3\. Error Code Resolution:

* If Byte2 is not 0, refer to the Hardware Type and Hardware Error tables to identify the specific issue.
* If Byte2 is 0 and Byte3 is not 0, refer to the Software Error table for resolution.

**Example:**

Suppose a C interface method returns 196609. Firstly, convert it to hex value (30001). In this case:

* Byte1 is 3 (hardware type).
* Byte2 is 00 (no hardware error).
* Byte3 is 01 (software error).
* As Byte2 is 0 and Byte3 is not 0, it's a software error.
* Byte3, 0x01, corresponds to "Operation not permitted" in the Software Error table.

4\. Special Cases:

* If the absolute value is between 250 and 255, the error is from JNI source code. Refer to the common error code list above.
* For other values, please send the log to WizarPOS for further investigation.

#### Hardware Type (Byte1) Mapping:

* 1: PINPAD
* 2: SMARTCARD
* 3: CONTACTLESS
* 4: ESP
* 5: PRINTER
* 6: MSR
* 7: HSM
* 8: LED
* 25: CUSTOMERDISPLAY
* 33: FINGERPRINT
* 35: PSAM

#### Hardware Error (Byte2) Mapping:

**The latest unified definition：**

| Code(Hex) | Code(Decimal) | Description                      |
| --------- | ------------- | -------------------------------- |
| `0x00`    | 0             | Success                          |
| `0x01`    | 1             | Operation not permitted          |
| `0x02`    | 2             | Failed in integration check      |
| `0x05`    | 5             | I/O error                        |
| `0x08`    | 8             | Bad package format               |
| `0x09`    | 9             | Bad command ID                   |
| `0x0A`    | 10            | No child processes               |
| `0x0C`    | 12            | Out of memory                    |
| `0x0D`    | 13            | Permission denied                |
| `0x10`    | 16            | Device or resource busy          |
| `0x11`    | 17            | File exists                      |
| `0x13`    | 19            | No such device                   |
| `0x16`    | 22            | Invalid argument                 |
| `0x21`    | 33            | Failed in authentication         |
| `0x22`    | 34            | Result out of range              |
| `0x26`    | 38            | Function not implemented         |
| `0x27`    | 39            | No desired key                   |
| `0x2C`    | 44            | Break the rule of sensitive data |
| `0x35`    | 53            | Invalid request descriptor       |
| `0x36`    | 54            | Compare two objects, not match   |
| `0x38`    | 56            | Invalid request code             |
| `0x39`    | 57            | Invalid slot                     |
| `0x3D`    | 61            | No data available                |
| `0x46`    | 70            | Communication error on send      |
| `0x47`    | 71            | Protocol error                   |
| `0x4A`    | 74            | Not a right data message         |
| `0x5D`    | 93            | Protocol not supported           |
| `0x6E`    | 110           | Connection timed out             |
| `0x7A`    | 122           | Quota exceeded                   |
| `0x7D`    | 125           | Operation canceled               |

#### Software Error (Byte3) Mapping

**The latest unified definition：**

| Code (Hex) | Code(Decimal) | Description                             |
| ---------- | ------------- | --------------------------------------- |
| `0x01`     | 1             | Operation not permitted                 |
| `0x02`     | 2             | No such file or directory               |
| `0x03`     | 3             | No such process                         |
| `0x04`     | 4             | Interrupted system call                 |
| `0x05`     | 5             | I/O error                               |
| `0x06`     | 6             | No such device or address               |
| `0x07`     | 7             | Argument list too long                  |
| `0x08`     | 8             | Exec format error                       |
| `0x09`     | 9             | Bad file number                         |
| `0x0A`     | 10            | No child processes                      |
| `0x0B`     | 11            | Try again / Operation would block       |
| `0x0B`     | 11            | Operation would block (same as EAGAIN)  |
| `0x0C`     | 12            | Out of memory                           |
| `0x0D`     | 13            | Permission denied                       |
| `0x0E`     | 14            | Bad address                             |
| `0x0F`     | 15            | Block device required                   |
| `0x10`     | 16            | Device or resource busy                 |
| `0x11`     | 17            | File exists                             |
| `0x12`     | 18            | Cross-device link                       |
| `0x13`     | 19            | No such device                          |
| `0x14`     | 20            | Not a directory                         |
| `0x15`     | 21            | Is a directory                          |
| `0x16`     | 22            | Invalid argument                        |
| `0x17`     | 23            | File table overflow                     |
| `0x18`     | 24            | Too many open files                     |
| `0x19`     | 25            | Not a typewriter                        |
| `0x1A`     | 26            | Text file busy                          |
| `0x1B`     | 27            | File too large                          |
| `0x1C`     | 28            | No space left on device                 |
| `0x1D`     | 29            | Illegal seek                            |
| `0x1E`     | 30            | Read-only file system                   |
| `0x1F`     | 31            | Too many links                          |
| `0x20`     | 32            | Broken pipe                             |
| `0x21`     | 33            | Math argument out of domain             |
| `0x22`     | 34            | Math result not representable           |
| `0x23`     | 35            | Resource deadlock would occur           |
| `0x24`     | 36            | File name too long                      |
| `0x25`     | 37            | No record locks available               |
| `0x26`     | 38            | Invalid system call number              |
| `0x27`     | 39            | Directory not empty                     |
| `0x28`     | 40            | Too many symbolic links                 |
| `0x2A`     | 42            | No message of desired type              |
| `0x2B`     | 43            | Identifier removed                      |
| `0x58`     | 88            | Socket operation on non-socket          |
| `0x59`     | 89            | Destination address required            |
| `0x5A`     | 90            | Message too long                        |
| `0x5B`     | 91            | Protocol wrong type for socket          |
| `0x5C`     | 92            | Protocol not available                  |
| `0x5D`     | 93            | Protocol not supported                  |
| `0x5F`     | 95            | Operation not supported                 |
| `0x62`     | 98            | Address already in use                  |
| `0x63`     | 99            | Cannot assign requested address         |
| `0x64`     | 100           | Network is down                         |
| `0x65`     | 101           | Network is unreachable                  |
| `0x68`     | 104           | Connection reset by peer                |
| `0x69`     | 105           | No buffer space available               |
| `0x6A`     | 106           | Transport endpoint is already connected |
| `0x6B`     | 107           | Transport endpoint is not connected     |
| `0x6E`     | 110           | Connection timed out                    |
| `0x6F`     | 111           | Connection refused                      |
| `0x71`     | 113           | No route to host                        |
| `0x72`     | 114           | Operation already in progress           |
| `0x73`     | 115           | Operation now in progress               |

