# Evaporometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) | [Github](https://github.com/OPEnSLab-OSU/Evaporometer)

**Mechanical:** Dylan Nguyen, Zahra Vania

**Electrical:** Robert F. Runkle

**Ecological:** Jonah Tebbe

**Past Team Members:** Gurpreet Singh, Colin Hale-Brown, Emily Pannell, Evan Hockert, Marat Muzaffarov


# Overview  
<img align="right" img width="545" height="746" alt="{BC546AF8-2B9B-4252-B89D-7A2B7C59D8EB}" src="https://github.com/user-attachments/assets/448500b4-5ced-4101-b11b-cfaed1d37503" alt="Testing outside Hovland Hall (OSU Corvallis Campus) to validate solar charging" />

**The Evaporometer: a rain gauge that is** 
* **Affordable (<$1000 with labor)**
* **Open-sourced**
* **Fully automated**
* **Maintenance free**



Rain gauges are centuries old tools, with relatively few changes offered in the past 50 years, despite problems seen in most gauges during period of high rainfall, and high maintenance effort needed to keep them functional. Yet, the data is invaluable to the researchers who study weather patterns and measuring precipitation accurately is an important way:  
 
* _To help farmers grow crops and sustain extremer weather events_
 
* _To monitor droughts in areas reliant on agriculture_
 
* _To prepare for weather-related natural disasters_
     
At the OPEnS lab, we developed a modern low-cost, open-source load cell based rain gauge system called the Evaporometer for collecting rainfall and evaporation data. There are no moving parts and the Evaporometer is designed to operate with minimal maintenance. As a rain gauge, it will collect the water falling on it and record the change in mass of water collected over time. To measure evaporation, it will record water leaving as the change in mass decreases over time until dry in the similar way as Atmometer (E-T Gauge) measures the Evapotranspiration. [Atmometer(E-T Gauge)](http://cocorahs.blogspot.com/2018/05/evapotranspiration-and-water-balance.html)  


### Specifications  
**Load Cell:** 0-2 Kg ± 0.03% (resolution: 0.001g)      
**Temperature Sensor:** -40°C - 125°C ± 0.2°C (resolution: 0.001°C)  
**Battery Life**: 2 months at 5-minutes intervals (1 year with solar)  
**Operating Temperature**: -0.1°C to 60°C  
**Allowable Environment Temperature**: -40°C to 60°C   
 
_The Evaporometer resolves 0.1 mm of rainfall with stores water sufficient to supply 100 mm of evaporation._  
_Using the siphon, we can measure unlimited depth with less than 5% error measuring rainfall rates to 40 mm/hr._ 

# Mechanical Components
<img align = "right" img width="603" height="425" alt="{75687161-37D0-497F-8512-9A1AFF6019A3}" src="https://github.com/user-attachments/assets/b31b5993-253a-4709-ad8b-afc991a13056" />

The Evaporometer's mechanical hardware includes:
* SLA or FDM printed rain collection container with siphon
* Fiberglass rope "wick" that is placed within the rain collection container
* Wind screen assembly to mount and shield components from outside environment
* Steel electronics box for housing circuitry
* Custom adjustable mount system for adaptable mounting solutions

The top container collects rain water, and the weight of that container is monitored by the load cell, which records the weight data over time. The siphon and wick help maintain the accuracy of the system by preventing overflows and debris collection respectively. The top container is mounted onto the load cell with is itself mounted to the electronics box. The whole system is deployed using an adjustable bracket mounting system that connects the electronics box to a variety of mounting solutions

  
### Temperature Dampening (Under development)
As of Fall 2026, we are investigating modifications to the current mechanical design of the Evaporometer to dampen the effects of sun heating that may introduce temperature gradients into the load cell material, causing weight measurement inaccuracies. Modifications include:
* Redesigning lower mounting ring to eliminate convective and radiative heat transfer using "foam"-like infill structures
* Placing aluminum tape on surfaces to eliminate radiative heat transfer
* Using spacers and thread sealing material to eliminate conductive heat transfer between steel case, mounting hardware, and load cell


# Electronics

## Electronics Overview:
The Evaporometer circuit consists of a 2 kg load cell, ADS1232 24-bit analog to digital converter, Feather MO microcontroller, Hypnos board for logging data to SD and sleep function, solar panel, 5V solar manager, and the battery to power the circuit. The load cell measures the weight of the rain collection container at 5 minute interval to measure rainfall and evaporation, and store the data into SD.

<p align="center">
<img width = "700" src = "https://github.com/user-attachments/assets/763b71b1-6600-47e7-8acf-8a7fd3f21cbe">
<p align="center">
Photo: ADC, Loadcell, and Voltage Regulation

<p align="center">
<img width = "700" src = "https://github.com/user-attachments/assets/9b6be6b5-0b0f-4c0b-8e90-def524d56e20">
<p align="center">
Photo: Solar Charger and Power Managment

## Power Consumption
Power consumption of one measurment cycle is as follows: <br />
20mA for 10 seconds (measurement preiod) <br />
6mA  for 20 seconds + (sleep period, configurable) <br />

## SDI-12 Functionality
Evaporometer has the option to interface with dataloggers using SDI-12.

Software implementation [here](https://github.com/OPEnSLab-OSU/Evaporometer/blob/master/field_code/sdi12slave.ino)

Using this feature requires a logic level shifter from 5v (SDI-12) to 3.3v (Feather GPIO).
Also, using this feature allows for Evaporometer to be powered via the 12v line from the SDI-12 bus (not shown in image). We used a TRACO TSR1-2450 DC-DC Converter Switching Regulator to drop from 12v to 5v

<p align="center">
<img width = "700" src = "https://github.com/user-attachments/assets/d4e8d1b2-5338-4209-a1ce-9947dc1e1b55">
<p align="center">
Photo: SDI-12 Interface

<p align="center">
<img width = "500" src = "https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/assets/118778784/88ebd997-737f-4022-b018-acbcedf215bc">
<p align="center">
Photo: Evaporometer connected to SDI-12 bus from Stevens Water Steelhead Datalogger


# Field Test Measurements  
**_The Evaporometer circuit measures the weight increases due to rainfall and weight loss due to evaporation with respect to time as shown in figure below:_**  

<p align="center">
<img width="600" alt="Screenshot 2025-02-21 at 2 51 36 PM" src="https://github.com/user-attachments/assets/326690bf-3e22-4836-97da-386e52dbfceb" />

Photo: Recorded weight from August to September 2023

Looking at the graph, there are clear rises and falls due to rainfall and evaporation respectively, but when gathering specific values, the noise in the data causes inaccurate values. To try and reduce the noise, we started with BoxCar Mean Filtering.

**_The weight vs time plot after using the BoxCar Mean Filtering method to reduce the noise:_**

<p align="center">
<img width="600" alt="Screenshot 2025-02-21 at 3 02 49 PM" src="https://github.com/user-attachments/assets/326e7737-9168-4746-a5d3-57f042e3fe2f" />

Photo: Recorded weight from August, with varying windows for the BoxCar Mean Filtering

By using the BoxCar Method, the noise was indeed reduced, but we still observed slow up and down movements. Additionally, the window size required to reduce noise to the desired level was 1 hour or larger, but this would cause a significant amount of data to be lost, removing the clarity that we want from the Evaporometer. Due to this, we switched to a Median Filtering Method.

**_The weight vs time plot after using Median Filtering method to reduce the noise:_**

<p align="center">
<img width="600" alt="Screenshot 2025-02-21 at 3 21 08 PM" src="https://github.com/user-attachments/assets/006b5e9f-8e32-450d-b0f4-8b0ae942d028" />

Photo: Recorded weight from August, with varying windows for the Median Filtering

Once again we saw reductions in noise, but we still had the same issues as before. Increasing the size of the window would have helped stabilize the measurements, but once again we would face issues with data being lost in the process. Instead, we decided to tackle the noise directly and try to understand where it was coming from. The first idea was wind.

**_The weight vs time, as well as wind speed measurements for that time period:_**

<p align="center">
<img width="971" alt="Screenshot 2025-05-08 at 1 22 22 PM" src="https://github.com/user-attachments/assets/3c31ec3d-ed92-49ec-8ce3-34e09b796703" />

Photo: Recorded weight from March 2023 plotted with average wind speeds for that day.

After plotting the March data with average daily wind speeds, we found that days with a higher average wind speed had more varied and noisy data, as opposed to days with lower wind speeds. We saw a clear correlation and we made the conclusion that the wind was causing the bucket to shake, affecting our measurements. This discovery lead us to pursue a wind screen around the Evaporometer, to try and reduce the noise.

Although this was an important discovery, we found that our data was still noisy on days without very low wind speeds, albeit less so. Thus, we decided to continue finding filtering methods, with the next filtering method being a Gaussian filter and also try and identify another source of noise, temperature.

**_Gaussian Distribution of the Weight Change in August 2023_**
<p align="center">
<img width="1388" alt="Screenshot 2025-05-08 at 1 29 37 PM" src="https://github.com/user-attachments/assets/8476a2eb-956c-4fa4-8068-5aea4debf8f9" />
Photo: Recorded weight change from August 2023 plotted as a Gaussian distribution.

By plotting our 5-minute interval weight change data as a Gaussian distribution, we discovered that it looked very Gaussian, with a mean very close to zero. This meant that we could assume the noise and the rain data followed a Gaussian distribution and see if a Gaussian filter would help correct the noise.

**_Temperature vs Weight of data from August 2023_**
<p align="center">
<img width="1025" alt="Screenshot 2025-05-08 at 1 32 02 PM" src="https://github.com/user-attachments/assets/59fe4593-92ed-4b63-8e8a-1dc7b16893a0" />
Photo: Plot of Temperature vs Weight Change for the month of August 2023.

We also wanted to see what the correlation between temperature and weight change was and we found a linear correlation between the two. This correlation was the highest when we moved the temperature 2 hours into the future, meaning temperature changes took around 2 hours to be reflected in the measurements by the weight sensor. However, since this was a fairly noisy correlation, we also wanted to test for hysteresis before moving on to a Gaussian filter.

**_Temperature vs Weight of data from August 2023, separated by Hysteresis_**
<p align="center">
<img width="1105" alt="Screenshot 2025-05-08 at 1 53 21 PM" src="https://github.com/user-attachments/assets/0e1ebe01-6d05-4524-bbdd-29c19d6b0250" />
Photo: Plot of Rising Temperature vs Weight for the month of August 2023.

<p align="center">
<img width="1097" alt="Screenshot 2025-05-08 at 1 53 44 PM" src="https://github.com/user-attachments/assets/75f1b910-7fff-4c86-9879-f06bfe64d5d1" />
Photo: Plot of Falling Temperature vs Weight for the month of August 2023.

By plotting the Temperature vs Weight Change with respect to hysteresis, we found two different linear correlation coefficients, however the noise persisted. One theory that we eventually developed was that this noise and the 2 hour delay was due to the thermistor being outside of the bucket, rather than right next to the weight sensor, which proved to be correct after testing by the team. However, in the meantime, we left temperature correction behind to focus on Gaussian filtering.


## Additional Logistics
* [Bill of Materials](https://docs.google.com/spreadsheets/d/19_fJDW9HlXVOEB7YLZIYtZMJA3-BmyiwupGCAbYYmNw/edit?usp=sharing)
* [Inventory](https://docs.google.com/spreadsheets/d/13UaVAxAzUVofU0yFY2elcnkAOTXqbVNPmXb-fJ5tTPQ/edit?usp=sharing)
* [Assembly Procedures](https://docs.google.com/document/d/1b-NUio4DPTh6vAcuhFtXmyc49hPJaClDLR72GjjJyik/edit?tab=t.0#heading=h.tdekozljrf9b)
* [Manufacturing Procedures](https://docs.google.com/document/d/1czgYGhZ4Laj7NdhphREC500YTv00-7q5TMoIhHQWRbk/edit?usp=sharing)

# Future
Our current goal is to validate the noise-reducing ability of the windscreen. We are also reviewing current designs for areas of potential improvement or optimization. 
