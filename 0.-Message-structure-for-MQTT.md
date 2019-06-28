## MQTT Message structure

MQTT message consists of two parts. A topic and a payload. The topics are sort of a message identification that can be formed however you want. A topic can consist of multiple parts separated by the delimiter "/". Some examples are "unity/deviceID/connect" and "unity/deviceID/event". Here we have two separate message topics that could be subscribed to separately to only receieve messages within those topics. With the delimiter "/", a client could subscribe to just the "unity/deviceID" part of the topics to receive messages from both of the other two topics. To do this, the client would have to suscribe to the topic "unity/deviceID/#". The '#' part of the topic means that the client is subscribing to all sub-topics within that topic. This means it receives messages from both the "connect" and "event topics as well. 

With this, we have two general topic types in our system; the "unity/#" topic that the Unity game subscribes to, and the "deviceID/#" that the Arduinos or other clients subscribe to. "deviceID" here being the unique ID of each device connecting, in the Arduinos case their MAC-address. We also have a special "unityconnect/hello" message that's sent whenever unity goes online. This gives us the following message types.

### Action Message

These are messages sent from unity to a device to update one of its actuators. The general form of this message is "deviceID/action/component/updatetype". Here the deviceID is the MAC-address of the device for the particular setups we have, action is the message type, component is the component/actuator to update, and updatetype is what type of update we want to do. An updatetype could be the state of something, color of a light, etc. 

### Event Message

These are messages sent from a client to unity to update its digital presentation within unity. If a button on the client is pressed, an event message is sent to unity to update its state. Same with a release. The general form of this message is "unity/deviceID/event/component/updatetype". Here the deviceID is the MAC-address of the device for the particular setups we have, event is the message type, component is the component/sensor to update, and updatetype is what type of update we want to do. An updatetype could be the state of something, sensor data, etc. 

### Get Message

These are messages sent from unity to a device to get the value of typically a sensor. This could be a replacement of a continuous message stream from the device client to unity. The general form of this message is "deviceID/get/component/valuetype". Here the deviceID is the MAC-address of the device for the particular setups we have, get is the message type, component is the component/sensor to get a value from, and valuetype is what type of value we want to do. A valuetype could be the state of something, other sensor data, etc.

### Value Message

These are messages sent from a client to unity as a response to a get message received. The value message is usually to sent the requested value back to unity. The general form of this message is "unity/deviceID/value/component/valuetype". Here the deviceID is the MAC-address of the device for the particular setups we have, value is the message type, component is the component/sensor to get a value from, and valuetype is what type of value we want to do. A valuetype could be the state of something, other sensor data, etc. In actuality, this message type is very similar to the event message type and could be handled by the same methods in Unity, but have different methods in case we want different handling.

### Ping message

The ping message type is a simple message initiated from Unity in the form of "deviceID/ping" to see if the device is still connected to the system. As a response to this, the device sends a "unity/deviceID/ping" message letting Unity know the device is still connected. If Unity doesn't receive a response from the device, it unlinks that digital twin so another device can connect to it. 

### Unity Connect / Hello Message

This message is one that Unity sends out when it connects to the MQTT broker. It's in the form of "unityconnect/hello". In our setup, when a device receives this message, it resets its output values to start out fresh and sends a new connect message to unity. 