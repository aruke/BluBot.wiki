# BluBot Wiki
Welcome to the BluBot wiki!
BluBot helps you to connect to the Bluetooth development boards easily. This page has basic information about application build and other documentation.
The corresponding code on development boards can be found in these pages:
* [Raspberry Pi Model 3](https://github.com/rajanikantdeshmukh/BluBot/wiki/Raspberry-Pi-Model-3)
* [Arduino](https://github.com/rajanikantdeshmukh/BluBot/wiki/Arduino)

## Control Board Default Configuration
| Button (Android) | Command (Dev Board) | Signal Value (Hex)
 ---- | ----- | --- |
A     | `a`     | `0x0a`
B     | `b`     | `0x0b`
C     | `c`     | `0x0c`
D     | `d`     | `0x0d`
Up    | `up`    | `0x01`
Down  | `down`  | `0x02`
Left  | `left`  | `0x03`
Right | `right` | `0x04`
Close | `close` | `0x05`

| Board | Signals |
| ----- | ------- |
![Control Board](https://github.com/rajanikantdeshmukh/BluBot/blob/master/art/layout-2015-08-12-040705.png) | ![Signals](https://raw.githubusercontent.com/rajanikantdeshmukh/BluBot/master/art/ControlBoard.png)

## Other Configs
1. The UUID used for RFCOMM channels is `00001101-0000-1000-8000-00805F9B34FB`. See [createRfcommSocketToServiceRecord(java.util.UUID)](https://developer.android.com/reference/android/bluetooth/BluetoothDevice.html#createRfcommSocketToServiceRecord(java.util.UUID)) for more details.

## References
1. http://blog.davidvassallo.me/2014/05/11/android-linux-raspberry-pi-bluetooth-communication/