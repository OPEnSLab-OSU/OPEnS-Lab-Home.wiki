# SitkaNet | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet-updates) | [Github](https://github.com/OPEnSLab-OSU/SitkaNet-2)
Lead/Mechanical: **Emily Pannell**\
Mechanical: **Dustin Truong**\
Computer Science: **Will Richards**

## Overview

The SitkaNet project is a collaboration with Dr. Josh Roering and Dr. Annette Patton from the Department of Earth Sciences at the University of Oregon to gather and study soil and weather data to better understand the conditions that cause landslides. The goal of the project is to create a customized in-situ sensor system that allows for multiple potential landslide initiation points to be monitored. Existing solutions are costly, bulky, and hard to install, limiting the number of sites that can be instrumented. Each sensor node measures soil moisture and temperature, atmospheric pressure and temperature, humidity, well pressure, and rainfall. The node transmits the data wirelessly over LoRa to a internet connected hub which uploads the data in real time. 

<p align="center">
<img width="500" src="https://user-images.githubusercontent.com/12554159/93101088-b6a75600-f65e-11ea-8123-db8dd6b75c5a.jpeg">
<img width="500" src="https://user-images.githubusercontent.com/12554159/93102900-cfb10680-f660-11ea-83de-f3282d5d72bd.png">
</p>

### Target Specifications Tables
_Sensors in each Node:_
|Brand|Model|Quantity|Purpose|Accuracy|
|-----|-----|--------|-------|--------|
|METER Group|Teros 11|3|Industry Standard Soil Moisture Sensor (Volumetric Water Content)|Accuracy of ±0.03 m^3/m^3, Range up to 0.70 m^3/m^3|
|Adafruit|STEMMA Soil Sensor|3|Low Cost Soil Moisture Sensor (Capacitive Measurement)|returns readings from 200 (very dry) to 2000 (very wet)|
|TE Connectivity|MS5803-02ba|2|Pressure and Temperature Sensor (mbar and °C)|Pressure accuracy of ±2.5 mbar (from -25 to +80 °C), Temperature accuracy of ±0.8 °C|
|Adafruit|SHT-30|1|Humidity Sensor (Relative Humidity)|Accuracy of ±2% relative humidity (RH)|
|Adafruit|MMA8451|1|Accelerometer (Gravitational Acceleration)|Range of ±2g to ±8g, Sensitivity of up 1026 to 4096 count/g|
|Davis Instruments|Aerocone|1|Rainfall Tipping Bucket|0.01 in/0.2 mm per tip, 33.2 in^2 collection area, Accuracy of ±3% of total during rainfall of up to 10 in/hr (250 mm/hr)|

_All Components for the Node/Hub found in Bill of Materials (See Additional Logistics)_

### Expected Operating Conditions
The SitkaNet system is expected to operate year-round in the relatively wet and cold climate of SE Alaska. Currently, most nodes are placed in the wilderness outside Sitka, AK. There is a possibility for increased transmits during the fall and winter seasons when landslides are more frequent due to wet soil conditions.

### Timeline
Currently working on troubleshooting the deployed V2 nodes and development of V3. Six nodes and two hubs have been deployed in Sitka and are currently being monitored.

### Additional Logistics
[Bill of Materials](https://docs.google.com/document/d/19cZ0YMVZCJsr3RqWjr7PbHFU7fv0YksR-HEuSA8tA-k/edit?usp=sharing)\
[Power Budget](https://docs.google.com/document/d/1_nwQfmQwq5uPrLtzpaEdsmgMRFzxrh_F9hrKZCY6_t4/edit?usp=sharing)\
[Inventory Spreadsheet](https://docs.google.com/spreadsheets/d/1s6hoSuA3tkHmv-PxswDAVKIvRDsmhEepNA6klgDLkLs/edit?usp=sharing)

## Description
Each node houses three METER Group Teros 11 soil moisture sensors, three Adafruit STEMMA soil moisture sensors (discontinued on nodes made after June 2021), two TE MS580302BA01 pressure and temperature sensors, an Adafruit SHT30 humidity sensor, a MMA8451 accelerometer, a Davis Instruments rainfall tipping bucket, and the control electronics and the batteries to power everything. The six soil moisture sensors are used to measure the saturation of the soil at different depths. The combination of industry proven Teros sensors and the hobbyist-grade STEMMA sensors allows for a reduction of cost without sacrificing accurate data. The STEMMA sensors were ruggedized and calibrated to the Teros sensors. One of the two pressure sensors and the humidity sensor measure the atmospheric conditions around the node. The other pressure sensor is used as a piezometer at the bottom of a one meter deep well pipe to measure the water table. A tipping bucket provides localized rainfall measurements. The accelerometer is constantly monitoring for any sudden movement to the node, which would indicate the area around the node is involved in a landslide. A microSD card is used to back up data and a real time clock provides timestamps for the data. The electronics are enclosed in a modified Pelican case which provides protection from wildlife and weather and is mounted to the top of a well pipe. The nodes transmit data wirelessly over the LoRa communication protocol and are designed to last over six months on battery power. Every five minutes, the node wakes up from a deep sleep mode, measurements from the sensors are taken, recorded to the microSD card, and transmitted to the hub which uploads the data to [this spreadsheet](https://docs.google.com/spreadsheets/d/1nBGiT9xXEZUDem4QkzAX9yA6SecjO0sqbVakNFKzRA4/edit#gid=1456141535)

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


## Current Work
The team is working on building an educational node for the Sitka Sound Science Center as a tool for teaching how the system works to both SSSC employees and locals interested in landslide science. This educational node is the first of V2.5 which has a redesigned node interior, removes the STEMMA sensors, and allows for easier replacement of batteries. V2.5 will also be run on Loom V3 rather than Loom V2 as with previous versions.

## Future Goals
Goals of the SitkaNet project include the following:\

_Short Term:_
* Determine cause of LoRa signaling issues in Sitka
* Update all nodes and hubs in Sitka to Loom V3
* Complete, send, and install educational V2.5 node at the Sitka Sound Science Center

_Long Term:_
* Integrate 4G or satellite communications 
* Establish long term, stable data collection and data sending
* Integrate the SitkaNet system into a greater SE Alaska landslide warning and monitoring database/system
* Deploy the SitkaNet system outside of Alaska


## Resource List

*  [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)
*  [Teros 11/12 Integrator Guide](http://manuals.decagon.com/Integrator%20Guide/18224%20TEROS%2011-12%20Integrator%20Guide.pdf)
*  [SHT-30 Temperature/Humidity Sensor](https://www.adafruit.com/product/4099)
*  [MS5803-02ba Pressure Sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5803-02BA%7FB%7Fpdf%7FEnglish%7FENG_DS_MS5803-02BA_B.pdf%7FCAT-BLPS0010)
*  [STEMMA Soil Sensor](https://www.adafruit.com/product/4026)
*  [Aerocone Tipping Bucket](https://www.davisinstruments.com/product/aerocone-rain-collector-with-flat-base-for-vantage-pro2/)

### Tutorials

*  [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)
