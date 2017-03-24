![logo0](http://i1.piimg.com/567571/17f3a253350d7d2b.png)![logo1](http://i1.piimg.com/567571/f66b867e7cbfc3ba.png)

+ How to Develop Before Using A LiDAR Hardware Device?

## 0x00 To get the device work properly 
First of all, you should look at the manual or data sheet for the device, and power the device with proper voltage(normally: 3.3V, 5V, 12V and 220V). If the voltage is too high, it will burn the device.
Then, you should know how to place the device, such as: direction.

## 0x01 Know how the device work, i.e. input & output
* Some devices may output data actively. You can get output directly through the interface. 
* Some devices are lazy and they passively output data by responding your data request. You have to send request command for output.

## 0x02 What interface
Interface can be `USB`, `Ethernet`, `CAN`, `RS232`, `RS485`, `UART`. Just find the required interface and plug in. And there are many ways to get data from interface, just search for help.

## 0x03 Protocol
After you get **raw data** (normally some bytes in hexadecimal, e.g. `FF FF FF FF 00 12 A2 44`), you should know what those magic **raw data** mean with the help of protocol. Protocol may tell your what each bytes or even each bits mean, like:

 
| bytes |       name        |
| :---: | :---------------: |
|   0   |       sync        |
| 1~20  |      Batch A      |
|  21   | Navigation Status |
|  22   |     Checksum1     |
| 23~60 |      Batch B      |
|  61   |     Checksum2     |
|  62   |  Status channel   |
| 63~70 |      Batch S      |
|  71   |     Checksum3     |

You should know about the `Protocol` from manual.

## 0x04 Explain the raw data with protocol
To explain the raw data with protocol, you may need `memset()` and some data type: `uint8_t`, `uint16_t`...

## (0x05) To have a viewer
To have a viewer to display your data will be better.