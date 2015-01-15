# Camera selection
<img src="http://upload.wikimedia.org/wikipedia/commons/thumb/8/80/PlayStation-Eye.png/300px-PlayStation-Eye.png" width="256">
<img src="https://github.com/andreynech/linejudge/blob/master/data/images/tennis-ball.jpg" width="256">

The [fastest recorded tennis serve](http://en.wikipedia.org/wiki/Fastest_recorded_tennis_serves) is 263.4 km/h (163.7 mph). Obviously, by such speed the ball image will be motion-blurred which complicates recognition task. Simplest way to reduce blurring is to use higher frame rate for capturing. Hight-speed cameras could be very expensive and pose high requirements on the connected computer module.

As a trade-off between price and performance, we decide to use [PlayStation3 Eye camera](http://en.wikipedia.org/wiki/PlayStation_Eye). It can theoretically deliver 60FPS @ 640x480 or 120FPS @ 320x240 and [available for about 10USD](http://www.amazon.com/PlayStation-Eye-3/dp/B000VTQ3LU/ref=pd_bxgy_vg_img_y)

# Detection algorithm

We assume that there will be several devices (camera+computer) installed on the court each one is responsible for particular line. We also assume that device position is well known. For the first prototype, we will simply install the device at known position. Later, we can automatically deduce the camera position by recognizing lines on the court.

For test and development purposes, we made several videos from different viewpoints which could be found in project's [data/video/fuerte](https://github.com/andreynech/linejudge/tree/master/data/video/fuerte) directory.

We decide to use [OpenCV](http://www.opencv.org) library because of it's power and optimizations for Intel platform. The following list represents main steps of the ball recognition algorithm.

1. Remove static background. Most of the frame content is static because camera is looking at the certain part of the court. It is beneficial to exclude such static parts from processing. This step is done by [cv2.BackgroundSubtractorMOG()](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_video/py_bg_subtraction/py_bg_subtraction.html) function [documented here](http://docs.opencv.org/modules/video/doc/motion_analysis_and_object_tracking.html?highlight=backgroundsubtractormog#backgroundsubtractormog). The following image represents the result of background subtraction.
<img src="https://github.com/andreynech/linejudge/blob/master/data/images/screenshots/bkgnd-removal.png" width="100%">
<br>
Corresponding piece of code could be found in [find_ball_color.py](https://github.com/andreynech/linejudge/blob/master/src/find_ball_color.py#L98)

1. Use extracted foreground image (which is black and white, where black is background and white - foreground) as a mask on original frame to keep only moving areas. We [use bitwise and operation to achieve this](https://github.com/andreynech/linejudge/blob/master/src/find_ball_color.py#L115).

1. Removing all pixels which are not in certain color range (close to the ball color). For this purposes we convert image to HSV color space and [perform thresholding](https://github.com/andreynech/linejudge/blob/master/src/find_ball_color.py#L122). More details on this approach could be found in the [tennis ball recognition tutorial from Elphel folks](http://wiki.elphel.com/index.php?title=OpenCV_Tennis_balls_recognizing_tutorial). It results in the following image:
<img src="https://github.com/andreynech/linejudge/blob/master/data/images/screenshots/hsv-thresholding.png" width="100%">
<br>
The main problem here is selecting appropriate color range. It is difficult to make it work robust under changing light conditions. For this prototype we are manually tuning the color range. In the future we will apply some machine-learning algorithms to automatically adapt to changing lighting conditions.

3. Perform [morphological open/close operations](https://github.com/andreynech/linejudge/blob/master/src/find_ball_color.py#L78) to make the ball image more homogeneous.

4. Apply either Hough circle detection algorithm or using CV's contour detection functionality to find ball position on the screen.
