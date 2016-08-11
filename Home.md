# Welcome to the mqtt arduino ethernet shield wiki!

![](http://i.imgur.com/QJEzMLG.jpg)

### **1-Introdution**

MQTT is a Client Server publish/subscribe messaging transport protocol. It is light weight, open, simple, and designed so as to be easy to implement. These characteristics make it ideal for use in many situations, including constrained environments such as for communication in Machine to Machine (M2M) and Internet of Things (IoT) contexts where a small code footprint is required and/or network bandwidth is at a premium.[1]

The protocol runs over TCP/IP, or over other network protocols that provide ordered, lossless, bi-directional connections. Its features include:

* Use of the publish/subscribe message pattern which provides one-to-many message distribution and decoupling of applications.
* A messaging transport that is agnostic to the content of the payload.
    
Three qualities of service for message delivery:

* "At most once", where messages are delivered according to the best efforts of the operating environment. Message loss can occur.This level could be used, for example, with ambient sensor data where it does not matter if an individual reading is lost as the next one will be published soon after.
* "At least once", where messages are assured to arrive but duplicates can occur.
* "Exactly once", where message are assured to arrive exactly once. This level could be used, for example, with billing systems where duplicate or lost messages could lead to incorrect charges being applied.
      
* A small transport overhead and protocol exchanges minimized to reduce network traffic.
* A mechanism to notify interested parties when an abnormal disconnection occurs.

### **2-Work**

In this implementation I use a Arduino MEGA2560 that is a microcontroller board based on the ATmega2560. It has 54 digital input/output pins (of which 15 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button, and a Ethernet Shield Mega compatible with the board.

I use Adafruit MQTT Library that you can see in https://github.com/adafruit/Adafruit_MQTT_Library and make some changes to 
work fine with a ethernet shield implementation, because out of the box the shield not work and the functions are more optimized to work with the arduino Yun, anyway like the adafruit says the librarie Works with the Adafruit CC3000, FONA, Arduino Yun, ESP8266 Arduino platforms, and anything that supports Arduino's Client interface (like Ethernet shield).

The physical implementation you can see in the following image:

![](https://s32.postimg.org/yu9r9bkdh/Photoboard.png)

PINOUT of the LCD to work with the ethernet shield:

9 -> 4 | 8 -> 6 | 7 -> 11 | 6 -> 12 | 5 -> 13 4 -> 14

And the eletronic scheme you can see below:

![](https://s31.postimg.org/wv2umoi4r/scheme.png)

And the result from my dashboard:

![dashboard](https://s9.postimg.org/dy6k69m73/dashboardesp8266.png)

And the fees from adafruit dashboard:

![](https://s31.postimg.org/iq16f64nv/temperature.png)

### **3-QoS:**

The Quality of Service (QoS) level is one feature of MQTT protocol is the ability to specify levels of QoS between sender and receiver. This allows an application to confirm that its data has been sucessfully published or not.

There are 3 QoS levels in MQTT:

1. At most once qos(0)
1. At least once qos(1)
1. Exactly once qos(2)

The adafruit library apply a class name Adafruit_MQTT_Publish[5] to implement QoS in the communication between publisher/subscriber and the broker. 

`class Adafruit_MQTT_Publish {`
 `public:`
  `Adafruit_MQTT_Publish(Adafruit_MQTT *mqttserver, const char *feed, uint8_t qos = 0);`
  `Adafruit_MQTT_Publish(Adafruit_MQTT *mqttserver, const __FlashStringHelper *feed, uint8_t qos = 0);`

  `bool publish(const char *s);`
  `bool publish(double f, uint8_t precision=2);  // Precision controls the minimum number of digits after decimal.`
                                                `// This might be ignored and a higher precision value sent.`
  `bool publish(int32_t i);`
  `bool publish(uint32_t i);`
  `bool publish(uint8_t *b, uint16_t bLen);`


`private:`
  `Adafruit_MQTT *mqtt;`
  `const char *topic;`
  `uint8_t qos;`
`};`

`class Adafruit_MQTT_Subscribe {`
 `public:`
  `Adafruit_MQTT_Subscribe(Adafruit_MQTT *mqttserver, const char *feedname, uint8_t q=0);`
  `Adafruit_MQTT_Subscribe(Adafruit_MQTT *mqttserver, const __FlashStringHelper *feedname, uint8_t q=0);`

  `void setCallback(SubscribeCallbackUInt32Type callb);`
  `void setCallback(SubscribeCallbackDoubleType callb);`
  `void setCallback(SubscribeCallbackBufferType callb);`
  `void removeCallback(void);`

  `const char *topic;`
  `uint8_t qos;`

  `uint8_t lastread[SUBSCRIPTIONDATALEN];`
  `// Number valid bytes in lastread. Limited to SUBSCRIPTIONDATALEN-1 to`
  `// ensure nul terminating lastread.`
  `uint16_t datalen;`

  `SubscribeCallbackUInt32Type callback_uint32t;`
  `SubscribeCallbackDoubleType callback_double;`
  `SubscribeCallbackBufferType callback_buffer;`

 `private:`
  `Adafruit_MQTT *mqtt;`
`};`

1- QoS 0(at most once) This first one is a minimal level of implementation and it guarantees a best effort delivery, like UDP in TCP/IP standard protocol suite. A message won’t be acknowledged by the receiver or stored and redelivered by the sender. This is often called “fire and forget” and provides the same guarantee as the underlying TCP protocol.

1- QoS 1(at least once) When using QoS level 1, it is guaranteed that a message will be delivered at least once to the receiver. But the message can also be delivered more than once, in fact from the capture of wireshark in the image below you see that the flag from the mosquitto[6] publisher setup to qos=1 send 4 [PSH, ACK] packets that ensures the message is ACK to the receiver. 

2- QoS 2(at least once)This is thehighest QoS, it guarantees that each message is received only once by the counterpart. It is the safest and also the slowest quality of service level. The guarantee is provided by two flows there and back between sender and receiver.[4] From the wireshark capture you can see that the mosquitto publisher setup send 6 [PSH, ACK] packets, given a more overhead in the transmission, but ensuring that the package is delivered in good condition.

![](http://i.imgur.com/oujjM3f.png?1)

### **4-Issues:**

1. The Pinout of the ethernet shield and the LCD display.
1. The function that ping the server to keep the mqtt connection alive, not work well in my implementation.

![](https://s31.postimg.org/pb02fvcaj/code.png)

### **5-Conclusion:**

MQTT is a protocol designed for communication on low-bandwidth and high-latency wireless networks, like WSN (Wireless Sensor Network) and devices in the world of Internet of things, arquitecture one-to-many communications pattern where messages are never sent directly from sender to receiver. Instead, they are sent to a message broker that filters the message and delivers it only to the recipients that have claimed an interest in that message[7].

**_writing..._**

### **References:**

* [1]http://mqtt.org/
* [2]https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html   
* [3]https://learn.adafruit.com/mqtt-adafruit-io-and-you/arduino-plus-library-setup?view=all
* [4]http://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels
* [5]https://github.com/adafruit/Adafruit_MQTT_Library
* [6]https://mosquitto.org/
* [7]Professional Android Open Accessory Programming with Arduino By Andreas Göransson & David Cuartielles Ruiz.



