Welcome to the IoT-project_2018 wiki!

### What is this project?

This project is the thesis work of Magnus Bärnholt and Andreas Lyngby for their thesis. The aim of this project was to make a framework in Unity for connecting devices using the MQTT messaging protocol to Unity, so they can be used in games, etc. 

### Why use MQTT and not some other message protocol?

MQTT is an ISO standard (https://www.iso.org/standard/69466.html) for messaging in internet of things. It's also very lightweight and suitable for devices like Arduinos. 

### Do I need your Arduino code to work with the project?

No. As said earlier, this project aims to connect any device using MQTT to Unity. If you can set up the correct message structure (topics in MQTT) that fits with the framework, then any device using MQTT should work with the framework. You may need to develop subclasses for the specific device and its components, but we do have multiple examples of this.

### What part of the code is the framework, and what's extra code?

The main part of the framework are the three classes MQTTHandler.cs, TwinObject.cs and DeviceComponent.cs. All the other classes bundled with the framework are either extra helping classes or examples for how to use the framework. Each configuration in the "ExampleConfigurations" folder is an example of a configuration setup where the components(examples in the folder "ExampleComponents") are all developed towards some Arduino prototypes using the components specified. Eh. a "tile" object using a Ring Light, Time of Flight sensor, Tone Player, and an IMU. 

### Old information?

The wiki might have some old documentation about the classes either bundled with the framework, or in the framework itself. 

