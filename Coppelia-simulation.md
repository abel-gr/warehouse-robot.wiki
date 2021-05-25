Our simulation in coppelia represents a low level simulation that aims to be as realistic as possible, with the intention that this project is not only in the theoretical framework, but that it is seen as a perfectly executable project in reality. Therefore, in this simulation we will not focus on the swarm behaviour or the purpouse of the accions. We will focus in the actions themselves, and the acction of this robot are pretty straightforward: Take boxes, identify them, move around the warehouse, and drop the boxes.

# Software architecture
![Software architecture](../raw/master/Simulation/Coppelia/screenshots/software_architecture.jpeg)

In respect of the software architecture, it is a structure of connected classes. As can be seen in the diagram, we have the classes Sensors, Motors (or Legs), Arm and the one that links them together, the Brain class. The first three classes will be in charge of simple tasks of the robot, for example: getting the image from the camera, moving forward, or moving the arm to a specific position. Each of these actions does not depend on the actions of other software modules. The more complex processes, those requiring actions from several modules, will be implemented in the Brain classes, which will have access to an instance of each class.

## Sensors
The main function of this class will be to deal with the camera of the robot, the ultrasonic sensor, and the orientation of the robot.
In this class we can find the following methods:

* getImage():

This method will retrieve the image from the vision sensor of the robot and store it on a Image class we created, which will have computer vision related algorithms. The instance of the Image object will be returned, so the brain class will be able to use it. To boost recognizing performance we apply a segmentation algorithm to the raw image we get. As we can see in the first image, the input from the camera is not good enogh to try to recognize the number, the segmentation algorithm will take it and leave us with the second image. A much better image for recognizing.

<img align="center" src="../raw/master/Simulation/Coppelia/pre-segment.jpg" alt="presegment" width="300"/>
<img align="center" src="../raw/master/Simulation/Coppelia/post-segment.jpg" alt="postsegment" width="300"/>

* getDistance():

getDistance will return the distance with the nearest object detected by the ultrasonic sensor. This data can be used by the brain, for example, to stop moving.

* yaw():

This method will return Yaw. Yaw is the name given to the rotation in relation to the up vector of the robot. 

### Optical Character Recognition for package recognition, on Image class
When we recieve the image from the camera we process it to find out the identification number from the box.
Using a labeling algorithm with connectivity to 8, we assign a number to each region in a first iteration throughout the image from left to right and top to bottom. The regions that come into contact are stored in a dictionary and in a second iteration, they are put together into a single number. We show the result visually in the following image in which each letter is assigned a different number (some colors look the same, but because there are many and they are similar, they really are different).

![LabelingResult](../raw/master/Simulation/Coppelia/screenshots/OCR_labelingResult.png)

Since we have the image in which each letter or number has a region with a unique number, we can easily find a bounding box for each letter, segment them and crop them:

![Segmentation](../raw/master/Simulation/Coppelia/screenshots/OCR_segmentation1.png)

Now each cropped image is passed to a multi-layer perceptron that we have trained ourselves (and serialized, so that the training process only needs to be done once). We get the class it belongs to, and each class belongs to a letter or number. We put together all the outputs in a single string taking into account the average distances between the letters, horizontal and vertical, in order to automatically obtain the blank spaces and line breaks for all the input images to show the text as it was seen in the image, but in string format.

## Legs
This class will be the one moving the wheels to perform certain movements.

* forward(speed):

This method will move the wheels forward at same speed, so a straight movement is performed.

* turn_left(speed):

Left wheel at desired speed and right wheel at inverse speed (backwards), will perform a turn to the left.

* turn_right(speed):

Right wheel at desired speed and left wheel at inverse speed (backwards), will perform a turn to the right.

* stop():

This method will put both wheels to 0 speed.

## Arm

This class will give certain angles to each of the 4 joints of the robot. It also stores the actual axis positions.

* setEffector(val): 

This method will activate or deactivate the suction cup. Val = 1 means activate and val = 0 means deactivate.

* direct(angles)

This method recieves 4 angles, and sends them to the joints. This is the method that makes the arm move.

* move_to(coords):

This method is the inverse kinematic algorithm. It will calculate the angles needed to put the suction cup on a certain point of the world. That means that if we know the coordinates from a box, we can move the arm there, and take. This method also uses "direct" method in order to actually move the arm with the calculated angles.

* confort(): 

Moves the arm to a confort position near the actual position. That means a position where the arm can rotate without colliding with the robot itself, even with a box on the suction cup. 

* forward():

Moves the arm to a position where the "hand" is pointing forward. So the camera and the ultrasonic sensor will be able to detect objects on the way.

### Inverse kinematics for our arm

The arm of our robot has 4 axes, the minimum to be able to comfortably make the movement of picking up a box with a suction cup from the upper part, which is the one with the best grip, and placing it in the basket.

The Denavit-Hartenberg matrix of our arm is as follows:

| Axis 	| &theta;  	| d  	| a  	| &alpha;	|
|------	|---------	|----	|----	|--------	|
| 1    	| &theta;<sub>1</sub>	| l1 	| 0  	| 90º   |
| 2    	| &theta;<sub>2</sub>	| 0  	| l2 	| 0     |
| 3    	| &theta;<sub>3</sub>	| 0  	| l3 	| 0     |
| 4    	| &theta;<sub>4</sub>	| 0  	| l4  	|     	|

As we have 4 angles and only 3 equations we cannot solve the system. So we must apply another method of inverse kinematics other than solving the system. We could use mechanical decoupling but in this case we prefer to use the geometric method.

See [Geometric approach to inverse kinematics](https://www.researchgate.net/publication/228412878_Geometric_approach_to_inverse_kinematics_for_arm_manipulator) for more information about the geometrical model of a robotic arm.

## Brain:

The constructor of this class will connect the class to the Coppelia Enviroment, and get all the needed handles. Then it will instantiate one of each of the other classes, and provide them with the handles they need. It will also have two Package class instances, representig the two packages the robot can carry on his basket.

* take_photo(coords):

This method will move the arm using "move_to" to the position of the box, but a bit higher, in order to have a good angle for a photo. The image is processed and the id detected is returned.

<img align="center" src="../raw/master/Simulation/Coppelia/screenshots/take_photo.gif" alt="take_photo_gif" width="300"/>



* take_package(coords, slot):

Similar with take_photo but this time the arm is moven to the top of the box, and the setEffector(1) is called. We grab the box and move it to the desired slot. Slots are the two position in the basket where we can move the box. Slot 1 is the position at the left and slot 2 is the one at the right. Once the arm is in the slot, the effector is shut down so the box falls into the basket at the correct position.


<img align="center" src="../raw/master/Simulation/Coppelia/screenshots/take_pack.gif" alt="take_pack_gif" width="300"/>

* save_package(coords, slot):

This method is a combination of the last two methods. The main duty of this method is to take a package and store its id in the Package class instance of the correct slot. So both "take_package" and "take_photo" are called.

* drop_package(coords, slot):

This method will take the package of the desired slot and drop it at the given coordinates. It will also clean the stored info about this package

<img align="center" src="../raw/master/Simulation/Coppelia/screenshots/drop_pack.gif" alt="take_pack_gif" width="300"/>

* go_to(coords):

This method moves the robot forward until it reaches a specific coordinate. By combining this procedure with some turns, it is possible to reach any coordinate in the warehouse.

* check():
This method is called all around the other methods of Brain. His duty is to make sure that the orientation of the robot is the correct. It is necessary because the inertia of the arm can alterate the orientation of the robot, due to the fact that both rear wheels are freewheels. 


###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_