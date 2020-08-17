# RainSavor | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RainSavor-Updates)
Project Leads: Cameron Clonch, Nathan Stageberg, and Cameron Whitlow

## Overview
Working with Dr. Catalina Segura and the OSU Department of Forestry, a rainwater collection system is being developed to test the electrical conductivity of rainwater during storms in Oregon.

### Description 
Using a cup and siphon design, rain water will be collected and then released every 5 - 20mm, with electrical conductivity measurements taken of the rain prior to the water's release. The data will be used to evaluate how conductive storm water is, indicating a presence of various minerals from the ocean and/or other nearby relevant geological sites.

### Mechanical Design
The system of the cup and siphon relies on gravity and potential energy to "push" the water out. Fluid behavior retains pressure throughout the entire volume. Once the maximum fluid height is reached, which is when the height of the fluid in the container and the maximum siphon height match, the fluid is able to flow downward, to a lower pressure (like water flowing down a mountain). The siphon now behaves like a vacuum since there is nothing to break the flow of the fluid until air is able to enter. However, air can't enter the siphon until all of the fluid has been removed and the base of the siphon is exposed. 
![image](https://user-images.githubusercontent.com/63613841/87632908-306aa400-c6ef-11ea-8a86-66b931c7a3ef.png)

### Electrical Design
The goal of the electrical system is to measure electrical conductivity and temperature of the water and store the electrical conductivity onto an SD card for future analysis. This is done using an EC (electrical conductivity) circuit utilizing an oscillator to exercise an AC current between two probes placed in the analyzed water which will output an analog voltage related to the electrical conductivity. After measurement this analog voltage is fed to a 16 bit ADC which communicates the information to the Feather micro-controller over an I2C bus. The micro-controller then uses this data and information from an on board temperature sensor to calculate the EC of the water and log that information, time, and date to the SD card. The current goal is to measure electrical conductivity at every 10-15 mm of rainfall and be able to run the system for 2 months on a single battery charge. 
 
### Objectives
* Capture and release equal volumes of rain water repeatedly
* Measure electrical conductivity of storm water

## Outcomes

## Future

## Resource List

### Tutorial List
[How a Siphon Works](https://www.youtube.com/watch?v=xmZNUqcSI94)

[Self-Starting Siphons](https://www.youtube.com/watch?v=4SEv_GxAo70&feature=youtu.be)

## Keywords
Siphon

## References