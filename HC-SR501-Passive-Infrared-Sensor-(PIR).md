# Links
- [Datasheet](http://www.mpja.com/download/31227sc.pdf)

# Limitation notes
- Uses 5-20V on VCC
-- Arduino Pro mini in the kit has 3.3V

# Stuff to first tryout before confirming
- Bypass voltage regulator in order to avoid level shifting
-- datasheet for it is https://www.digchip.com/datasheets/download_datasheet.php?id=385508&part-number=HT7133
-- Put 3.3V directly on Vout? Bypasses protection diode
-- desolder the HT7133 and C101 (22uF cap) out and bridge Vin (middle pin) to Vout (right pin)?

# Sample code
`/*`
 `* PIR sensor tester`
 `*/`
 
`int ledPin = 13;                // choose the pin for the LED`
`int inputPin = 2;               // choose the input pin (for PIR sensor)`
`int pirState = LOW;             // we start, assuming no motion detected`
`int val = 0;                    // variable for reading the pin status`
 
`void setup() {`
  `pinMode(ledPin, OUTPUT);      // declare LED as output`
  `pinMode(inputPin, INPUT);     // declare sensor as input`
 
  `Serial.begin(9600);`
`}`
 
`void loop(){`
  `val = digitalRead(inputPin);  // read input value`
  `if (val == HIGH) {            // check if the input is HIGH`
    `digitalWrite(ledPin, HIGH);  // turn LED ON`
    `if (pirState == LOW) {`
      `// we have just turned on`
      `Serial.println("Motion detected!");`
      `// We only want to print on the output change, not state`
      `pirState = HIGH;`
    `}`
  `} else {`
    `digitalWrite(ledPin, LOW); // turn LED OFF`
    `if (pirState == HIGH){`
      `// we have just turned of`
      `Serial.println("Motion ended!");`
      `// We only want to print on the output change, not state`
      `pirState = LOW;`
    `}`
  `}`
`}`
