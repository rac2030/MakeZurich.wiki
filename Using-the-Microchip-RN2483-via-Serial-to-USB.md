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