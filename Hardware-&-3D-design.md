For this project, we had a budget of more or less 100€, we ended up exceeding it a bit, but within the allowed margins. With this budget, we selected the electronics and had some extra for the 3D parts, taking into account that we have a 3D printer.

# Hardware Schemes

Here we listed all the electronics we needed to get for the construction of this robot:

* Arduino UNO.
* Raspberry Pi.
* Raspberry cam.
* DC motor x2.
* Servomotor x4.
* Suction kit.
* Ultrasonic sensor x3.
* GPS Gy-Neo6MV2.
* WIFI Chip ESP8266.
* Controller L293D x2.

We primarily used the Arduino board. It controls every motor thanks to the L293D s, the servomotors for the actual arm, the DC motors for the front wheels, and the motor for the suction pad. We also connected to it the WiFi chip used for the wireless communication with the robot. And finally, all the ultrasonic sensors whose function is to avoid the robot running into things and helping it at picking the packages.

Here there is the Arduino's scheme:
<img src="https://github.com/abel-gr/warehouse-robot/blob/3b945618076eb216d86f7ee8583707f195d305c3/imgs/schemes/Arduino%20Scheme.png" alt="ArduinoScheme" width="1000"/>
###### (_we utilized a DC motor to represent the pneumatic suction motor as the software we used to make this scheme lacked a model for it_)

However, as our robot needs a camera to provide him with vision, we end up needing to get a Raspberry Pi board with its Raspberry cam. Also, as we ran out of pins in the Arduino board, we connected to the Raspberry Pi the GPS chip that provides us with information about the location of our robot.

Here there is the Raspberry Pi's scheme:
<img src="https://github.com/abel-gr/warehouse-robot/blob/38a4724346a7a26a165cbe7cbfec180891aefbc8/imgs/schemes/RaspberryPi%20Scheme.png" alt="RaspScheme" width="1000"/>

# 3D Parts

TODO