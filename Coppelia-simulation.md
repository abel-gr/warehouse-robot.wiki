## Optical Character Recognition

Using a labeling algorithm with connectivity to 8, we assign a number to each region in a first iteration throughout the image from left to right and top to bottom. The regions that come into contact are stored in a dictionary and in a second iteration, they are put together into a single number. We show the result visually in the following image in which each letter is assigned a different number (some colors look the same, but because there are many and they are similar, they really are different).

![LabelingResult](../raw/master/Simulation/Coppelia/screenshots/OCR_labelingResult.png)

Since we have the image in which each letter or number has a region with a unique number, we can easily find a bounding box for each letter, segment them and crop them:

![Segmentation](../raw/master/Simulation/Coppelia/screenshots/OCR_segmentation1.png)

Now each cropped image is passed to a multi-layer perceptron that we have trained ourselves (and serialized, so that the training process only needs to be done once). We get the class it belongs to, and each class belongs to a letter or number. We put together all the outputs in a single string taking into account the average distances between the letters, horizontal and vertical, in order to automatically obtain the blank spaces and line breaks for all the input images to show the text as it was seen in the image, but in string format.

## Inverse kinematics

The arm of our robot has 4 axes, the minimum to be able to comfortably make the movement of picking up a box with a suction cup from the upper part, which is the one with the best grip, and placing it in the basket.

| Axis 	| \theta  	| d  	| a  	| \alpha 	|
|------	|---------	|----	|----	|--------	|
| 1    	| \theta1 	| l1 	| 0  	| 90º    	|
| 2    	| \theta2 	| 0  	| l2 	| 0      	|
| 3    	| \theta3 	| 0  	| l3 	| 0      	|
| 4    	| \theta4 	| 0  	| 0  	| -90    	|

## Trajectory Following

TODO

...




###### _[BACK HOME](https://github.com/abel-gr/warehouse-robot/wiki)_