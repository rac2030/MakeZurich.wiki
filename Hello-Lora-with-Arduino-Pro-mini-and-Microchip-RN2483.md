## Prerequisites
Sign up for an account, create an application and add a device with ABP to get a device id, network key and app key at https://console.thethingsnetwork.org/applications
## Caution
Make sure the antenna is screwed to the module before applying power
# Wiring
![](https://c1.staticflickr.com/1/288/32578575726_22f9d2c1e4_b.jpg)

```
Arduino <--> RN2483
 Pin 2  <--> RST
 Pin 7  <--> TX
 Pin 8  <--> RX
 VCC    <--> 3V3
 GND    <--> GND
```
# Library
Install https://github.com/jpmeijers/RN2483-Arduino-Library
# Code
by @gnz
```
#include <rn2xx3.h>
#include <SoftwareSerial.h>

SoftwareSerial mySerial(7, 8); // RX, TX
#define RST  2

// Copy the following lines from TTN Console -> Devices -> Overview tab -> "EXAMPLE CODE"
const char *devAddr = "00000000";
const char *nwkSKey = "00000000000000000000000000000000";
const char *appSKey = "00000000000000000000000000000000";

rn2xx3 myLora(mySerial);

// Setup routine runs once when you press reset
void setup() {
  pinMode(13, OUTPUT);
  led_on();

  // Open serial communications and wait for port to open:
  Serial.begin(57600);
  mySerial.begin(9600);
  Serial.println("Startup");

  // Reset rn2483
  pinMode(RST, OUTPUT);
  digitalWrite(RST, HIGH);
  digitalWrite(RST, LOW);
  delay(500);
  digitalWrite(RST, HIGH);

  // Initialise the rn2483 module
  myLora.autobaud();

  Serial.println("When using OTAA, register this DevEUI: ");
  Serial.println(myLora.hweui());
  Serial.print("RN2483 version number: ");
  Serial.println(myLora.sysver());

  myLora.initABP(devAddr, appSKey, nwkSKey);

  led_off();
  delay(2000);
}

// the loop routine runs over and over again forever:
void loop() {
  led_on();
  Serial.println("TXing");

  myLora.txUncnf("X");
  
  led_off();

  delay(20000);
}

void led_on()
{
  digitalWrite(13, 1);
}

void led_off()
{
  digitalWrite(13, 0);
}
```

# Datasheets
- [MICROCHIP RN2483](http://ww1.microchip.com/downloads/en/DeviceDoc/50002346B.pdf)
- [Drazzy RN2483 Breakout Board](http://drazzy.com/e/products/RN2483.php)
- [Arduino Pro mini](https://www.arduino.cc/en/Main/arduinoBoardProMini) - Seems we got a 8MHz on the board which means it operates on 3.3V Logic

# Links
- https://github.com/TumThings/ProMini-RN2483