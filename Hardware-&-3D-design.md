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

Regarding the design of the 3d pieces, as we did not have much experience with 3d modeling programs and we did not have much time, we decided to look for a model available on the internet. After a long search, we found [THIS](https://www.thingiverse.com/thing:3327968/files) design from the user [LoboCNC](https://www.thingiverse.com/lobocnc/designs) on [Thingiverse](https://www.thingiverse.com/).

Once we had the arm, we only needed to create the design of the base and the basket using Tinkercad. For the arm actuator, (which carries the suction cup, the camera, and an ultrasonic sensor) we used the same model as the base but on a smaller scale.

Finally, we only need a set of 2 wheels for the motorized front wheels and another set of 2 free or "crazy" wheels.

The creator of the arm design included a tutorial for the building of the whole thing made by another user ([John Lauer](https://www.youtube.com/channel/UCmysy_KTozjivarUVG4mlPw)):

* [Part 1](https://www.youtube.com/watch?v=tEbJV32GyYU).
* [Part 2](https://www.youtube.com/watch?v=RdmdFIhCo4M).
* [Part 3](https://www.youtube.com/watch?v=4o3d7_WZ_DQ).

As our project was simulation focused we have not used all the 3D models that the post offers, like the ones that support the servos or the gears, etc. Although we have not implemented them within the simulation, we have added those files in the [Extras](https://github.com/abel-gr/warehouse-robot/tree/main/3D%20Components/Extras) folder within the [3D Components](https://github.com/abel-gr/warehouse-robot/tree/main/3D%20Components).

Here is a picture of every 3D model we used in the simulation:


* Base & Basket:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/base.png" alt="3dBase" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/basket.png" alt="3dBasket" width="300"/>

* Basecone & Shoulder plate:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/basecone.png" alt="3dbasecone" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shoulderplate.png" alt="3dshoulderplate" width="300"/>

* Shoulder shell & Shoulder cap:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shouldershell.png" alt="3dshouldershell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/5614aa6accd3009056686958167021b922c1d573/imgs/3d/shouldercap.png" alt="3dshouldercap" width="300"/>

* Elbow shell & Elbow cap:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/elbowshell.png" alt="3delbowshell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/5614aa6accd3009056686958167021b922c1d573/imgs/3d/elbowcap.png" alt="3delbowcap" width="300"/>

* Forearm & Upper arm:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/forearm.png" alt="3dforearm" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/upperarm.png" alt="3dupperarm" width="300"/>

* Wirst shell & Wirst cap:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/wirstshell.png" alt="3dwirstshell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/5614aa6accd3009056686958167021b922c1d573/imgs/3d/wristcap.png" alt="3dwirstcap" width="300"/>

* Shorter upper arm & activator base (same model as Base but in a smaller scale):
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shorter_upperarm.png" alt="3dshorterupperarm" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/base.png" alt="3dBase" width="300"/>

And to finish, we also implemented [this](https://www.tinkercad.com/things/9iCPdYKZhGD) design of a metal structure from Tinkercad, created by [Hernan Bueno](https://www.tinkercad.com/users/hhdFDOFKmAK-hernan-bueno) and published under the CC-BY-SA 3.0 license. We have modified it to be able to create the shelves of the warehouse.

# Final result

Here is a 3D model of how the robot would look in real life (with some added cosmetics for presentation's sake). You can find the .stl file of this 3D model [HERE](https://github.com/abel-gr/warehouse-robot/blob/420971c8c7eb5fa64be177c9bf25b063906ed21b/3D%20Components/COMPLETE-WarehouseWorker.stl).

<p align="center">
  <img src="https://github.com/abel-gr/warehouse-robot/blob/920ffb5b9f62afbd38953e79fb508d21b77a29ac/imgs/WarehouseWorker.png" alt="Complete3D" width="800"/>
</p>

###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_