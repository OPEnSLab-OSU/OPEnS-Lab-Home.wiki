# RainSavor | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RainSavor-Updates)
Project Leads: Cameron Clonch and Cameron Whitlow

## Overview
Working with Dr. Catalina Segura and the OSU Department of Forestry, a rainwater collection system is being developed to test the electrical conductivity of rainwater during storms in Oregon.

### Description 
Using a cup and siphon design, 5mL of rain water will be collected and then released every 1mm of rainfall (about once every 15 minutes), with electrical conductivity measurements taken of the rain prior to the water's release. The data will be used to evaluate how conductive storm water is, indicating a presence of various minerals from the ocean and/or other nearby relevant geological sites.

### Specifications

| Specification  | Metric | Value| 
| ------------- | ------------- | ------------- |
| Battery life	| Months  | 2 |
| Reads electrical conductivity of water  | µs/cm  | 0-100 |
| Records data at specified rainfall increments/intervals | mm | 0.1 - 1 |
| Holds rainwater and then disposes | mL | 5 |
| Logs Data to SD | time | date/hour |
| Serviceable for battery changing and clogging |		
| SD and USB are easily accessible |		
| Removable for winter time |		

### Mechanical Design
The system of the cup and siphon relies on gravity and potential energy to "push" the water out. Fluid behavior retains pressure throughout the entire volume. Once the maximum fluid height is reached, which is when the height of the fluid in the container and the maximum siphon height match, the fluid is able to flow downward, to a lower pressure (like water flowing down a mountain). The siphon now behaves like a vacuum since there is nothing to break the flow of the fluid until air is able to enter. However, air can't enter the siphon until all of the fluid has been removed and the base of the siphon is exposed. 
![image](https://user-images.githubusercontent.com/63613841/87632908-306aa400-c6ef-11ea-8a86-66b931c7a3ef.png)

### 3D Printed Reservoir and Siphon
The current design employs the Form 2 printer with SLA resin to create a see-through mechanism that enables the user to observe water passing through the system. The siphon drains at increments of approximately 5mL of water collection. Water is collected by way of funnel, then stored in a small reservoir, where the electrical conductivity is able to be measured; the water simultaneously fills a small siphon connected to the reservoir. The siphon also houses the interrupt probes, which trigger electrical conductivity readings just before a draining event occurs.

![5mL Ramp Woo Low Flow v8](https://user-images.githubusercontent.com/63613841/104225475-48e81c80-53fb-11eb-861f-d69a3ce509d5.jpg)

### Housing
The funnel/reservoir/siphon trio will be contained in a frame similar to the Davis Instruments Rain Gauge and will include a mechanism for keeping debris out of the system. This aspect of the technology is currently being designed. All electronics will be kept inside a Pelican box, which is a weatherproof storage system that will protect everything from getting damaged. The mechanical and electrical design will be connected by way of CAT5 cables between the funnel setup (outside the Pelican) and electronics (inside the Pelican). 
![RainFunnel v3](https://user-images.githubusercontent.com/63613841/100192151-3dba4b00-2ea6-11eb-8107-b33e72502b24.png)

### Electrical Design
The goal of the electrical system is to measure electrical conductivity and temperature of the water and store the electrical conductivity onto an SD card for future analysis. This is done using an EC (electrical conductivity) circuit utilizing an oscillator to exercise an AC current between two probes placed in the analyzed water which will output an analog voltage related to the electrical conductivity. After measurement this analog voltage is fed to a 16 bit ADC which communicates the information to the Feather micro-controller over an I2C bus. The micro-controller then uses this data and information from an on board temperature sensor to calculate the EC of the water and log that information, time, and date to the SD card. The current goal is to measure electrical conductivity at every 10-15 mm of rainfall and be able to run the system for 2 months on a single battery charge. 

### Prototype PCB and Schematic
The timeline of the project is in late prototyping stage, getting closer to having a system resembling a full project for field deployment. The PCB created for this project is in its first iteration and will be utilized for a few groups in the OPEnS lab. The PCB is designed to integrate with the Feather M0 and OPEnS Hypnos board. For seamless integration it is meant to be included in the Feather-Hypnos stack as another extension at the base with connectors for sensors leading off of the PCB. 
The PCB hosts a number of ICs vital for system performance in addition to the EC sensor circuitry. Rather than utilizing an ADS1115 in breakout board form the PCB hosts the chip onboard. It also has a number of ICs for correct EC operation including a voltage regulator and an I2c controlled variable resistor. 
There are a number of connector points on the PCB for sensor and general jump offs. In the current version of the board there are 3 sets of 2 pin, 2mm pitch JST connectors for an I2C bus, EC sensor probes, and interrupt probes. There's also a three male header breakout for a analog pinout with ground and vcc for testing purposes. The next version of the board will expand this to include an analog pinout with a JST header and include a paired ground and vcc with the I2C channels. The next version of the board will also have an increased size to allow for easier assembly and more natural placements of components.

### EC Sensor
The EC sensor is the primary focus of the electrical system in RainSavor. There are two ways we have looked at measuring the electrical conductivity of water, either a 2 probe system or a 4 probe system. For this project we are utilizing a 2 probe setup but there may be room in the future to expand to a 4 probe which has an added benefit of taking environmental impacts like long term erosion into account. In our current system one of the probes will be grounded while the other will carry a sinusoidal signal that will oscillate from -3.3 to 3.3 volts across the water. This signal is fed back through a resistor network and propagates through the rest of EC circuit. This resulting signal is fed through cascading op amps to apply gains, introduce a DC bias, and smooth the signal alongside a low pass filter to create a steady state output voltage relative to the resistance of the water. 

### Water Probing and Interrupts
The RainSavor system requires two separate conductive probe pairs to be in contact with the water in the siphon. One of the pairs, as explained above, is to measure the EC value of the water. The other pair is to generate an interrupt signal to wake up the microcontroller to make the needed measurements. Utilizing interrupts in this manner will increase battery life greatly. This interrupt is placed in the siphon so that when a overflow/drain event happens water will connect the two probes causing a current to flow between them, pulling down the pulled up interrupt pin. 
 
### Objectives
* Capture and release equal volumes of rain water repeatedly
* Measure electrical conductivity of storm water

## Outcomes
Siphon Size Tests:
After testing various siphon sizes, aiming to achieve the smallest amount of water collection while maintaining accurate results, a water collection volume minimum of approximately 2mL has been determined.

## Future
In the coming weeks, RainSavor aims to integrate mechanical and electrical design to conduct prototype tests during rain events in Corvallis, Oregon. The project is also looking to improve methods for removing debris and keeping the siphon mechanism clear of any potential blockage sources.

## Resource List

### Tutorial List
[How a Siphon Works](https://www.youtube.com/watch?v=xmZNUqcSI94)

[Self-Starting Siphons](https://www.youtube.com/watch?v=4SEv_GxAo70&feature=youtu.be)

## Keywords
Siphon, Rainwater, EC Measurements

## References