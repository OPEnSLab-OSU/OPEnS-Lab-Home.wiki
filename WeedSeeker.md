# Weed Wardon | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/WeedSeeker-updates) | [Github](https://github.com/OPEnSLab-OSU/WeedSeeker)
Project Leads: **Brendan Miller** and **Colton Shaw**

## Overview

The *WeedSeeker projet was created to maintain weed growth on farms of any size. The device detects green then sets off a power relay for a set amount of time. Connected to the power relay will be something to remove the weeds, either a cutter or an environmentally friendly pesticide. The WeedSeeker devices can be set up three feet apart over any distance that is necessary to cover the area of any farm. The current cost of our competitor's device is $5,000 per unit, but our total cost is less than $200 per unit!

![](https://user-images.githubusercontent.com/43661519/65984914-9bcfd780-e435-11e9-82a5-3c97e9c1f548.jpg)

### Description

*WeedSeeker consists of a camera, spectroscopy sensor, power relay, 5V battery, and Adafruit Feather M0 with SD storage. The sensor takes a measurement then determines if the area consists of green. If it does, the camera will take a picture and trigger the relay. The picture is saved to SD, and the data is saved to a spreadsheet for green data. If it does not, the data will be sent to a spreadsheet containing all spectroscopy readings. In its enclosure and using the weatherproof camera, the device is completely weatherproof and can be powered by a battery.

### Objectives

*  Move over to LOOM 2

*  Design a custom-built case

*  Enhance green algorithm

*  Trials, Trials, Trials

## Outcomes

The current outcome of *WeedSeeker is that every time the spectral triad sensor detects green, the camera takes a snapshot and the relay sets off for 5 seconds. However, during testing, the camera takes a snapshot every time the spectral sensor takes a measurement for we can make alterations to the algorithm as needed. 

## Future

In the future, the green sensing algorithm will become a neural network to increase the speed and functionality of the product. A custom-built case will also be designed to make mounting and use easier.

## Resource List

*  [Spectral Triad](https://www.sparkfun.com/products/15050)

*  [TTL Weatherproof Camera](https://www.adafruit.com/product/613)

### Tutorials

*  [Spectral Triad Hookup Guide](https://learn.sparkfun.com/tutorials/spectral-triad-as7265x-hookup-guide/all)

*  [TTL Weatherproof Camera Guide](https://learn.adafruit.com/ttl-serial-camera/)

## [WeedSeeker Updates](WeedSeeker-Updates)


