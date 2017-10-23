# Overview

This is a py-faster-rcnn repo adapted for TPOD.

# Measurements

## Time
faster-rcnn without warming up GPU memory would take ~750ms to detect 500x375. After warming up, the detection took ~250ms.

## Memory Usage
~1.6G at detection time on GPU

## Train and Test Set format
3 file: a image_list, a label_list, and a label_name file

* image_list is a file with paths pointing to training images. e.g.

````
dataset/extract/1495688206_apple_training/0/4/413.jpg
dataset/extract/1495688206_apple_training/0/4/414.jpg
dataset/extract/1495688206_apple_training/0/4/415.jpg
````

* label_list is a file with labels corresponding to each training image in a single line. Different classes is separated by '.', multiple annotations belonging to the same class is separated by ';', and the coordinates (x,y,w,h) is separated by ','. The order of annotations belonging to different classes should follow the order of class labels in label_name file. e.g. (1st and 3rd classes don't appear in following 2 frames. There are 2 instances of 2nd classes in the frames)

````
.566,169,53,86;240,79,201,185.
.566,169,53,86;240,79,201,185.
````

* label_name is a file with class names at each line. e.g.

````
red_cup_bottom
red_cup_side
red_cup_top
````