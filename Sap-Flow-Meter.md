# Sap Flow Meter | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/sap-flow-meter-updates) | [Github](https://github.com/OPEnSLab-OSU/)
Current Project Leads: **Ryan Bohl**, **Jackson Miller**, **Stephen Good**

*Past Project Leads:  **Marshal Horn**, **Joshua Barksdale**, **Vladimir Vesely**

## Overview

Measuring the amount of water consumed by a plant is crucial for targeted irrigation and fruit yield calculations.  A very precise method of determining water intake is sap flow measurement.

At the present time, there are few options for measuring tree sap flow that are both cost effective and easy to construct / deploy.  Davis et al [1] showed that custom made probes can approach the accuracy of commercial probes for a fraction of the cost.  However, the standard method for creating DIY probes involves custom wrapping thermocouples.  Previous iterations of the Sap Flow project found that even with an experienced assembler, 30% of thermocouples would be dysfunctional immediately upon creation.  Once a working probe was inserted, it would be nearly impossible to remove without damage.  Sap Flow intends to change this, and provide a durable and affordable device with comparable accuracy to commercial systems.

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/overview.png)
System Diagram


### Description

The Talking Tree is a sap flow meter that utilizes the Heat Ratio Method (HRM) for measuring the rate that sap is flowing in a tree.  It is designed to be easy to build by anyone with basic soldering skills. Every component used for measuring the sap flow has been assembled and tested successfully. It is our hope that in the future more features such as transmitting data and attaching multiple probes to a single logger become implemented since the hardware has the capability of introducing these features. There is still work to be done in developing the software for logging, transmitting, and displaying data.


### Objectives

* Low cost (less than $150 per module)
* Long battery life (continuous four week operation on single battery charge)
* High accuracy (better than 0.8 R to commercial sap flow meter)


## Outcomes

After several field tests, the team collected data that met our objective. The software used in calculating the sap flow needs some work

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/Figure5_1.png)

## Focus Areas
**Probes**
<details>
<summary>Show More</summary>
Last year a set of 1.5 mm PCB probes was created to allow users to reuse probes.  While they allowed for multiple installations, they would often stick out from smaller tree trunks, increasing the risk of damage from passerbys.  

We experimented with flex PCBs. Using flexible probes allows a single set of probes to be easily reused in trees of multiple sizes without brittle protrusions.  Small steel rods are attached to allow for easy insertion and removal. After much experimentation, we finalized our design for the probe that is inserted into the tree. Below is a document on how to assemble theses:

https://docs.google.com/document/d/1wbhKZ7hJILpoxzh39oMzBVgAY_POKnyIKdOmsA6iYOg/edit#heading=h.d757edivllcs



![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/20191126_165032.jpg)

In the following year, the team designed the housing for the flex probe and Smart probe

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/intree2.jpg)

</details>



**Power**
<details>
<summary>Show More</summary>
To ensure power efficiency, we used a switching topology.  Switching power supplies have efficiencies that can be up to 10% more efficient than linear regulators.  This is of chief importance in maintaining a long operating time without battery change.  We chose the MAX5033 buck converter as our voltage regulator because of its high voltage input range, efficiency, and simple application circuit.  
</details>

**Measurement**
<details>
<summary>Show More</summary>
After phasing out the thermocouple last Spring, Sapflow transitioned to using platinum RTDs (Resistance Temperature Detectors).  We have been experimenting Adafruit RTD amplifier and Texas Instruments INA125 instrumentation amplifier.  The first set of comparisons between a Fluke Industrial Thermometer and the two amplifiers revealed that a simple four-wire method of resistance compensation would not lead to accurate enough readings from the INA125.  PT100 readings are from the Adafruit amplifier.  The INA125 readings were measured using a Feather M0 ADC, and so had to be mathematically converted to temperature readings. Error bars on this graph are 1.0%

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/Adafruit-and-Normalized-INA125-Voltage-Divider.png)

Our second round of testing compared a wheatstone bridge measurement circuit for the INA125 with a Fluke industrial thermometer.  We found that the data showed high amounts of linearity, allowing a simple slope and intercept adjustment to produce the following graphs:

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/Wheatstone-Bridge-vs-Fluke.png)

Even after adjusting the offset, the wheatstone bridge INA125 configuration resulted in better results than the original PT100 data.  Error bars on this graph are 0.5%

![](https://github.com/OPEnSLab-OSU/Orphan-Images/blob/master/Normalized-Adafruit-and-Normalized-INA125-Voltage-Divider(1).png)

Our next round of tests will involve a wider temperature range to more accurately reflect the operating conditions of the system.
</details>

**Data Transmission**
<details>
<summary>Show More</summary>
Once sap flow has been measured, it is transmitted back to the Feather M0 via an I2C line.  Using I2C drivers allows for the connection of multiple long lines to the microcontroller, decreasing the number of microcontrollers that must be purchased.

Once data is at the Feather, it is stored in a CSV file on its SD card.  At the same time, the Feather converts the data into the JSON data format, and transmits it over LoRa.

LoRa is a wireless transmission protocol similar to wifi.  However, it is optimized for lower power, longer range communications.  With direct line of sight between the transmitter and receiver, LoRa systems have been documented to be able to transmit over a 3 Km distance.  Our experiments have shown reliable transmission through orchards up to 650 meters.  With directional antennas this range can be extended.
</details>

## Future

In mid-April we will be simultaneously deploying 6-10 probes at a farm near Oregon State University.  These will gather data for 2 weeks to evaluate the scalability of our system.

In the project's current state, we have ach

## Resource List

*  [Bill of Materials](https://docs.google.com/spreadsheets/d/1jbjz2JIk6myMRL4v5k-S3q_fC6cAR19Av14QS87rkHA/edit?usp=sharing)
- [SdFat](https://github.com/greiman/SdFat "SdFat")
- [OPEnS RTC](https://github.com/OPEnSLab-OSU/OPEnS_RTC "OPEnS_RTC")
- [Low-Power](https://github.com/rocketscream/Low-Power "Low-Power")
- [Protothreads](https://github.com/P4SSER8Y/ProtoThreadsForArduino)
- [DSPlite](https://github.com/kamocat/DSPlite)
- [RadioHead](https://github.com/adafruit/RadioHead)
- [ArduinoJSON](https://github.com/bblanchon/ArduinoJson)
- [FeatherFault](https://github.com/OPEnSLab-OSU/FeatherFault)
- [ASF core](https://github.com/adafruit/Adafruit_ASFcore.git) commit f6ffa8b
- [Plog](https://github.com/OPEnSLab-OSU/plog)

### Tutorials

*  [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)
*  [Surface-mount soldering](https://www.sparkfun.com/tutorials/59)

## Project Summary Video
https://www.youtube.com/watch?v=Hv_XhXh8ykQ
## Keywords

## Refrences

[1]   *T. Davis et al. “Sap Flow Sensors: Construction, Quality Control and Comparison,“ Sensors (Basel). vol. 12, no. 1, p 954-971, Jan. 2012. [Accessed November 24, 2019]*
[2]     Burgess, Stephen S. O., Mark A. Adams, Neil C. Turner, Craig R. Beverly, Chin K. Ong, Ahmed A. H. Khan, and Tim M. Bleby. "An Improved Heat Pulse Method to Measure Low and Reverse Rates of Sap Flow in Woody Plants †." Tree Physiology 21.9 (2001): 589-98. Web.
