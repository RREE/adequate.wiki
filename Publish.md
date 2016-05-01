We will create a very simple client that publishes a single message. A prerequisite knowledge is the broker's address and of course the topic and the actual message. The publishing consists of the following steps:

1. create a communication socket 
2. connect to the MQTT broker
3. send the message
4. disconnect from the broker