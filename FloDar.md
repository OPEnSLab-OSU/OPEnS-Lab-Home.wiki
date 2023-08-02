# FloDar | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar-updates) | [Github](https://github.com/OPEnSLab-OSU/FloDar)
Project Leads: Cara Walter, Evan Hockert

![](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/Full_Pipe_and_Casing_Render_Banner.png)

## Overview
A remote data logger measuring flow rate (L/min) of water passing through a pipe for prolonged periods of time.

## Abstract
Infiltration of heavy precipitation can cause elevated groundwater levels and potential slope instability. While this may result in rapid ground movements, more often for larger landslides, elevated groundwater levels result in slow creep. These movements may compromise the integrity of infrastructure; for these slope failures, the most common and economical mitigation technique is the installation of embedded pipe networks, which removes groundwater through gravity-driven seepage. However, the performance of these systems and their influence on groundwater removal is only inferred through qualitative field observations. The optimal operation and maintenance of these systems is currently unknown. In collaboration with the Oregon Department of Transportation and the Oregon State College of Forestry, a low-cost sensing system – FloDar – was developed by OPEnS Lab to quantify groundwater discharge and its properties. Installed at three hillsides, and planned for three more, FloDar is capable of collecting flow rate, turbidity, and temperature data at specified time intervals. FloDar is capable of measuring over 700L/min bidirectionally with an uncertainty of ±7L/min using a 1.5” schedule 40 pipe. The transducers used are rated for DN25 to DN100mm pipe sizes. This system presents a low-cost means of monitoring groundwater discharge and its properties, which is of relevance to landslide mitigation drains, irrigation, and other groundwater management systems.

<!--
## Description
The FloDar project uses a combination of commercial and OPEnS parts to accomplish the task of remotely monitoring hillside drainage through pipes. The primary objective of this project is to observe water flow trends over prolonged periods of time. Flow of water will be measured using an ultrasonic flowmeter device ([TUF-2000M](https://www.amazon.com/VTSYIQI-TUF-2000M-TS-2-Ultrasonic-Waterproof-DN15-100mm/dp/B07JNR2HGW)). In addition to observing flow, the FloDar is capable of monitoring temperature and turbidity as a module to the system. Temperature will be measured using a [type K thermocouple](https://www.adafruit.com/product/3245) with an with amplifier [MAX31856](https://www.adafruit.com/product/3263)), and turbidity measured using a "Gravity" analog turbidity sensor ([DF Robot SEN0189](https://www.dfrobot.com/product-1394.html)). The system is operated using an Adafruit Feather M0 ([proto](https://www.adafruit.com/product/2772) or [LoRa](https://www.adafruit.com/product/3178) version) microcontroller. For higher resolution than provided with the analog to digital converter on the M0, the turbidity and flow analog signals are routed through a 16 bit analog to digital converter ([ADSS115](https://www.adafruit.com/product/1085)). The data collected by the sensors will be stored on a microSD card - located on the [OPEnS Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) custom PCB - and, in future versions, transmitted via the Adafruit Feather M0 LoRa board, allowing for more remote transmission than that of WiFi. At a 15 minute data collection interval and the 6000mAh 12/5V battery, the FloDar unit can collect data in the field for up to 56 days.
-->

## Objectives
The main objective of this project if to create a water tight, easily to implement system for field sensing of water velocity, turbidity, and temperature for pipe systems.

## Resource & Specifications Lists

### Sensing 
| Sensor/Part        | Units of Measurement| Operating Temperature Range| Sensing Range |  Technical Accuracy | Lab Tested Accuracy |
|--------------------|---------------------|----------------------------|---------------|----------------------|--------------------|
| [TUF-2000M](https://www.amazon.com/VTSYIQI-TUF-2000M-TS-2-Ultrasonic-Waterproof-DN15-100mm/dp/B07JNR2HGW)          | Flow (LPM)          | -30 - 90°C                 | 0 to 769 (for 1.59" ID) |  <1%       |Varies from 5-25% FS*|
| [DFRobot Gravity Analog Turbidity Sensor](https://www.dfrobot.com/product-1394.html)| NTU                 |       5℃ - 90℃            |   0 to >4000                            |  Not Stated        | Qualitative*         |
| [Thermocouple](https://www.adafruit.com/product/3245)       | °C                  |          to 500℃           |      Not Stated  |    ±2°C to ±6°C    |*  |

*In testing

### Energy Specifications
| Sensor/Part        | Voltage   | "On" Amperage Use     | "Sleep" Amperage Use | 
|--------------------|-----------|-----------------------|----------------------|
| TUF-2000M          | 12        | 120/85 mA          |          0           |  
| DFRobot SKU SEN0189| 5         |       N/A                |   N/A                   | 
| Thermocouple       | 3.3       |          N/A             |      N/A                | 
| [OPEnS Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos)             | 3.3, 5    | 17 mA         |      3mA    |           N/A        |
| [ADS1115](https://www.adafruit.com/product/1085)            | 3.3       |N/A|N/A|N/A|N/A|N/A|
| [TalentCell Battery](https://talentcell.com/lithium-ion-battery/12v/yb1206000-usb.html) | 5, 12     |12V 6000mAh/5V 12000mAh|          N/A            | 

## Current Draw Test
FloDar uses a battery with two outputs:
1. 5V USB slot used to power the Feather
2. 12V 2.1mm jack power adapter used to power the USFM by way of the Hypnos power control rails.

* Power to Feather: (~5v)
    * Sleep: No current
    * Wakeup: 10mA (10 seconds)
* Power to USFM: (~10v)
    * Sleep: No current
    * Wakeup: 0.120 mA (10 seconds)
* Total:
    * Sleep: No current
    * Wakeup: 10.120mA


## Diagrams

### System Diagram

![FloDarSystemDiagram](https://github.com/OPEnSLab-OSU/FloDar/raw/main/Resources/FloDarSystemDiagram.drawio.png)

[Full Size Image](https://github.com/OPEnSLab-OSU/FloDar/raw/main/Resources/FloDarSystemDiagram.drawio.png)

### Black Box Diagram
![Black Box Diagram](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/BlackBox.png)

[Image Source](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/BlackBox.png)

### Detailed Circuit Diagram
![FloDarCircuit](https://github.com/OPEnSLab-OSU/FloDar/raw/main/Resources/CircuitDiagramv4.png)

[Image Source](https://github.com/OPEnSLab-OSU/FloDar/raw/main/Resources/CircuitDiagramv4.png)

## Tutorials

### TUF-2000M Clamp-on Transducer Set-up
[![TUF-2000M Clamp-on Transducer Set-up](https://img.youtube.com/vi/9Zi2DKarJZI/0.jpg)](https://www.youtube.com/watch?v=9Zi2DKarJZI&t=245s)


## Future
This project will first be introduced in the field for data collection in areas of high erosion potential near roads and interstate highways in Oregon. This application and the analysis of the data acquired is headed by the OSU Forestry Dept. Associated Professor, Dr. Ben Leshchinsky, in association with the Oregon Department of Transportation (ODOT). The areas of study will contain rain collection systems, channeling flow from collection tiles through pipes and into a central station where the FloDar system will be located. The information acquired from locations around Oregon will be used to create alert systems for storm events giving ODOT advanced notice of any activity associated with landslides or flooding. This early warning system will allow for safe travel due to early closures in areas of risk as well as expedite response time if such an event occurs.

<!--
## Keywords
-->

## References

[TUF-2000M Technical Manual](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/TUF-2000m%20manual.pdf)

[TUF-2000M User Manual](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/TUF-2000-Series-User-Manual.pdf)

Old Project Leads: Hadi Al-Agele, Andrew Walker, Dexter Carpenter, Duane Knapp

