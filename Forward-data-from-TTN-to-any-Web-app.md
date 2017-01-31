## MQTT Logger
The TTN backend provides a MQTT broker.

With a MQTT client you can subscribe to packets. This client just logs them to your console.

https://bitbucket.org/tamberg/iotworkshop/src/tip/NodeJS/ttn-mqtt-logger.js
## ThingSpeak
Instead of logging to the console, your MQTT client (or glue code) can forward packets.

In the case of ThingSpeak you send a GET (!) request to post data to a ThingSpeak channel.

https://bitbucket.org/tamberg/iotworkshop/src/tip/NodeJS/ttn-thingspeak-forwarder.js
## IFTTT Maker Channel
In the case of IFTTT the code looks very similar.

https://bitbucket.org/tamberg/iotworkshop/src/tip/NodeJS/ttn-ifttt-forwarder.js
