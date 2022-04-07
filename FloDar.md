# FloDar | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar-updates) | [Github](https://github.com/OPEnSLab-OSU/FloDar)
Project Leads: Dexter Carpenter, Duane Knapp

![](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/Full_Pipe_and_Casing_Render_Banner.png)

## Overview
A remote data logger measuring flow rate (L/min) of water passing through a pipe for prolonged periods of time.

## Abstract
Infiltration of heavy precipitation can cause elevated groundwater levels and potential slope instability. While this may result in rapid ground movements, more often for larger landslides, elevated groundwater levels result in slow creep. These movements may compromise the integrity of infrastructure; for these slope failures, the most common and economical mitigation technique is the installation of embedded pipe networks, which removes groundwater through gravity-driven seepage. However, the performance of these systems and their influence on groundwater removal is only inferred through qualitative field observations. The optimal operation and maintenance of these systems is currently unknown. In collaboration with the Oregon Department of Transportation and the Oregon State College of Forestry, a low-cost sensing system – FloDar – was developed by OPEnS Lab to quantify groundwater discharge and its properties. Installed at three landslide sites, and planned for three more, FloDar is capable of collecting flow rate, turbidity, and temperature data at specified time intervals. FloDar is capable of measuring upwards of 700L/min bidirectionally with an uncertainty of ±7L/min using a 1.5” schedule 80 pipe. The flow sensors used are rated for DN15 to DN200 pipe sizes. FloDar is reliant on solar power to allow for prolonged deployment without need for intervention by a researcher. The only intervention necessary is to obtain recorded data from a local SD card, which may become unnecessary given future plans to remotely transmit data. This system presents a low-cost means of monitoring groundwater discharge and its properties, which is of relevance to landslide mitigation drains, irrigation, and other groundwater management systems.

<!--
## Description
The FloDar project uses industrial parts such as Adafruit products in order to accomplish the task of remotely monitoring a water reclamation site. The primary objective of this project is to gather general data to observe water flow trends over prolonged periods of time. Researchers want to observe how water flows change during wet seasons. In addition to observing flow rate, the FloDar is capable of monitoring termperature and turbidity as a module to the system. In total, there are three variables of interest that will be measured by the sensor: temperature, turbidity, and flow rate of water. Temperature will be measured using a thermocouple acquired via Adafruit (MAX31856); turbidity measured using a "Gravity" analog turbidity sensor (SKU: SEN0189); and the flow of water will be measured using an ultrasonic flowmeter device (TUF-2000M). The data collected by the sensors will be stored on SD card - located on the OPEnS Hypnos project board - and transmitted via the Adafruit Feather M0 LoRa board, allowing for more remote transmission than that of WiFi.
-->

## Objectives
The main objective of this project if to create a water tight, easily to implement system for field sensing of flow rate, turbidity, and temperature for pipe systems.

## Resource & Specifications List

| Sensor/Part        | Voltage   | "On" Amperage Use     | "Sleep" Amperage Use | Units of Measurement | Technical Accuracy | Lab Tested Accuracy |
|--------------------|-----------|-----------------------|----------------------|----------------------|--------------------|---------------------|
| TUF-2000M          | 12        | 120/85 mA          |          0           |         Flow (LPM)   |          <1%       |Varies from 25%-1.5%*|
| DFRobot SKU SEN0189| 5         |       N/A                |   N/A                   |          NTU         |  Not Stated        | Qualitative*        |
| Thermocouple       | 3.3       |          N/A             |      N/A                |   °C                 |    ±2°C to ±6°C    |*                    | 
| Hypnos             | 3.3, 5    | 17 mA         |      3mA    |           N/A        |    N/A             | N/A                 |
| ADS1115            | 3.3       |N/A|N/A|N/A|N/A|N/A|
| TalentCell Battery | 5, 12     |12V 6000mAh/5V 12000mAh|          N/A            |      N/A               |      N/A              |   N/A             |

*Still Testing

## Diagrams

### System Diagram

![FloDarSystemDiagram](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/FloDarSystemDiagram.png)

[Full Size Image](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/FloDarSystemDiagram.png)

### Black Box Diagram
![Black Box Diagram](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/BlackBox.png)

[Image Source](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/BlackBox.png)

### Detailed Circuit Diagram
![FloDarCircuit](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/CircuitDiagram.png)

[Image Source](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/CircuitDiagram.png)

## Tutorials

### TUF-2000M Clamp-on Transducer Set-up
[![TUF-2000M Clamp-on Transducer Set-up](https://img.youtube.com/vi/9Zi2DKarJZI/0.jpg)](https://www.youtube.com/watch?v=9Zi2DKarJZI&t=245s)


## Future
This project will first be introduced in the field for data collection in areas of high erosion potential near roads and interstate highways in Oregon. This application and the analysis of the data acquired is headed by the OSU Forestry Dept. Associated Professor, Dr. Ben Leshchinsky, in association with the Oregon Department of Transportation (ODOT). The areas of study will contain rain collection systems, channeling flow from collection tiles through pipes and into a central station where the FloDar system will be located. The information acquired from locations around Oregon will be used to create alert systems for storm events giving ODOT advanced notice of any activity associated with landslides or flooding. This early warning system will allow for safe travel due to early closures in areas of risk as well as expedite response time if such an event occurs.

<!--
## Keywords
-->

## References

[TUF-2000M Technical Manual](https://images-na.ssl-images-amazon.com/images/I/91CvZHsNYBL.pdf)

[TUF-2000M User Manual](https://images-na.ssl-images-amazon.com/images/I/91CvZHsNYBL.pdf)

Email us at carpende@oregonstate.edu (Dexter)

Old Project Lead: Hadi Al-Agele, Andrew Walker

