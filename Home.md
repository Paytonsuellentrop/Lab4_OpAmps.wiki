# Lab 4 Op Amps 

# By: Payton Suellentrop, Kennedy Krieg, and Courtney Conklin 

# Summary
The purpose of this lab was to learn how to use op amps. We used these op amps to construct basic amplifier and signal conditioning circuits. We also discovered the limitations of these devices. 

# Materials
* op amp
* resistors 
* breadboard 
* capacitors
* DC power supply 
* computer with excel

# Assembly Procedure 
1. Construct the unity gain inverting op amp shown below. Collect Vo vs. Vi data for 8 various points as you swing the output from 0V through the saturation point. 
<img width="276" alt="screen shot 2019-02-18 at 8 29 15 pm" src="https://user-images.githubusercontent.com/46691831/52984134-2c343d00-33bc-11e9-8cf1-8f05f954d68a.png">

2. Construct the moderate gain inverting op amp circuit shown below. Collect Vo vs. Vi points. 
<img width="275" alt="screen shot 2019-02-18 at 8 35 52 pm" src="https://user-images.githubusercontent.com/46691831/52984303-d57b3300-33bc-11e9-8d29-02c1ea91a492.png">

3. Construct the high gain inverting op amp circuit shown below. Collect Vo vs. Vi points. 
<img width="248" alt="screen shot 2019-02-18 at 8 36 47 pm" src="https://user-images.githubusercontent.com/46691831/52984326-f2b00180-33bc-11e9-8da5-7786b9777216.png">

4. Construct a voltage follower. Connect the FG to the input and find out what the frequency limit is for the 470 op amp. 

5. Construct an integrating op amp using a 0.1 uF capacitor and a 4.7 kOhm resistor. Observe and sketch the input and output waves for a 100 Hz sine, square, and triangle waves. 

6. Repeat step 5 on a differentiating op amp configuration.

# Test Procedure 
1. Measure the theoretical values of the resistors in circuit 1 with the Digital Multimeter, DMM.
2. Measure 8 different data points for Vo and Vi for circuit 1 with the DMM by turning the potentiometer. 
3. Measure the theoretical values of all the resistors in circuit 2 with the DMM. 
4. Measure 8 different data points for Vo and Vi for circuit 2 with the DMM by turning the potentiometer. 
5. Measure the theoretical values for the resistors in circuit 3 with the DMM. 
6. Measure 8 different data points for Vo and Vi for circuit 3 with the DMM by rotating the potentiometer 8 different times. 

# Results 

Part 1

![](http://i350.photobucket.com/albums/q405/kkr244/lab%204%20part%201%20graph_zpslnc3graz.jpg)


Part 2

![](http://i350.photobucket.com/albums/q405/kkr244/lab%204%20part%202_zps5lcacnm8.jpg)

Part 3

A few data points were collected, but it was decided not to gather the rest because the instructions on how to collect the data from the running circuit were wrong. 

This explanation pertains to parts 1, 2, and 3. 
 

# Discussion 
It is hard to compare the performance of each amplifier circuit to the expected theoretical performance because our data for each part was completely wrong. The incorrectness of our data and issues we had within the lab were discussed and noted by the TA. With that being said, the performance of each amplifier did not occur as it should. The part 2 data was the most accurate out of all of the data and for that the expected theoretical performance was similar to the performance of the amplifier. 
The limits of the op amp circuits would be controlled by the maximum and minimum values of the resistors in the circuit with respect to the maximum closed loop gain. It was also observed that the maximum gain had a limit of different value as we changed from unity gain to moderate gain and then to high gain.
When examining the voltage follower that was set up by the TA, the frequency limit for the LM741 op amp is 20,000Hz. The op amps were not symmetric as in the positive voltage performance was not equal to the negative voltage performance. In fact, the output could not keep up with the input values. 
For the integrating operational amplifier and the differentiating operational amplifier, we were able to see the setup through the TA's setup in lab. The two different amplifiers did perform the expected mathematical operations as we figured that they would based on the names. For the differentiating amplifier, taking the derivative for the input produced the output. The opposite case was seen with the integrating op amp where when integration was performed on the output, the result was the input. Based on previous knowledge from calculus, integration and differentiation are opposite functions of one another and this idea was seen in a practical setting for these specific circuits with the two different amplifiers. 