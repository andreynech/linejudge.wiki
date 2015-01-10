# Ball detection
There are two pieces of hardware involved: USB camera and Intel Edison module. They are selected by taking in account several aspects in including primary goal to build low cost solution, need to use Edison module for Intel's challenge, ball speed, etc.

## Camera selection
<img src="http://upload.wikimedia.org/wikipedia/commons/thumb/8/80/PlayStation-Eye.png/300px-PlayStation-Eye.png" width="256">

The [fastest recorded tennis serve](http://en.wikipedia.org/wiki/Fastest_recorded_tennis_serves) is 263.4 km/h (163.7 mph). Obviously, by such speed the ball image will be motion-blurred which complicates recognition task. Simplest way to reduce blurring is to use higher frame rate for capturing. Hight-speed cameras could be very expensive and pose high requirements on the connected computer module.

As a trade-off between price and performance, we decide to use [PlayStation3 Eye camera](http://en.wikipedia.org/wiki/PlayStation_Eye). It can theoretically deliver 60FPS @ 640x480 or 120FPS @ 320x240
