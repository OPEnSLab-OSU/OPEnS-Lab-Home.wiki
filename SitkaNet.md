# SitkaNet | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet-updates) | [Github](https://github.com/OPEnSLab-OSU/)
Lead: **Max Chu**\
Mechanical: **Emily Pannell**

## Overview

The SitkaNet project is a collaboration with Dr. Josh Roering and Dr. Annette Patton from the Department of Earth Sciences at the University of Oregon to gather and study soil and weather data to better understand the conditions that cause landslides. The goal of the project is to create a customized in-situ sensor system that allows for multiple potential landslide initiation points to be monitored. Existing solutions are costly, bulky, and hard to install, limiting the number of sites that can be instrumented. Each sensor node measures soil moisture and temperature, atmospheric pressure and temperature, humidity, well pressure, and rainfall. The node transmits the data wirelessly over LoRa to a internet connected hub which uploads the data in real time. 

<p align="center">
<img width="500" src="https://user-images.githubusercontent.com/12554159/93101088-b6a75600-f65e-11ea-8123-db8dd6b75c5a.jpeg">
<img width="500" src="https://user-images.githubusercontent.com/12554159/93102900-cfb10680-f660-11ea-83de-f3282d5d72bd.png">
</p>

### Target Specifications Tables
_General Components:_
|Specification|Value|Notes|
|-------------|-----|-----|
|Battery Life|6 months||
|Solar Panel|1 unit||
|Sensor Wire Length|>10 ft|Armored|
|Measurement Interval|5 min|15 min at VER sites|
|Data Logging|microSD Card||
|Wireless Communication|LoRa|Utilize Current Hub Software|

_Sensors:_
|Specification|Value|Notes|
|-------------|-----|-----|
|Soil Moisture|6 total, 3 analog|3 Teros 11, 3 Adafruit STEMMA|
|Soil Moisture-- V2 Extended Node|9 total, 6 analog|Requires external ADC, 3 Teros 11|
|Pressure/Temperature|2 total|TE MS580302BA01|
|Humidity|1 total|Adafruit SHT31D|
|Rainfall|1 total|Davis Instruments Tipping Bucket with Cable|
|Accelerometer|1 total|MMA8451|

_Enclosure:_
Hinged waterproof box that is airtight with desiccant packs, easy to install, easy to troubleshoot and replace parts, no standing water in enclosure

### Expected Operating Conditions
The SitkaNet system is expected to operate year-round in the relatively wet and cold climate of SE Alaska. Currently, most nodes are placed in the wilderness outside Sitka, AK. There is a possibility for increased transmits during the fall and winter seasons when landslides are more frequent due to wet soil conditions.

### Timeline
Currently working on troubleshooting the deployed V2 nodes and development of V3. 6 nodes have been deployed in Sitka and are currently being monitored.

### Additional Logistics
[Bill of Materials](https://docs.google.com/spreadsheets/d/1A4Z1zk-D27lzVKCuTbyohSxKy7ioe4bNE2YbUjVZL40/edit?usp=sharing)
**Napkin Drawing:**_coming soon_
**Power Budget Proposal:**_coming soon_

### Description
Each node houses three METER Group Teros 11 soil moisture sensors, three Adafruit STEMMA soil moisture sensors, two TE MS580302BA01 pressure and temperature sensors, an Adafruit SHT31D humidity sensor, a MMA8451 accelerometer, a Davis Instruments rainfall tipping bucket, and the control electronics and the batteries to power everything. The six soil moisture sensors are used to measure the saturation of the soil at different depths. The combination of industry proven Teros sensors and the hobbyist-grade STEMMA sensors allows for a reduction of cost without sacrificing accurate data. The STEMMA sensors were ruggedized and calibrated to the Teros sensors. One of the two pressure sensors and the humidity sensor measure the atmospheric conditions around the node. The other pressure sensor is used as a piezometer at the bottom of a one meter deep well pipe to measure the water table. A tipping bucket provides localized rainfall measurements. The accelerometer is constantly monitoring for any sudden movement to the node, which would indicate the area around the node is involved in a landslide. A microSD card is used to back up data and a real time clock provides timestamps for the data. The electronics are enclosed in a modified Pelican case which provides protection from wildlife and weather and is mounted to the top of a well pipe. The nodes transmit data wirelessly over the LoRa communication protocol and are designed to last over six months on battery power. Every five minutes, the node wakes up from a deep sleep mode, measurements from the sensors are taken, recorded to the microSD card, and transmitted to the hub which uploads the data to [this spreadsheet](https://docs.google.com/spreadsheets/d/1nBGiT9xXEZUDem4QkzAX9yA6SecjO0sqbVakNFKzRA4/edit#gid=1456141535)

The node is based around the Arduino-compatible Adafruit Feather M0 with RFM95 LoRa Radio. A [Hypnos Board](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) allows sensors to be fully powered down when not in use. Code for the SitkaNet is built using the [LOOM](https://github.com/OPEnSLab-OSU/Loom) project.

<p align="center">
<img width="500" src="https://user-images.githubusercontent.com/12554159/93101165-cde64380-f65e-11ea-9cfb-43fd6f674e7c.png">
</p>

## Version 2 Outcomes

Six V2 nodes have been deployed in the field and are collecting [data](https://docs.google.com/spreadsheets/d/1nBGiT9xXEZUDem4QkzAX9yA6SecjO0sqbVakNFKzRA4/edit#gid=1456141535). We have run into some issues with the transmission and upload of data, but the nodes are still measuring and recording data locally.

<p align="center">
<img src="https://user-images.githubusercontent.com/12554159/93100738-5e705400-f65e-11ea-8eae-e0453d538e97.jpg">
<img width="750"src="https://user-images.githubusercontent.com/12554159/93102748-9ed0d180-f660-11ea-8c0f-b6b43125b124.jpeg">
</p>


## Future
Work is being done with V2 nodes to add circumstantial batch transmissions to save power during low-risk seasons. 
Version 3 will incorporate 4G networking to increase flexibility of hub sites.

## Resource List

*  [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)
*  [Teros 11/12 Integrator Guide](http://manuals.decagon.com/Integrator%20Guide/18224%20TEROS%2011-12%20Integrator%20Guide.pdf)
*  [SHT-31D Temperature/Humidity Sensor](https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout?view=all)
*  [MS5803-02BA Pressure Sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5803-02BA%7FB%7Fpdf%7FEnglish%7FENG_DS_MS5803-02BA_B.pdf%7FCAT-BLPS0010)

### Tutorials

*  [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)
