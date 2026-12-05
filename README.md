### macOS&reg; Library for PCAN-USB Interfaces

*Copyright &copy;  2013-2026 by UV Software, Berlin.*\
*All rights reserved.*

# Running CAN and CAN FD on a Mac&reg;

The PCBUSB library realizes an USB to CAN user-space driver under macOS for PCAN-USB interfaces from PEAK-System Technik, Darmstadt.
It supports up to 8 PCAN-USB or PCAN-USB FD devices.
The library offers an easy to use API to read received CAN messages from a 64K message queue and to transmit CAN messages.
Standard CAN frames (11-bit identifier) as well as extended CAN frames (29-bit identifier) are supported.
The PCAN-USB FD device can be operated in CAN 2.0 and CAN FD mode.

## PCBUSB library

The dynamic library libPCBUSB is running under macOS 10.13 and later (Intel architecture and Apple silicon).
The API is almost compatible to PEAK´s PCANBasic DLL on Windows.
See the [MacCAN](https://www.mac-can.com/) website for details.

### Target Platform

- macOS 15.0 and later (Intel and Apple silicon)

### Development Environment

#### macOS Golden Gate

- macOS Golden Gate (27.2.1) on a Mac mini (M4 Pro, 2024)
- Apple clang version 21.0.0 (clang-2100.4.1.1)
- Xcode Version 27.2

#### macOS Sequoia

- macOS Sequoia (15.8.3) on a MacBook Pro (2019)
- Apple clang version 17.0.0 (clang-1700.6.4.2)
- Xcode Version 26.3 (17C529)

### Supported Devices

Only the following devices from PEAK-System Technik are supported:
- PCAN-USB (product code: IPEH-002021, IPEH-002022)
- PCAN-USB FD (product code: IPEH-004022)

### Known Bugs and Caveats

For a list of known bugs and caveats see the README file delivered with each release
and tab [Issues](https://github.com/mac-can/PCBUSB-Library/issues).

## This and That

This repo contains only binaries files of the PCBUSB library.

### License

The PCBUSB library is freeware without any warranty or support!

Please note the copyright and license agreement.

### Trademarks

Mac and macOS are trademarks of Apple Inc., registered in the U.S. and other countries. \
PCAN is a registered trademark of PEAK-System Technik GmbH, Darmstadt, Germany. \
All other company, product and service names mentioned herein may be trademarks, registered trademarks, or service marks of their respective owners.

### Hazard Note

_If you connect your CAN device to a real CAN network when using this library, you might damage your application._

### Contact

E-Mail: mailto://info@mac.can.com \
Internet: https://www.mac-can.com
