# T-110 Robot car with bluetooth control

This is our first working sample of a remotely controlled robot at the American International School Vietnam. It has been build in October 2018. That's how it looks:

![](https://github.com/matthiaskreier/T100/blob/master/panorama.jpg)

The bluetooth module HC-05 (as well as HC-06) are only Bluetooth 2.0 but to work with iOS we need at least Bluetooth 4.0. We created the T-110 with the AT-09 BLE (Bluetooth Low Energy - Bluetooth 4.0) module. This project is [described here](../../T110).

## Materials

All materials were ordered at [CỬA HÀNG IC ĐÂY RỒI](https://icdayroi.com/). This is the list:

1. [Arduino UNO R3 DIP](https://icdayroi.com/arduino-uno-r3-dip) 110.000₫
2. [Khung Xe Robot](https://icdayroi.com/khung-xe-robot) 68.000₫
3. [Shield L293D motor arduino](https://icdayroi.com/shield-l293d-motor-arduino) 34.000₫
4. [Module thu phát bluetooth HC-05](https://icdayroi.com/module-thu-phat-bluetooth-hc-05) 80.000₫
5. Four 10 cm cable 0.25 mm² to connect the motors to the shield
6. Three female-male jumper wire to connect the bluetooth module to the Arduino (+3.3V, GND, RX)

## Building steps

* Assemble the robot
* Connections according to __link will follow__
* [Rename the Bluetooth chip to your unique name](Rename-Bluetooth-HC-05)

![](https://github.com/matthiaskreier/T100/blob/master/image/window-view.jpg)

## Bluetooth module issues

I bought the AT-09 module [Mạch thu phát Bluetooth 4.0 UART CC2541 AT-09](https://icdayroi.com/mach-thu-phat-bluetooth-4-0-uart-cc2541-at-09) from https://icdayroi.com/. Connecting it with the serial port and processing the "AT+VERSION" command reveals the model number "jdy-09-v4.3". Some websites state that this is a cheap clone of the HM-10, which itself is only a clone of the AT-09. Differences are seen in the available functions (AT+HELP) and that the producer Bolutek is removed from the firmware. Chip is probably CC2541. Not the firmware of the BT-05A. No iBeacon support.

Some programming is described at [medium.com](https://medium.com/@yostane/using-the-at-09-ble-module-with-the-arduino-3bc7d5cb0ac2). Connection to iPhone with [LightBlue Explorer](https://itunes.apple.com/us/app/lightblue-explorer/id557428110?mt=8) or [BLE Scanner](https://itunes.apple.com/us/app/ble-scanner-4-0/id1221763603?mt=8) works, but I didn't found a robot control software for free or serial terminal. Still looking ... mBot is hard to find the protocol.

As for the firmware of our bluetooth module: It might be possible to flash the original HM-10 firmware. It's tricky using and Arduino or it requires additional hardware. Software is available at http://www.jnhuamao.cn/download_rom_en.asp?id=66# - but several post indicate this site contains adware, spyware and the like.