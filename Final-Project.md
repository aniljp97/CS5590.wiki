Vision based systems are fundamental for those with disabilities or those who do not know how to use computers inherently. It makes computers accessible for more of the population. This is an image-based system using the Raspberry Pi and the Pi Camera. 
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/raspberrypi.png)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/pi_camera.jpg)
It will capture images to preform hand gesture distinction and facial recognition.

### Hand Gesture distinction
In this increment of the project, we are distinguishing between 4 different hand gestures: left, right, palm, peace. 

Takes in as input, supported 480p images in RGB format.  Samples of initial input:
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/left%20(1).jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/palm%20(1).jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/peace%20(1).jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/right%20(1).jpg)

The images are resized to be a 50x50 image using the function imresize. It takes the parameters of the original size and the scale. Then the image is converted from the RGB to the YCbCR color scale. This is so we can easily gray scale the image for easier reading of lines. 
The above initial after image conversion:
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/left%20(1)_resized.jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/palm%20(1)_resized.jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/peace%20(1)_resized.jpg)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/right%20(1)_resized.jpg)



