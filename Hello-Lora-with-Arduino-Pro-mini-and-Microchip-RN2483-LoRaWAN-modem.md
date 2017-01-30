
# Datasheets
- [MICROCHIP RN2483](http://ww1.microchip.com/downloads/en/DeviceDoc/50002346B.pdf)
- [Drazzy RN2483 Breakout Board](http://drazzy.com/e/products/RN2483.php)
- [Arduino Pro mini](https://www.arduino.cc/en/Main/arduinoBoardProMini) - Seems we got a 8MHz on the board which means it operates on 3.3V Logic

# Hooking up the Arduino to the Microchip RN2483 LoRa Module
## Drazzy RN2483
- Arduino Pro mini: works with HardwareSerial (`Serial`) @ 57600 Baud. Also connected CTS (Black wire)/RTS (DTR - Green wire). Does not seem to work with SoftwareSerial/AltSoftSerial (tried both - behaving very unreliably)
- (to be tested, currently fails at joining network) using a modified version of TTN library - see https://github.com/kaij/arduino-device-lib.

# Configuring it for TTNZH
TBW.

# Sample code to send a hello ping to the dashboard
TBW.

## Maybe helpful links
- https://github.com/TumThings/ProMini-RN2483