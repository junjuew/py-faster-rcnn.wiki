＃Overview

This is a py-faster-rcnn repo adapted for TPOD.

#Measurements
##Time
faster-rcnn without warming up GPU memory would take ~800ms to detect 500x375. After warming up, the detection took ~250ms.

##Memory Usage
~1.6G at detection time on GPU