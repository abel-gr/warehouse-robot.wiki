Our simulation in coppelia represents a low level simulation that aims to be as realistic as possible, with the intention that this project is not only in the theoretical framework, but that it is seen as a perfectly executable project in reality. Therefore, in this simulation we will not focus on the swarm behaviour or the purpouse of the accions. We will focus in the actions themselves, and the acction of this robot are pretty straightforward: Take boxes, identify them, move around the warehouse, and drop the boxes.

## Software architecture
![Software architecture](../raw/master/Simulation/Coppelia/screenshots/software_architecture.jpeg)

In respect of the software architecture, it is a structure of connected classes. As can be seen in the diagram, we have the classes Sensors, Motors (or Legs), Arm and the one that links them together, the Brain class. The first three classes will be in charge of simple tasks of the robot, for example: getting the image from the camera, moving forward, or moving the arm to a specific position. Each of these actions does not depend on the actions of other software modules. The more complex processes, those requiring actions from several modules, will be implemented in the Brain classes, which will have access to an instance of each class.

### Sensors
The main function of this class will be to deal with the camera of the robot, the ultrasonic sensor, and the orientation of the robot.
In this class we can find the following methods:

#### getImage()
This method will retrieve the image from the vision sensor of the robot and store it on a Image class we created, which will have computer vision related algorithms. The instance of the Image object will be returned, so the brain class will be able to use it.



## Optical Character Recognition for package recognition

Using a labeling algorithm with connectivity to 8, we assign a number to each region in a first iteration throughout the image from left to right and top to bottom. The regions that come into contact are stored in a dictionary and in a second iteration, they are put together into a single number. We show the result visually in the following image in which each letter is assigned a different number (some colors look the same, but because there are many and they are similar, they really are different).

![LabelingResult](../raw/master/Simulation/Coppelia/screenshots/OCR_labelingResult.png)

Since we have the image in which each letter or number has a region with a unique number, we can easily find a bounding box for each letter, segment them and crop them:

![Segmentation](../raw/master/Simulation/Coppelia/screenshots/OCR_segmentation1.png)

Now each cropped image is passed to a multi-layer perceptron that we have trained ourselves (and serialized, so that the training process only needs to be done once). We get the class it belongs to, and each class belongs to a letter or number. We put together all the outputs in a single string taking into account the average distances between the letters, horizontal and vertical, in order to automatically obtain the blank spaces and line breaks for all the input images to show the text as it was seen in the image, but in string format.

## Inverse kinematics for our arm

The arm of our robot has 4 axes, the minimum to be able to comfortably make the movement of picking up a box with a suction cup from the upper part, which is the one with the best grip, and placing it in the basket.

The Denavit-Hartenberg matrix of our arm is as follows:

| Axis 	| &theta;  	| d  	| a  	| &alpha;	|
|------	|---------	|----	|----	|--------	|
| 1    	| &theta;<sub>1</sub>	| l1 	| 0  	| 90º    	|
| 2    	| &theta;<sub>2</sub>	| 0  	| l2 	| 0      	|
| 3    	| &theta;<sub>3</sub>	| 0  	| l3 	| 0      	|
| 4    	| &theta;<sub>4</sub>	| 0  	| 0  	| -90    	|

As we have 4 angles and only 3 equations we cannot solve the system. So we must apply another method of inverse kinematics other than solving the system. We could use mechanical decoupling but in this case we prefer to use the geometric method.

See [Geometric approach to inverse kinematics](https://www.researchgate.net/publication/228412878_Geometric_approach_to_inverse_kinematics_for_arm_manipulator) for more information about the geometrical model of a robotic arm.







###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_