Vision based systems are fundamental for those with disabilities or those who do not know how to use computers inherently. It makes computers accessible for more of the population. This is an image-based system using the Raspberry Pi and the Pi Camera. 

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/raspberrypi.png)
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/pi_camera.jpg)

It will capture images to preform hand gesture distinction and facial recognition.


# Hand Gesture distinction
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

The image labels are One-Hot Encoded for training and testing purposes as [1000] for left, [0100] for right, [0010] for palm, and [0001] for peace sign.

The input layer is 2500 (50x50) nodes, the hidden layer will be 25 nodes, with the output being 4 types of signs.
Loading the features and layers into our function is done in the main.m file.
The cost function we are using is defined as: 

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/cost_function_equation.png)

The feed forward computation can be found in nnCostFunciton.m file.
We minimize the cost function using the fmincg.m file.

Test accuracy of model in predict.m file.  Sample test image:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/cameraImage.jpg)

Accuracy:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/hand_accuracy.png)

Well enough accuracy. With a larger data set and more time running and training the AI, we would be able to achieve a much higher accuracy.

Finally we can test this neural network with images taken form the pi camera to perform actions.  It sends back a value of 1 to 4 representing the different gestures and runs and opens one of a few often used websites through the use of a subprocess. 
Code:
![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/handgesture_code.png)


# Facial Recognition
In this we feed the dataset containing 14 images with three distinguishable faces and use OpenCV, python, and deep learning to perform facial recognition on similar test images.

Sample of an image for input:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/facerecognition.jpg)

First, encoding of the image is done through the imported pickle module which will convert the image object into a byte stream and vice versa when we are predicting images.
We will iterate through each image in the dataset. Code:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/facial_recognition_code1.png)

Then we iterate over those encodings, using Dlib's Face Recognition Resnet Model V1, recognize and the closest matching face to the input image and draw the bounding box to that image. Code:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/facial_recognition_code2.png)

Sample of Output image:

![](https://github.com/aniljp97/CS5590/blob/master/Final%20Project/Documentation/ScreenShots/Output_facial_recognition.PNG)


## Conclusion
The overall performance of this project is evaluated based on hand recognition and facial distinction efficiency and accuracy. The runtime for the hand gesture recognition is above desired timing, and with more time, would be improved on and optimized for raspberry pi. The experimental and testing results suggest that this system is reliable for facial recognition and hand gesture recognition, with a ~90% accuracy rate. For the consumer, they will need a screen to provide visualization of video capture but is not needed for the system to work. The hand gesture commands are routed to the system for actions throughout the OS and can be customized by the user.