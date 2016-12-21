**Welcome to the ARP_Odyssey_VCO wiki!**

***

**To get the best v/oct tracking and thermal stability I recommend the following things: **

- use metal film resistors with 1% tolerance or less
- if possible replace T4 and T5 by a single package NPN/PNP transistor like the BC847BPN.
If you can’t find one of them try to get a matched pair of 2N3906/2N3904
- if possible get the correct TEMPCO resistor (1.87k 3400ppm) for R39
- try to make a thermal connection between T4, T5 and R39 (see image, red) to minimize temperature drift 
- I’ve added D1 and D2 as a reverse voltage protection (see image, blue). There will be a small voltage drop across the diodes which might influence the tracking behavior. You can replace the diodes by wires if you like but be careful not to burn your VCO by connecting its power in reverse!

![]( https://github.com/PhilicityK/ARP_Odyssey_VCO/blob/master/images/ARP%20Odyssey%20VCO%201.3%20-%20Information.png)


***

**General information:**

- I’ve replace the transistors with new ones which should be easily obtainable. However, you can experiment with different ones you like or stick with the original transistors. Keep in mind that they might have a different pinout. Check it before soldering them in. Here is an overview of the transistors that I’ve used.
![](https://github.com/PhilicityK/ARP_Odyssey_VCO/blob/master/images/Transistor-Pinout.png)

- Instead of soldering R39, T4 and T5 directly to the board you can solder in an 8-pin ic socket. This gives you the ability to experiment with different transistor pairings and thermal resistors and their behavior on v/oct tracking.

- connect the jacks to the board as shown [here](https://github.com/PhilicityK/ARP_Odyssey_VCO/blob/master/schematic/ARP%20Odyssey%20VCO%20-%20Jacks.pdf)

***

**Calibrating the VCO:**

- R6 is used for pwm tuning
- R19 is used for frequency tuning
- R22 is used for scale tuning

more to come ...

***
