# MQTT Quality of Service

There is a good explanation of the basic concept at the [HiveMQ page](http://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels). The basic results are
* The client sets the QoS level. In the DK's components they are defined [as](http://www.dmitry-kazakov.de/ada/components.htm#GNAT.Sockets.MQTT.QoS_Level):
`type QoS_Level is (At_Most_Once, At_Least_Once, Exactly_Once);`. `At_Most_Once` is level 0, `At_Least_Once` is level 1 and `Exactly_Once` is level 2.