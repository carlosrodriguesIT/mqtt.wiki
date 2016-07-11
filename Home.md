# Welcome to the mqtt arduino ethernet shield wiki!

![](https://s31.postimg.org/bu7r4adcb/IMG_9290.jpg)

### **1-Introdution**

MQTT is a Client Server publish/subscribe messaging transport protocol. It is light weight, open, simple, and designed so as to be easy to implement. These characteristics make it ideal for use in many situations, including constrained environments such as for communication in Machine to Machine (M2M) and Internet of Things (IoT) contexts where a small code footprint is required and/or network bandwidth is at a premium.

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

![](https://s31.postimg.org/iq16f64nv/temperature.png)

### **3-Issues:**

1. The Pinout of the ethernet shield and the LCD display.
1. The function that ping the server to keep the mqtt connection alive, not work well in my implementation.

![](https://s31.postimg.org/pb02fvcaj/code.png)


### **References:**

* [1]http://mqtt.org/
* [2]https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html   
* [3]https://learn.adafruit.com/mqtt-adafruit-io-and-you/arduino-plus-library-setup?view=all




