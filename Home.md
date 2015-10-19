# Project 1 - Team 5
## Sensing, Actuation, and Data Visualization
### Members and Responsibilities
* Henry Xiangdong Yu
* Udaya Bhaskar Kothapalli
* Seungwon Yoon
* Austin Taghavi


## Hardware
**NUC:** Initially, the NUC came with the no internal hardware issue. Under the help of Dr. Huff, I opened the box and reinsert the hard drive. Couple software accessories were installed in the NUC, including C-Make, Qt Creator, and Bluetooth Man.  
**Regulator**: One regulator split 5V output from the power supply and control the speed of motor by the concept of PWM. But we have issue with the 3.3V regulator. When we connect it to the power supply, it would have short trouble, which we haven't solved yet.  
**IR sensor:** We set up the valid detection value are from ?? to ??.  
**Bluetooth:** We used an alternative app, called Bluetooth Man (Bluetooth Management) to receive the signal data from the Teensy Board.  
**Solenoid valve (Relay):**  We used to plan to give a char/string/int type value, reading in 0/1, to control the on/off of the valve. However, because of the technical problem, we only can read out some messy code feedback from the NUC. We have to change our original plan.  
**Teensy 3.1:** the Teensy corresponding file can be found at: [TEENSY CODE](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/ATaghavi/Project1/TeensyCode/TeensyCode.ino).  

## Interfaces and Networking
The calibration of pump (voltage/PWM V.S. Flow Rate (L/h)) is as follow:  
y=441.81098901099+3.5575091575092x  
[Pump Calibration](http://tinypic.com/r/s2dsvc/8)  

## Data Visualization
