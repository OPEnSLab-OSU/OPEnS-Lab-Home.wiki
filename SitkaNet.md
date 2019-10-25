# SitkaNet | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet-updates) | [Github](https://github.com/OPEnSLab-OSU/)
Project Leads: **Max Chu**

## Overview

The SitkaNet project is a collaboration with Dr. Josh Roering and Dr. Annette Patton from the Department of Earth Sciences at the University of Oregon to gather and study soil and weather data to better understand the conditions that cause landslides. Each sensor node measures soil moisture and temperature, atmospheric pressure and temperature, humidity, well pressure, and rainfall. The node transmits the data wirelessly over LORA to hub which upload the data in real time. 

![image](https://user-images.githubusercontent.com/12554159/67532848-acfab580-f67c-11e9-82a5-8472374ad18f.png)

### Description
The electronics are enclosed in a waterproof PVC "control box" which is attached to the top of the well pipe. The nodes are battery-powered, and transmit data wireless over the LORA communication protocol. Each node has 4 low cost soil moisture sensors as well as 2 pre-calibrated, expensive soil moisture sensors. This allows us to calibrate the lower cost sensors against the more expensive ones and lowers the cost of each node. The soil moisture sensors are buried at different depths in the soil up to 1m. Additionally, there is a well pipe installed into the soil with a pressure sensor at the bottom. This acts as a piezometer and measures groundwater levels. Within the control box, there is a temperature, humidity, and atmospheric pressure sensor. 

## Outcomes

We were able to successfully gather data from the nodes, but the battery life of the nodes were much shorter than expected. Additionally, the current enclosure design makes for a difficult install process. 

## Future

We have begun development of a version 2 that will address the battery life and sensor reliability issues. The new node will be more rugged, and easier to install and maintain. 

## Resource List

*  [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)
*  [Teros 11/12 Integrator Guide](http://manuals.decagon.com/Integrator%20Guide/18224%20TEROS%2011-12%20Integrator%20Guide.pdf}
*  [SHT-31D Temperature/Humidity Sensor](https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout?view=all)
*  [MS5803-02BA Pressure Sensor](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5803-02BA%7FB%7Fpdf%7FEnglish%7FENG_DS_MS5803-02BA_B.pdf%7FCAT-BLPS0010)

### Tutorials

*  [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)
