# Pinout Sensor on flex cable
![Flex cable pinout](https://raw.githubusercontent.com/rac2030/MakeZurich/master/pictures/SHT31_flexcable_schematic.png)
Pullup resistors may be used to reduce noise from PSU. On the adafruit breakout they used 10kΩ on SCL, GND and SDA.

Mapping flex PCB to chip PINs
- VCC = Pin 5 (VDD) + Pin 6 (nRESET)
- SCL = Pin 4 (T)
- GND = Pin 2 (R)
- SDA = Pin 1 (RH)

# Links
- [Datasheet](https://www.sensirion.com/fileadmin/user_upload/customers/sensirion/Dokumente/2_Humidity_Sensors/Sensirion_Humidity_Sensors_SHT3x_Datasheet_digital.pdf)
- [Arduino library from Sensirion](https://github.com/Sensirion/arduino-sht)
- [Seed Studio Datasheet and Design guidelines](https://seeeddoc.github.io/Grove-TempAndHumi_Sensor-SHT31/res/Grove-TempAndHumi_Sensor-SHT31-Datasheets.zip)
- [Seed Studio breakoutboard schematics and pcb design](https://seeeddoc.github.io/Grove-TempAndHumi_Sensor-SHT31/res/Grove-TempAndHumi_Sensor-SHT31-v1.0_Schematics.zip)
- [Seed Studio - minimal library and sample code](https://github.com/Seeed-Studio/Grove_SHT31_Temp_Humi_Sensor)
- [Adafruit breakout guide, schematic and pcb](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-sht31-d-temperature-and-humidity-sensor-breakout.pdf)

# Solder a cable to use it on breadboard
Sample pictures from Urs Marti
![Soldered](https://github.com/rac2030/MakeZurich/blob/master/pictures/SHT31_1_soldered.JPG?raw=true)
![Hot glued](https://github.com/rac2030/MakeZurich/blob/master/pictures/SHT31_2_hot_glued.JPG?raw=true)
![Shrinkwrapped](https://github.com/rac2030/MakeZurich/blob/master/pictures/SHT31_3_shrinked_ready_for_testing.JPG?raw=true)