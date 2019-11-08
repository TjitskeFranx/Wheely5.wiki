Within this project we were able to create a prototype of the tile which was able to automatically change color of team when pressed, and has automatic wheelchair beacon recognition. Also we build a playground scale model with four extra pressable tiles so people could change the score of the game. The plan was to connect the score to a web interface, but unfortunately the JSON part didn't want to run on our Raspberry Pi. Therefore we created an demo user interface which demonstrates how the score in will be presented on a device which changes randomly. 

![](https://github.com/TjitskeFranx/Wheely5/blob/master/Explenation%20Project/Architecture-downsized%20cables%20to%20cloud.jpg)


## Final codes for prototype

### Step 1: Arduino
Put this code on the Arduino. This contains to functionalities:
1. Switching team whenever the tile is pressed. If you want to learn more about this part of code, you can read over here.
2. Once the tile is pressed, scan for the beacon that is attached to the wheelchair. Once the beacon is recognized AND the signal strength is strong enough, the tile recognizes the press action as a wheelchair action and can throw the tile in a certain 'power up' state. For more detailed information about this part of code, click here.


### Step 2: Set up Raspberry Pi
Put server code and run 


## Demonstration of the working prototype


## Reccommendations
