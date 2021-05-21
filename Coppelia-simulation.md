## Optical Character Recognition

Using a labeling algorithm with connectivity to 8, we assign a number to each region in a first iteration throughout the image from left to right and top to bottom. The regions that come into contact are stored in a dictionary and in a second iteration they are put together into a single number. We show the result visually in the following image in which each letter is assigned a different number (some colors look the same, but because there are many and they are similar, they really are different).

![LabelingResult](../raw/main/Simulation/Coppelia/screenshots/OCR_labelingResult.png)

Since we have the image in which each letter or number has a region with a unique number, we can easily find a bounding box for each letter, segment them and crop them:

![Segmentation](../raw/main/Simulation/Coppelia/screenshots/OCR_segmentation1.png)

## Inverse kinematics

TODO

## Trajectory Following

TODO

...