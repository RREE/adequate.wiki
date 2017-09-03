# Welcome to the Adequate Wiki!

The Adequate project provides command line clients for the MQTT protocol. All the hard work is provided by Dmitry Kazakov's [Components](http://www.dmitry-kazakov.de/ada/components.htm). Among them is an implementation of the [MQTT protocol](http://www.dmitry-kazakov.de/ada/components.htm#MQTT).

Neiter the Components nor the MQTT protocol are easy to understand. The wiki pages strive to extend the existing documentation that comes with Dmitry's Components.

The Adequate project consists of three programs

1. [aq_broker](aq_broker), a MQTT broker or MQTT server (does not yet work properly)
2. [aq_pub](aq_pub), a MQTT client for publishing single messages with a command line interface.
3. [aq_sub](aq_sub), a MQTT client for subscribing to a topic (including wildcards). It also only has a command line interface.
4. [mqtt2rrd](mqtt2rrd), a MQTT client that subscribes to a number of topics and forwards all received messages to a round robin database for time series values
5. [mqtt2influx](mqtt2influx), a MQTT client that subscribes to a number of topics and forwards all received messages to a InfluxDB database

## Introduction to MQTT
MQTT stands for Message Queue Telemetry Transport. It is intended for communication in sensor networks on limited devices and in unsecure and unstable networks. The current buzzwords are IoT (Internet of Things) and M2M (machine to machine communication)

Some interesting pages about MQTT
* [MQTT Essentials](http://www.hivemq.com/blog/mqtt-essentials-part2-publish-subscribe), These articles explain very well the essential ideas and features of MQTT.
  2. [MQTT Essentials Part 2: Publish & Subscribe](http://www.hivemq.com/blog/mqtt-essentials-part2-publish-subscribe)
  3. [MQTT Essentials Part 3: Client, Broker and Connection Establishment](http://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment)
  4. [MQTT Essentials Part 4: MQTT Publish, Subscribe & Unsubscribe](http://www.hivemq.com/blog/mqtt-essentials-part-4-mqtt-publish-subscribe-unsubscribe)
  5. [MQTT Essentials Part 5: MQTT Topics & Best Practices](http://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices)
  6. [MQTT Essentials Part 6: Quality of Service 0, 1 & 2](http://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels)
  7. [MQTT Essentials Part 7: Persistent Session and Queuing Messages](http://www.hivemq.com/blog/mqtt-essentials-part-7-persistent-session-queuing-messages)
  8. [MQTT Essentials Part 8: Retained Messages](http://www.hivemq.com/blog/mqtt-essentials-part-8-retained-messages)
  9. [MQTT Essentials Part 9: Last Will and Testament](http://www.hivemq.com/mqtt-essentials-part-9-last-will-and-testament)
  10. [MQTT Essentials Part 10: Keep Alive and Client Take-Over](http://www.hivemq.com/blog/mqtt-essentials-part-10-alive-client-take-over)
* [Official standard](http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html), I have seen worse documents. As a standardizing document it is quite readable.
* [Wikipedia entry on MQTT](https://en.wikipedia.org/wiki/MQTT)