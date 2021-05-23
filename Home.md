# Warehouse Waiter
**_The multifunction warehouse robot._**

# Table of Contents

<img align="right" src="" alt="wikiHomePic" width="300"/>

   * [Abstract](#Abstract)
   * [Unity Simulation](#Unity-Simulation-)
   * [Coppelia Simulation](#Coppelia-Simulation-)
   * [Website & Google APIs](#Website--Google-APIs-)
      * [Website](#Website)
      * [Google APIs](#Google-APIs)
   * [Hardware & 3D design](#hardware--3d-design-)
      * [Hardware Schemes](#Hardware-Schemes)
      * [3D Parts](#3D-Parts)
   * [Video](#Video)

(📖 _You can find much more information about all the sections on each of the different repository wiki pages._)


# Abstract

Our robot works around a warehouse moving and organizing inventory. We have done a simulation in Coppelia in which low-level tasks such as the inverse kinematics of the robotic arm and image recognition tasks are seen. We have also implemented a simulation in Unity in which we abstract from those low-level details and focus on showing the operation of a bigger warehouse with many of our robots, working as a swarm so that the tasks are distributed efficiently between all of them.

Each robot is formed by a base capable of moving thanks to a set of wheels. This base carries a structure with an arm. The arm’s job will be to pick up the packages and drop them in a basket structure located near the arm, so it is able to carry more than one package at the same time. It has a GPS sensor so it is able to know where it is located at every moment, a camera to use computer vision techniques to recognize the texts of the boxes, and a remote wifi connection to receive tasks. We also have designed a website where the warehouse orders are stored, and a human worker can add manually and with his/her own voice orders to be processed by the robot swarm.

In the following sections, we explain a summary of the different features of the robot, **but more information can be seen in the different pages of the repository wiki**.

# Unity Simulation [📖](https://github.com/abel-gr/warehouse-robot/wiki/Unity-simulation "Unity Simulation Wiki")

TODO

# Coppelia Simulation [📖](https://github.com/abel-gr/warehouse-robot/wiki/Coppelia-simulation "Coppelia Simulation Wiki")

TODO

# Website & Google APIs [📖](https://github.com/abel-gr/warehouse-robot/wiki/Website-&-Google-APIS "Website & Google APIs Wiki")

A web page has also been created for this project in order to manage the stock of the warehouse where the swarm operates. Apart from this, you can also create the orders for the robots.
To make possible some of the functionalities of this website, several Google Cloud APIs have been used.

> ## Website

The website offers a visual representation of the warehouse stock. As mentioned above, it also allows operators to create orders either manually with buttons and text dialogues or with their own voice.

![Website](../raw/master/website/screenshots/web_general.png)

> ## Google APIs

To make possible many of the functionalities of the website, we have used some of the APIs offered by Google Cloud. Between them:
* Firebase.
* Cloud Functions API.
* Speech to Text.
* Vertex AI.

The following diagram summarizes the modules of the warehouse website graphically:

![WebScheme](../raw/master/website/screenshots/cloud%20scheme.png)

# Hardware & 3D design [📖](https://github.com/abel-gr/warehouse-robot/wiki/Hardware-&-3D-design "Hardware & 3D design Wiki")

Each robot of the swarm is the same, and they are formed by some 3D parts and the hardware and electronic pieces needed to make them perform.

> ## Hardware Schemes

These are electronic schemes of both of the computers used in a robot.
* Arduino:
<img src="https://github.com/abel-gr/warehouse-robot/blob/3b945618076eb216d86f7ee8583707f195d305c3/imgs/schemes/Arduino%20Scheme.png" alt="ArduinoScheme" width="600"/>

* Raspberry Pi:
<img src="https://github.com/abel-gr/warehouse-robot/blob/38a4724346a7a26a165cbe7cbfec180891aefbc8/imgs/schemes/RaspberryPi%20Scheme.png" alt="RaspScheme" width="600"/>

> ## 3D Parts

These are some of the parts that form the robot:

* Base & Basket:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/base.png" alt="3dBase" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/basket.png" alt="3dBasket" width="300"/>

* Basecone & Shoulder plate:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/basecone.png" alt="3dbasecone" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shoulderplate.png" alt="3dshoulderplate" width="300"/>

* Shoulder shell & Forearm:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shouldershell.png" alt="3dshouldershell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/forearm.png" alt="3dforearm" width="300"/>

* Elbow shell & Upper arm:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/elbowshell.png" alt="3delbowshell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/upperarm.png" alt="3dupperarm" width="300"/>

* Wirst shell & Shorter upper arm:
<img src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/wirstshell.png" alt="3dwirstshell" width="300"/>

<img align="right" src="https://github.com/abel-gr/warehouse-robot/blob/04acbda1ea0180f17e8066a65f9a8585afba3a3b/imgs/3d/shorter_upperarm.png" alt="3dshorterupperarm" width="300"/>

# Video
A short video showing all the functionalities of the project.

TODO