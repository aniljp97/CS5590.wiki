In this ICP, we make a moving robot using ultrasonic sensors to avoid hitting objects coming in its front and make a robot to follow a line using line guide sensor available in the EELEGO Robot box. 

![](https://github.com/aniljp97/CS5590/blob/master/ICP-11/Documentation/Screenshots/PIC-1.jpg)

Code for obstacle avoidance:

![](https://github.com/aniljp97/CS5590/blob/master/ICP-11/Documentation/Screenshots/SC-1.png)

Uses Ultrasonic sensor to measure distance from object directly in front of the robot.  Once it hits the specified distance from an object the servo swivels the ultrasonic sensor to check the distance from the closest object to the left and the right.  Whichever distance is further away, the robot turns to that direction and continues in that direction.  Those instructions are on loop.

[Video of obstacle avoidance in action](https://www.youtube.com/watch?v=aOjxe3a8GzM)

Code for line tracking:

![](https://github.com/aniljp97/CS5590/blob/master/ICP-11/Documentation/Screenshots/SC-2.png)

The line tracking module has 3 sensor that have light emitting next to them. Based on the amount of light the sensor receives from the reflection of the light to the ground decides where the line is and how to turn accordingly.  That is why the ground around the tape in close to white and highly light reflecting as opposed to the black tape that the robot follows.

[Video of line tracking in action](https://www.youtube.com/watch?v=53295LDhVSQ)


### Contributors: 
1. [Daudi](https://github.com/Daudimania)
2. [Saeed](https://github.com/SaeedAlmohisen)