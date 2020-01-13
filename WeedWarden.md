# Weed Warden | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Weed-Warden-Updates) | [Github](https://github.com/OPEnSLab-OSU/WeedSeeker)
Project Members: **Brendan Miller**, **Colton Shaw**, and **Alissa Berguist**

## Overview

The Weed Warden projet was created to maintain weed growth on farms of any size. The device detects green then sets off a power relay for a set amount of time. Connected to the power relay will be a weed harvester. The Weed Warden devices can be set up three feet apart over any distance that is necessary to cover the area of any farm. Our goal is to reduce the cost of weed eliminating technology. 
![](https://user-images.githubusercontent.com/43661519/65984914-9bcfd780-e435-11e9-82a5-3c97e9c1f548.jpg)

### Description

Weed Warden consists of a camera, spectroscopy sensor, power relay, 5V battery, and Adafruit Feather M0 with SD storage. The sensor takes a measurement then determines if the area consists of green. If the spectroscopy sensor detects green, the camera will take a picture and trigger the relay. The picture is saved to SD, and the data is saved to a spreadsheet for green data. If it does not, the data will be sent to a spreadsheet containing all spectroscopy readings. In its enclosure and using the weatherproof camera, the device is completely weatherproof and can be powered by a battery.

### Objectives

*  Design a custom-built case

*  Enhance green algorithm with infrared light

*  Trials, Trials, Trials

## Outcomes

The current outcome of Weed Warden is that every time the spectral triad sensor detects green, the camera takes a snapshot and the relay sets off for 3 seconds. However, during testing, the camera takes a snapshot every time the spectral sensor takes a measurement for we can make alterations to the algorithm as needed. A snapshot and the spectroscopy sensor readings are saved on a ten-second interval for data collection purposes.

## Future

In the future, the green sensing algorithm will become a neural network to increase the speed and functionality of the product. A custom-built case will also be designed to make mounting and use easier.

## Resource List

*  [Spectral Triad](https://www.sparkfun.com/products/15050)

*  [TTL Weatherproof Camera](https://www.adafruit.com/product/613)

### Tutorials

*  [Spectral Triad Hookup Guide](https://learn.sparkfun.com/tutorials/spectral-triad-as7265x-hookup-guide/all)

*  [TTL Weatherproof Camera Guide](https://learn.adafruit.com/ttl-serial-camera/)

## [WeedWarden Updates](Weed-Warden-Updates)


