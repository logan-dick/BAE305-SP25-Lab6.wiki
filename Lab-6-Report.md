# Lab 6: Moving with Purpose: Sensing and Mobility
By: Lindsay Hall and Logan Dick

## Introduction
This lab focused on using an ultrasonic sensor and motor driver to control the movement of a small robot. The goal was to measure the distance to an object and use that information to prevent collisions. First, the ultrasonic sensor was connected to the RedBoard and programmed to read and send distance measurements through serial communication. Then the motors and motor driver were connected and tested so the robot could move at different speeds and directions. Finally, the distance sensing code was combined with the motor control program, so the motors would stop when an object was detected within 10 cm.

## Methods/Tests
**Test Equipment:**
- RedBoard
- Ultrasonic Sensor
- Two motors
- Motor Driver
- Arduino IDE
- Ruler

**Part 1:**
To begin, we hooked up the circuit as shown in the given Lab 6 Manual. Then after connecting it to the computer, we copied and pasted the code for the ultrasonic sensor testing from the link provided into a new sketch on Arduino IDE (as shown in Figure 1). We opened the Serial Monitor from the Tools tab, then observed the change in distance values when objects were close to or far away from the ultrasonic sensor. We then used a calculator as a physical barrier that would be read by the sensor. We then lined up a ruler with the sensor and tested how accurately the readings would be when we moved the calculator a millimeter towards or away from the sensor.

**Part 2:**
We then moved the ultrasonic sensor to be hooked up at pins 6 and 7. Then we hooked up the motors and motor driver as shown in the given Lab 6 Manual. We then copied and pasted the provided code for the motors into a new sketch in Arduino IDE (as shown in Figures 2, 3, and 4). We then altered the code to fit our system and be able to move the motors in a forward, backward, left, or right direction at a specific speed we chose as entered into the Serial Monitor. We then made final alterations by integrating the ultrasonic sensor code into the code for the motors. Finally, we wrote our report on Word, used ChatGPT to convert it into GitHub code format, then pasted it onto a GitHub page.


<img alt="GivenUltrasonicSensorCodeLab6DC" src="https://github.com/user-attachments/assets/23ace0dc-746d-4889-b8e4-8fe30ff5388f" />

*Figure 1. Given Ultrasonic Sensor Code*



<img alt="GivenvoidsetupforMotorsLab6DC" src="https://github.com/user-attachments/assets/9ef8d1a4-a3e1-47b2-af81-d7e01fa0a1c0" />

*Figure 2. Given Setup Code for the Two Motor System*



<img alt="GivenvoidloopMotorsLab6DC" src="https://github.com/user-attachments/assets/419f442a-a5ec-427b-94dd-a1ea2a721de4" />

*Figure 3. Given Loop Code for the Two Motor System*



<img alt="GivenvoidLeftandRightMotorsLab6DC" src="https://github.com/user-attachments/assets/82af9dab-0add-4cd9-8af7-0e12a26cc310" />

*Figure 4. Given Right and Left Motor Code for the Two Motor System*


## Results

<img alt="AlteredSetupforLeftRightMotorLab6DC" src="https://github.com/user-attachments/assets/9b50769b-ddaf-4e7d-bcf7-d6bb270ba90c" />

*Figure 5. Altered Setup Code for the Two Motor System*


The only alterations to the setup were changing the pins from 9 and 10 to 6 and 7, respectively, and adding “float duration, distance” which stores the duration and distance values.



<img alt="AlteredLoopforLeftRightMotorLab6DC" src="https://github.com/user-attachments/assets/c37dfb06-29ab-4d56-9999-169852fb1976" />

*Figure 6. Altered Loop Code for the Two Motor System*


In the loop, we adjusted the first “if” system to be contingent on if the distance in front of the ultrasonic sensor was greater than or less than 10. We also needed to have a flexible speed value, so we made a variable called “speedValue” and set it equal to “speed.toInt()” to have the number we enter in the serial monitor to be the speed of the motors. We placed this “speedValue” variable in place of the standard speed numbers included in the given code. We then placed negative signs in front of some of the “speedValue” variables. This altered the direction that each motor spins, so that if the motors were controlling a vehicle, that vehicle would go in the specified direction we want it to.

The right and left motor code for the two motor system was not altered, so it was the exact same as shown in Figure 4. The code from Figure 1. was integrated into the entire code for the two motor system. Each void section from the ultrasonic sensor testing code was put into the same respective void section in the two motor system code. This allowed the code to stop the system when any object was detected within 10 cm of the ultrasonic sensor.

To use the code above, we had to construct the following circuit.


![Lab6Circuit](https://github.com/user-attachments/assets/6fb6c50e-9eea-4d5d-bf3d-af5b26a76fca)

*Figure 7. Circuit with Ultrasonic Sensor and Two Motor System*


The circuit functioned correctly by stopping the motors when an object was within 10 cm of the ultrasonic sensor within a reasonable tolerance and the motors responded correctly to the directional commands.

## Discussion
**Q: What is the resolution of this sensing system?**  
**A:** The ultrasonic sensor was tested using a ruler to evaluate the precision of the sensor. During testing, the measured distance was typically about 5mm different from the actual distance. The result was consistent when using different objects such as paper, a phone, and a pencil, although the error ranged from approximately 3-10mm. When the object was moved by only 1mm, the sensor did not detect a change in distance. This indicates that the effective resolution of the system is several millimeters rather than a single millimeter.

**Q: What is the minimum speed number for the motors to move forward?**  
**A:** During motor testing, the minimum speed values required for the motors to move forward were determined by trial and error. The right motor began moving at a speed value of 30, while the left motor required a value of 50. This difference shows that the left motor was weaker, possibly due to it producing less torque or experiencing more resistance than the right motor. These results show that individual motors may behave differently and may require different control inputs for consistent movement.

## Conclusion
Through this lab, we learned how to use circuits and code in combination with an ultrasonic sensor to setup the motion for a small robot car system. By doing the code for the directions and speed of the motors, we gained valuable knowledge on real world applications of code. By testing the motors and adjusting the code rigorously, we learned how to test and troubleshoot a system. We are now aware of and able to use ultrasonic sensors and motors in our circuits, which will be useful for future applications like our projects and careers.

## References
OpenAI. (2026). ChatGPT (GPT-5.3) [Large language model]. 
Used to assist with transcription and formatting of code for GitHub.
https://chat.openai.com/

BAE 305. (2026). Lab 6 – Moving with Purpose: Sensing and Mobility for Basic Robot Applications. 
Department of Biosystems and Agricultural Engineering.