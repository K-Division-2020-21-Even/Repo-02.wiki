# ### _Welcome to the Repo-02 wiki!_

## _Gesture Controlled Robot_

Introduction -

 ### What is a gesture controlled robot?

In this short journey let us introduce you to a Gesture controlled robot.
A Robot is an electro-mechanical system that is operated by a computer program. Robots can be autonomous or semi-autonomous. An autonomous robot is not controlled by human and acts on its own decision by sensing its environment.
These robots can be controlled by various means like voice recognition, touch, tactile and motion.
There has been another such way of controlling  a robot that has been quite in trend over the time i.e. Gesture controlled type of robots.

So here, we are going to talk about a hand gesture controlled robot. Some of the key components used here are Ardunio, accelerometer (an electronic sensor that measures the acceleration forces acting on an object, in order to determine the object’s position in space and monitor the object’s movement), gyroscopic sensor( a device that can measure and maintain the orientation and angular velocity of an object).

So what we are going to do here is instead of using a traditional remote with buttons we here use the gestures of a human hand to control the motion  of the robot. 

### So how does one tell the robot what to do without contact?

This happens on a wireless mode where the controller commands the robot by transferring the commands over a  transmitter and the robot receives the same with the assistance of a receiver.


### On what principle does the whole project work?

For better understanding of the principle, let us divide it into 3 components as follows.

1) Acquiring the data from the accelerometer and gyroscopic sensor by the arduino.

2) Wire-less communication between RF transmitter and RF receiver.
Here, the transmitter collects the data and encodes it and transmits the same to the receiver.

3) The final step consists of RF receiver receiving the signals, encoding it and send the appropriate user sent commands to the motor which will then set the robot into motion.

What are some of the building blocks required by one to build this model?

Components for Transmitter Section
* Arduino Nano
* 434MHz RF Transmitter
* HT-12E Encoder IC
* MPU6050 Accelerometer/Gyroscope Sensor
* 750KΩ Resistor

Components for Receiver Section
* L293D Motor Driver IC
* HT-12D Decoder IC
* 434 MHz RF Receiver
* 33KΩ Resistor
* 330Ω Resistor
* LED
* 4 Geared Motors with Wheels
* Robot Chassis

### Where do I see the use of gesture controlled  robots in day to day life?
*  Wireless controlled robots are very useful in many applications like remote surveillance, military etc.
*  Hand gesture controlled robot can be used by physically challenged in wheelchairs.
*  Hand gesture controlled industrial grade robotic arms can be developed. 
*  Entertainment applications – Most videogames today are played either on game consoles, arcade units or PCs, and all require a combination of input devices. Gesture recognition can be used to truly immerse a players in the game world like never before. 
*  Automation systems – In homes, offices, transport vehicles and more, gesture recognition can be incorporated to greatly increase usability and reduce the resources necessary to create primary or secondary input systems like remote controls, car entertainment systems with buttons or similar. 
*  An easier life for the disabled – One of the biggest challenges faced today is providing separate and equally non cumbersome services to the differently abled and handicapped. While there are special provisions around the world, there’s still huge room for improvement to bring all lives on equal footing. Gesture recognition technology can eliminate a lot of manual labor and make life much easier for those who aren’t as fortunate as most of us are.