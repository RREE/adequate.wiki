# Publishing messages from a client

We will create a very simple client that publishes a single message. A prerequisite knowledge is the broker's address and of course the topic and the actual message. The publishing consists of the following steps:

1. create a communication socket
2. connect to the MQTT broker
3. send the message
4. disconnect from the broker


## Some sample code to realize the above steps

### 1. create a communication socket
See the actual code in `aq_pub.adb` and `mqtt_clients.ads`. The declarations for the server, client and connections are a bit convoluted in the Components. I will try to explain it in a separate page.

```Ada
       Factory   : aliased Connections_Factory;
       Server    : aliased Connections_Server (Factory'Access, 0);
       Reference : Handle;
    begin
       Set (Reference,
            new MQTT_Client (Listener             => Server'Unchecked_Access,
                             Input_Size           => 80,
                             Output_Size          => 80,
                             Max_Subscribe_Topics => 20));
       declare
          Client : MQTT_Client renames MQTT_Client (Ptr (Reference).all);
       begin
          Connect (Server, Client'Unchecked_Access, "test.mosquitto.org", 1833);
```

Then wait for the actual connection

```Ada
    while not Is_Connected (Client) loop -- busy waiting
       delay 0.01;
    end loop;
```

### 2. connect to the MQTT broker 

Tell the server who we are

```Ada
    Send_Connect (Client, "aq_pub");
```

### 3. send the message

```Ada
    Send_Publish (Client,
                  Topic   => "test/topic",
                  Message => "42",
                  Packet  => (At_Least_Once, 13)); 
                  -- arbitrary packet identification number
```

### 4. close the connection

```Ada
    Send_Disconnect (Client);
```
