# Weed Warden | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Weed-Warden-Updates) | [Github](https://github.com/OPEnSLab-OSU/WeedSeeker)
Project Members: **Liam Duncan** 

## Overview

Controlling weeds during the off season is essential for farmers to protect resources and maximize crop yield [1]. Traditionally weeds are taken care of by spraying herbicides on the field. This approach is expensive, wasteful, and harmful to the environment. Robotic weeders are a good solution to minimize environmental impact and save money on herbicides, but they are expensive (>$100,000). The Weed Warden is a low-cost (<$500) weed detection sensor that can be mounted on rovers or tractors. The Weed Warden uses a spectral triad sensor to detect weeds and can then trigger a weed removal system such as a sprayer when weeds are detected.  The system uses the normalized difference vegetation index (NDVI) to measure the difference between near-infrared (which vegetation strongly reflects) and red light (which vegetation absorbs) to produce a value that ranges from -1 to +1 which will indicate if there is plant life under the sensor. Weed Warden is a low-cost alternative to robotic weeders that can help reduce costs and pollution in agricultural settings. 


<img src="https://github.com/OPEnSLab-OSU/WeedSeeker/blob/loom2/Pictures/Physical_Picture.jpg" align = "center" width="500">


### Description

Weed Warden consists of a camera, spectroscopy sensor, power relay, 5V battery, and Adafruit Feather M0 with SD storage. The sensor takes a measurement then determines if the area consists of green. If the spectroscopy sensor detects green, the camera will take a picture and trigger the relay. The picture is saved to SD, and the data is saved to a spreadsheet for green data. If it does not, the data will be sent to a spreadsheet containing all spectroscopy readings. In its enclosure and using the weatherproof camera, the device is completely weatherproof and can be powered by a battery.

### Objectives

*  Enhance green algorithm

*  Distinguish between live and dead plants

*  Test NDVI for use in distinguishing plants

## Outcomes

The current outcome of Weed Warden is that every time the spectral triad sensor detects green, the camera takes a snapshot and the relay sets off for 3 seconds. However, during testing, the camera takes a snapshot every time the spectral sensor takes a measurement for we can make alterations to the algorithm as needed. A snapshot and the spectroscopy sensor readings are saved on a ten-second interval for data collection purposes.


## Resource List

*  [Spectral Triad](https://www.sparkfun.com/products/15050)

*  [TTL Weatherproof Camera](https://www.adafruit.com/product/613)

### Tutorials

*  [Spectral Triad Hookup Guide](https://learn.sparkfun.com/tutorials/spectral-triad-as7265x-hookup-guide/all)

*  [TTL Weatherproof Camera Guide](https://learn.adafruit.com/ttl-serial-camera/)

## [WeedWarden Updates](Weed-Warden-Updates)


