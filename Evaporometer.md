# Evaporometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) | [Github](https://github.com/OPEnSLab-OSU/Evaporometer)

**Electrical**: Gurpreet Singh\
**Mechanical**: Emily Pannell
# Overview  
**The Evaporometer: a rain gauge that is** 
* **Affordable (<$500 with labor)**
* **Open-sourced**
* **Fully automated**
* **Maintenance free**

Rain gauges are centuries old tools, with relatively few changes offered in the past 50 years, despite problems seen in most gauges during period of high rainfall, and high maintenance effort needed to keep them functional. Yet, the data is invaluable to the researchers who study weather patterns and measuring precipitation accurately is an important way:  
 
* _To help farmers grow crops and sustain extremer weather events_
 
* _To monitor droughts in areas reliant on agriculture_
 
* _To prepare for weather-related natural disasters_
     
At the OPEnS lab, we developed a modern low-cost, open-source load cell based rain gauge system called the Evaporometer for collecting rainfall and evaporation data. There are no moving parts and the Evaporometer is designed to operate with minimal maintenance. As a rain gauge, it will collect the water falling on it and record the change in mass of water collected over time. To measure evaporation, it will record water leaving as the change in mass decreases over time until dry in the similar way as Atmometer (E-T Gauge) measures the Evapotranspiration. [Atmometer(E-T Gauge)](http://cocorahs.blogspot.com/2018/05/evapotranspiration-and-water-balance.html)  
  


<p align = "center">
<img width = "650" src = "https://github.com/garysekhon09/Images/blob/main/Evaporometer-1.jpg">   
<p align = "center">Photo: Evaporometer installed at Hyslop Farms for field testing  

   
    
## Description  
### Specifications  
**Load Cell:** 0-2 Kg ± 0.03% (resolution: 0.001g)      
**Temperature Sensor:** -40°C - 125°C ± 0.2°C (resolution: 0.001°C)  
**Battery Life**: 2 months at 5-minutes intervals (1 year with solar)  
**Operating Temperature**: -0.1°C to 60°C  
**Allowable Environment Temperature**: -40°C to 60°C   
 
_The evaporometer resolves 0.1 mm of rainfall with stores water sufficient to supply 100 mm of evaporation._  
_Using the siphon, we can measure unlimited depth with less than 5% error measuring rainfall rates to 40 mm/hr._ 

### Mechanical Components

The Evaporometer's mechanical hardware includes a SLA 3D printed rain collection container, a cut-to-size fiberglass rope "wick" that is housed within the rain collection container, a siphon that is included in the aforementioned container, spacers for mounting, and an electronics box for housing the circuitry components. The top container collects rain water, and the weight of that container is monitored by the load cell, which records the weight data over time. The siphon and wick help maintain the accuracy of the system by preventing overflows and debris collection respectively. The top container is mounted onto the load cell with is itself mounted to the electronics box. The whole system is deployed using a bracket mounting system that connects the electronics box to a 1 1/4" pipe.
<p align = "center"><img width = "1200" src = "https://github.com/garysekhon09/Images/blob/main/Rainfall_Collector.drawio.png">
<p align = "center">Photo: The siphon draws water from 20 mm above the floor of the container and initiates draining when the free water surface is 30 mm from the top of the container  

    
### Electronics

The Evaporometer circuit includes a 2 kg load cell, an ADS1232 filter, a Hypnos board, a custom PCB, a solar power manager, and a Adafruit Feather M0. The load cell measures the weight of the rain collection container and the ADS1232 filters for noise. The remaining components maintain the power of the system and store the data from the load cell on a microSD card.

A previous version of the Evaporometer, the Evaporometer LITE is a variation of the original Evaporometer and measures only rain and evaporation rates. It is designed to connect with communication hub. For lab and field testing purposes, a feather M0 and a FeatherWing RTC + SD were used to record results. The current version of the Evaporometer is an off-shoot of the Evaporometer LITE.

<p align="center">
<img width = "750" src = "https://github.com/pannelle640/opensimages/blob/main/preview-chat-Evaporometer%20ADS1232%20V2.png">

## Expected Operating Conditions + System Operation
The Evaporometer is expected to operate under a variety of conditions, but is most likely going to be sent to and operated in the highly variable equatorial climate of Kenya. As such, the Evaporometer is going to be tested for temperature dependency and variance and calibrated to maintain accurate values under a variety of temperature and humidity conditions.

<p align = "center">
<img width = "650" src = "https://github.com/pannelle640/opensimages/blob/main/Screenshot%202022-02-17%20125519.png">

## Target Specs Table

<p align = "center">
<img width = "1000" src = "https://github.com/pannelle640/opensimages/blob/main/Screenshot%202022-02-17%20125423.png">

## Timeline
The current timeline, which is subject to change, is the following:
* Winter + Spring 2022: Preliminary Prototype Testing + Troubleshooting
* Summer 2022: Continued Prototype Testing + Adjustment, Increased Building
* Fall 2022: Building

## Additional Logistics
* [Bill of Materials (as of Feb 9 2022)](https://drive.google.com/file/d/1qqxeediT1JQ7vCGW1PmmkrOZFrVzvSZM/view?usp=sharing)
* Inventory (Work in Progress)
* Power Budget (Work in Progress)

## Current Work
The Evaporometer team is currently working on testing preliminary prototypes, performing temperature dependency and siphon tests, and building additional prototypes for field testing.

# Outcomes (2019 Evaporometer LITE)

### May 8th - May 10th, 2019

Evaporometer LITEs #3, #7, #10, and #11 were set up outside the south-facing wall of the OPEnS Lab. The Evap LITES were sitting outside of a south-facing wall, with two trees southwest of the location of set up. Around 300 grams of water were added to evaporometer LITE #3 for 20 minutes. Around 450 grams of water was added to #11 also for 20 minutes, one day into the test. No water was added to evaporometer #10 and #7. The evaporometer LITEs were allowed to sit for two days, from May 8th at 11 am to May 10th, at 2:30 pm. 

![](https://github.com/pannelle640/opensimages/blob/main/63888875-aa3d5600-c994-11e9-92e2-d531641f615a.png) ![](https://github.com/pannelle640/opensimages/blob/main/63888947-d35de680-c994-11e9-9e6e-d78fc0bcae28.png)
![](https://github.com/pannelle640/opensimages/blob/main/63888989-eb356a80-c994-11e9-8a4f-0b3be5032965.png)![](https://github.com/pannelle640/opensimages/blob/main/63889040-0902cf80-c995-11e9-9231-8ae34a2d43b9.png)

As seen in the graphs, there is significant oscillation appearing in the data even for #10, an empty evaporometer. The oscillation is more visible in #10 because of the smaller scale for the graph.

### May 15th - June 7th, 2019
A more extended test was conducted in order to determine how the Evaporometer LITEs would hold up under the weather conditions. The Evaporometer LITEs in trial two were sitting west of a wall and had trees providing shade on all sides. No water was artificially added to the evaporometer LITEs. The trends in the data are all from naturally occurring rain and evaporation. Evaporometer LITE #5 and Evaporometer LITE #7 were set up outside the OPEnS Lab on the west-facing side.

![](https://github.com/pannelle640/opensimages/blob/main/63889083-22a41700-c995-11e9-84a3-ad49fa1459b9.png)

### July 10th - July 15th, 2019
In addition to recording the raw ADC value, this test was set up to record specific voltages at different points in the circuit so that the trends could be compared. The goal of the test was to narrow down the point(s) at which temperature dependencies were affecting the output. Values were taken over the course of 5 days and processed in excel to produce the following graphs.

![](https://github.com/pannelle640/opensimages/blob/main/63889214-626afe80-c995-11e9-9fc3-2e86f5ae9099.jpg)

# Future
OPEnS is currently working on updating the Evaporometer circuitry and program in order to correct issues related to noise, load cell quality, and other such environmental factors. In the future, the goal is to reinstate LoRa transmission of data and to achieve accuracy goals while maintaining the low-cost nature of the project.
