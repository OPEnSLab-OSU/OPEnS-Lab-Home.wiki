# Weed Warden | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Weed-Warden-Updates) | [Github](https://github.com/OPEnSLab-OSU/WeedSeeker)
Project Members: **Liam Duncan** 

## Overview

Controlling weeds during the off season is essential for farmers to protect resources and maximize crop yield. Traditionally weeds are taken care of by spraying herbicides on the field. This approach is expensive, wasteful, and harmful to the environment. Robotic weeders are a good solution to minimize environmental impact and save money on herbicides, but they are expensive (>$100,000). The Weed Warden is a low-cost (<$500) weed detection sensor that can be mounted on rovers or tractors. The Weed Warden uses a spectral triad sensor to detect weeds and can then trigger a weed removal system such as a sprayer when weeds are detected.  

The system uses the normalized difference vegetation index (NDVI) to measure the difference between near-infrared (which vegetation strongly reflects) and red light (which vegetation absorbs) to produce a value that ranges from -1 to +1 which will indicate if there is plant life under the sensor. Weed Warden is a low-cost alternative to robotic weeders that can help reduce costs and pollution in agricultural settings. 




**Picture of the Weed Warden:**

<img src="https://github.com/OPEnSLab-OSU/WeedSeeker/blob/loom2/Pictures/Physical_Picture.jpg" align = "center" width="500">


### General Description

Weed Warden consists of a spectroscopy sensor, OPEnS Lab Hypnos Board, 5V battery, and Adafruit Feather M0 with SD storage. The spectral triad sensor will take a reading of the ground and determine if weeds are present. If weeds are present this will trigger the 12V relay on the Hypnos board to dispose of the weed. The method used to determine if a weed is present is called the normalized difference vegetation index (NDVI). This algorithm will compare the near-infrared (which vegetation strongly reflects) and red light (which vegetation absorbs) to output a value between -1 and +1. By setting a benchmark NDVI value on a patch of bare dirt and comparing that value to new value the presence of weeds can be accurately determined.  

A graph of typical Weed Warden operation can be found below. 

<img src="https://github.com/OPEnSLab-OSU/WeedSeeker/blob/loom2/Pictures/3ft_LRG.png" align = "center" width="1000">

The Graph above shows the NDVI value pulled from the sensor in grey, the threshold value in blue, and the presence of grass in green. When the NDVI value (grey) crosses the threshold value (blue) the 12V relay will be triggered.  

### Hardware Block Diagram 

This block diagram gives an overview of the Weed Warden's hardware and some functionality. 

<img src="https://github.com/OPEnSLab-OSU/WeedSeeker/blob/loom2/Pictures/Weed%20Warden%20Block%20Diagram.png" align = "center" width="1000">


### Objectives

*  Optimize Code for small weeds

* Add support for 12V power jack 

* Add support for an array of sensors


## Resource List

*  [Spectral Triad](https://www.sparkfun.com/products/15050)

*  [Hypnos Board](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) 

### Tutorials

*  [Spectral Triad Hookup Guide](https://learn.sparkfun.com/tutorials/spectral-triad-as7265x-hookup-guide/all)

## [WeedWarden Updates](Weed-Warden-Updates)


