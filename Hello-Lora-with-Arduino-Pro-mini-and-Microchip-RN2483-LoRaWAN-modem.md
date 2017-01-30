
# Datasheets
- [MICROCHIP RN2483](http://ww1.microchip.com/downloads/en/DeviceDoc/50002346B.pdf)
- [Drazzy RN2483 Breakout Board](http://drazzy.com/e/products/RN2483.php)
- [Arduino Pro mini](https://www.arduino.cc/en/Main/arduinoBoardProMini) - Seems we got a 8MHz on the board which means it operates on 3.3V Logic

# Getting started with the Arduino Pro Mini
If you're stuck, ask for help. Consider coming to the MechArtLab.
For a detailed but less specific introduction, see http://www.instructables.com/class/Arduino-Class/

## Soldering the Headers to the Arduino
Soldering is easy: http://mightyohm.com/files/soldercomic/FullSolderComic_EN.pdf

![CC BY tamberg.org](https://c1.staticflickr.com/1/559/32470491201_35aa643c57.jpg)
![CC BY tamberg.org](https://c1.staticflickr.com/1/389/32470510381_e59510dd1b.jpg)
![CC BY tamberg.org](https://c1.staticflickr.com/1/488/32552847396_bd8d04321d.jpg)
## Connecting the Serial-to-USB Adapter
![CC BY tamberg.org](https://c1.staticflickr.com/1/256/32559468256_c26e6bf566_z.jpg)

Note that the Arduino is flipped upside down.
## Installing the Arduino IDE
https://www.arduino.cc/en/Main/Software (cloud or classic)
## Configuring the Arduino IDE
Tools > Board > Arduino Pro or Pro Mini

Port > (select USB port)

## Running the Blink program
Files > Examples > Basics > Blink

Upload (arrow icon)
## Serial output
Files > Examples > Analog > AnalogOutSerial

Open the serial monitor (icon top right)

If the output is scrambled, try to set the serial monitor to 4800 baud (instead of 9600)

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