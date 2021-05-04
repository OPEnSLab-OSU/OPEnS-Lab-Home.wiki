# FloDar | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar-updates) | [Github](https://github.com/OPEnSLab-OSU/FloDar)
Project Leads: Andrew Walker, Dexter Carpenter

![](https://github.com/OPEnSLab-OSU/FloDar/blob/main/Resources/Full_Pipe_and_Casing_Render_Banner.png)

## Overview
A remote sensing bundle measuring temperature (C/F), turbidity (NTU or Very Low to Very High Scale), and flow rate (L/min) of water passing through a pipe and transmitting data via LoRa. 

## Description
The FloDar project will be using Adafruit and industrial parts in order to accomplish the task of remotely monitoring a water reclamation site. There are three independent variables that will be measured by the project: temperature, turbidity, and flow rate of water. Temperature will be measured using a thermocouple acquired via Adafruit (MAX31856); turbidity measured using a "Gravity" analog turbidity sensor (SKU: SEN0189); and the flow of water will be measured using an ultrasonic flowmeter device (TUF-2000M). The data collected by the sensors will be stored on SD card - located on the OPEnS Hypnos project board - and transmitted via the Adafruit Feather M0 LoRa board, allowing for more remote transmission than that of WiFi.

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

<!--
### Circuit
![FloDarCircuitHalf](https://user-images.githubusercontent.com/19594085/108612363-02dc8c00-739d-11eb-97a5-a256e448357e.png)

[Full Size Image](https://user-images.githubusercontent.com/19594085/108612331-93ff3300-739c-11eb-869c-2202ce819be4.png) (1980x1506)

[Half Size](https://user-images.githubusercontent.com/19594085/108612363-02dc8c00-739d-11eb-97a5-a256e448357e.png) (990x753)
-->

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

Email us at walkera6@oregonstate.edu (Andrew) or carpende@oregonstate.edu (Dexter)

Old Project Lead: Hadi Al-Agele

