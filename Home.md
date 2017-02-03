Hello [MakeZurich](https://now.makezurich.ch/)!

# Basics
- [Kick-Off slidedeck](https://speakerdeck.com/gonzalocasas/make-zurich-kick-off)
- [[Getting started with the Arduino Pro Mini]]
- [[Using the Microchip RN2483 via Serial to USB]]
- [[Hello Lora with Arduino Pro mini and Microchip RN2483]]
- [[Forward data from TTN to any Web app]] (e.g. ThingSpeak, IFTTT)

# Sensors
- [[HC SR501 Passive Infrared Sensor (PIR)]]
- [[HRLV MaxSonar EZ MB1013 Ultrasonic Range Finder]]
- [[TCRT5000 Infrared Reflective Barrier]]
- [[SHT31]] Temperature and Humidity sensor from Sensirion (Thanks to Matthias Schibli for handing them out to try)

## Box contents
- [BOX 3 - Bicycle commuter](https://makezurich.ch/box/3/)

## Note on Arduino Pro mini
- AVCC and AREF seems to be shorted on my pro mini, what effects can this have? According to the datasheet of the MEGA328P this should not be connected. I ordered a similaire some months ago and it had the exact same issue but never got the time to look at it and fix it. The board used seems to be like [this bare PCB](http://s4.electrodragon.com/wp-content/uploads/2012/07/Arduino-Pro-Mini-Bared-PCB-Board-01.jpg) and a soldered closeup with MEGA328P pinout can be seen [here](http://www.dominicdube.com/wp-content/uploads/ArduinoProMini000b.jpg). 

## Untested but listing stuff to try out first
- The CP2102 Breakout USB2TTL adapter is per default set to 5V, on the back you can cut the connection from 5V to the middle and make a bridge from 3V3 to the middle in order to use it on 3.3V level


