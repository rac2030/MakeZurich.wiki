This is a simple way to test your LoRa module. Could also be used to send data from a Raspberry Pi.
## Prerequisites
Sign up for an account, create an application and add a device with ABP to get a device id, network key and app key at https://console.thethingsnetwork.org/applications
## Caution
Make sure your Serial-to-USB adapter is converted to 3V (cut 5V trace, solder 3V jumper)

Make sure the antenna is screwed to the module before applying power
## Wiring
```
RN2483 <--> Serial-to-USB
TX     <--> RX
RX     <--> TX
(CTS)       (DTR)
RTS    <--> CTS
(RST)       
3V3    <--> VCC
(NC)
GND    <--> GND
```
## Connecting
* Settings
  * 57600 Baud
  * Parity none
  * Stop Bit 1
* Tools
  * CoolTerm (http://freeware.the-meiers.org/) [Tested on OS X]
  * Minicom (https://www.anavi.org/article/211/) [Tested on Ubuntu]
  * Work in Progress: Screen

## Does it work?
```
sys get ver
sys get hweui
```
## Configuring ABP
```
sys get ver
sys get hweui
mac reset 868
mac set rx2 3 869525000
mac set nwkskey HERE_YOUR_NETWORK_SESSION_KEY
mac set appskey HERE_YOUR_APP_SESSION_KEY
mac set devaddr HERE_YOUR_DEVADDR
mac set adr off
mac set ar off
mac set pwridx 1
mac set dr 5
mac save
mac join abp
```

## Sending a LoRaWAN packet
```
mac tx uncnf 1 01
```

## Python
```
# Pi Zero W with RN2483 LoRaWAN via Grove UART port, plus RST
# $ pip3 install wiringpi
# $ sudo nano /boot/config.txt
# enable_uart=1
# $ sudo raspi-config # > Interface Options > Serial Port > 
# ... login shell ... No > ... serial port ... Yes
# $ sudo reboot

import wiringpi
import time

SERIAL_PORT = "/dev/ttyS0" # Grove UART port
SERIAL_BAUD = 57600 # Default rate from spec

TTN_DEV_ADDR = "00000000" # TODO
TTN_NWK_S_KEY = "00000000000000000000000000000000" # TODO
TTN_APP_S_KEY = "00000000000000000000000000000000" # TODO

def readResult(serial):
    while not wiringpi.serialDataAvail(serial):
        time.sleep(0.01);
    while wiringpi.serialDataAvail(serial):
        ch = wiringpi.serialGetchar(serial)
        print(chr(ch), end="")

def sendCmd(serial, cmd):
    print(cmd)
    wiringpi.serialPrintf(serial, cmd + "\r\n")
    readResult(serial)

def sendCmd2(serial, cmd):
    sendCmd(serial, cmd)
    readResult(serial)

wiringpi.wiringPiSetupGpio()
wiringpi.pinMode(21, 1) # Use GPIO pin 2 as OUTPUT
wiringpi.digitalWrite(21, 1) # Set GPIO pin 2 to HIGH
wiringpi.digitalWrite(21, 0) # Set GPIO pin 2 to LOW
time.sleep(0.5)
wiringpi.digitalWrite(21, 1) # Set GPIO pin 2 to HIGH

serial = wiringpi.serialOpen(SERIAL_PORT, SERIAL_BAUD)

sendCmd(serial, "sys get ver")
sendCmd(serial, "sys get hweui")
sendCmd(serial, "mac reset 868")
sendCmd(serial, "mac set nwkskey {0}".format(TTN_NWK_S_KEY))
sendCmd(serial, "mac set appskey {0}".format(TTN_APP_S_KEY))
sendCmd(serial, "mac set devaddr {0}".format(TTN_DEV_ADDR))
sendCmd(serial, "mac set adr off")
sendCmd(serial, "mac set ar off")
sendCmd(serial, "mac set pwridx 1")
sendCmd(serial, "mac set dr 5")
sendCmd(serial, "mac save")
sendCmd2(serial, "mac join abp")
time.sleep(1)

while True:
    data = "Hello from RN2483!"
    h = str((data.encode('utf-8').hex()))
    sendCmd2(serial, "mac tx uncnf 1 {0}".format(h))
    time.sleep(10)
```
