# **Sender Python App**
## what does it do?
* sends data to flexmeasures 
* Sets Mosquitto (MQTT) parameters
* Creates a function to publish simulated sensor data
* Creates a MQTT client
* Handles any exceptions that may occur

To view the program visit the [Sender](https://github.com/Dexter-Oshio/Emmanuel-energyflex/blob/master/sender.py) program in the master branch. 

Introduction
-------------
This is a Python script that simulates sensor data and publishes it to an MQTT broker. The script uses the paho.mqtt.client library, which provides a client implementation of the MQTT protocol, to connect to the broker and publish data. The script generates random integer values between 0 and 100 to simulate sensor data and publishes them to a specified MQTT topic.

MQTT Parameters
---------------
The following MQTT parameters are set in the script:

- broker_address: the address of the MQTT broker, set to "localhost" in the script
- port: the port number used by the MQTT broker, set to 1883 in the script
- topic: the MQTT topic to which the simulated sensor data will be published, set to "sensor_data" in the script

Publish Data Function
---------------------
The publish_data function generates a random integer between 0 and 100 and prints the value to the console. This value represents the simulated sensor data. The function then publishes the data to the MQTT topic specified in the parameters.

MQTT Client
-----------
The script creates an instance of the paho.mqtt.client library's Client class to connect to the MQTT broker. The connect method is used to establish the connection to the broker using the broker_address and port specified in the parameters.

Continuous Publishing
---------------------
The script uses a try-except block to continuously publish the simulated sensor data to the MQTT broker. The while loop runs indefinitely and calls the publish_data function every 5 seconds. The script also includes a KeyboardInterrupt exception handler that closes the connection to the MQTT broker when the user presses Ctrl + C. The script also includes an exception handler for any other exceptions that may occur during execution. Finally, the script uses a finally block to disconnect from the MQTT broker regardless of any exceptions that may have occurred.

Conclusion
----------
This script provides a simple example of how to simulate and publish sensor data to an MQTT broker using Python and the paho.mqtt.client library. The script generates random data to simulate sensor readings, connects to an MQTT broker, and continuously publishes the simulated data to a specified topic.
