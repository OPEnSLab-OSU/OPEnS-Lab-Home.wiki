# Dendrometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer-Updates) | [Github](https://github.com/OPEnSLab-OSU/Dendrometer)

***Changes are actively being made, check updates for current progress***

## Overview of Novel Linear Magnetic Sensor Design
The dendrometer is a low-cost system to measure the diurnal change in grape trunk diameter for varying sizes of grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

![](https://user-images.githubusercontent.com/43661519/63887170-08683a00-c991-11e9-92d6-e267b45d84a0.png)<!--- {{ :assembly_1_pic2.png?400|}} -->

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 10 and 20 mm. 

## Description

A BOM can be found [here](https://docs.google.com/spreadsheets/d/1jLklSs2wjnokgG-9Z9Yn7B-REX7bBFcVIsDoNeyyzog/edit?usp=sharing). The new sensor that this design is integrating is an extremely high-resolution magnetic linear sensor, the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf). According to its data sheet along with rough in lab testing, this linear sensor is able to precisely measure linear movement with a resolution of up to ~488nm. Contrast this to the previous design, which utilized a 3048L linear potentiomenter and had a precision of ~12.5 microns.

### Sensor

A 3048L linear potentiometer with a 12 mm stroke is used to measure the radial change in grapevine trunks over the course of 24 hours. The current precision is in increments of 12.5 microns. Based on previous research, Conesa et al. (2016) recorded a maximum daily trunk shrinkage (MDS) of up to 200 μm. While this research was conducted on significantly older grapes (11-year old drip-irrigated table grapes), the dendrometer project is starting with younger vines in greenhouses. 

### Board

A feather M0 and Adalogger Featherwing + RTC are used to store data collected by a linear potentiometer. Every 5 minutes a sample is collected by the sensor. When three samples have been stored, the average is taken and then written to the micro SD card, so that there will be one data point every 15 minutes. 

### Mechanical Structure

The frame was designed using Autodesk Fusion 360 and printed on Fusion3 F410 printer. Brass M2 Heat inserts provide hold for the screws and 30 mm long steel socket head screws are used to 

![](https://user-images.githubusercontent.com/43661519/63887283-4feec600-c991-11e9-91b6-2835ca75be49.jpg)<!--- {{ :dendrometer_prototype_1.jpg?300|}} -->

## Citations


Conesa, M. R., Torres, R., Domingo, R., Navarro, H., Soto, F., & Pérez-Pastor, A. (2016). Maximum daily trunk shrinkage and stem water potential reference equations for irrigation scheduling in table grapes. Elsevier. Retrieved July 22, 2019.

## Overview of Alternative Collar Design
The dendrometer is a low-cost system to measure the diurnal change in grape trunk diameter for varying sizes of grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

![](https://user-images.githubusercontent.com/43661519/63887170-08683a00-c991-11e9-92d6-e267b45d84a0.png)<!--- {{ :assembly_1_pic2.png?400|}} -->

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 10 and 20 mm. 

## Description

A BOM can be found [here](https://docs.google.com/spreadsheets/d/1jLklSs2wjnokgG-9Z9Yn7B-REX7bBFcVIsDoNeyyzog/edit?usp=sharing).

### Sensor

A 3048L linear potentiometer with a 12 mm stroke is used to measure the radial change in grapevine trunks over the course of 24 hours. The current precision is in increments of 12.5 microns. Based on previous research, Conesa et al. (2016) recorded a maximum daily trunk shrinkage (MDS) of up to 200 μm. While this research was conducted on significantly older grapes (11-year old drip-irrigated table grapes), the dendrometer project is starting with younger vines in greenhouses. 

### Board

A feather M0 and Adalogger Featherwing + RTC are used to store data collected by a linear potentiometer. Every 5 minutes a sample is collected by the sensor. When three samples have been stored, the average is taken and then written to the micro SD card, so that there will be one data point every 15 minutes. 

### Mechanical Structure

The frame was designed using Autodesk Fusion 360 and printed on Fusion3 F410 printer. Brass M2 Heat inserts provide hold for the screws and 30 mm long steel socket head screws are used to 

![](https://user-images.githubusercontent.com/43661519/63887283-4feec600-c991-11e9-91b6-2835ca75be49.jpg)<!--- {{ :dendrometer_prototype_1.jpg?300|}} -->

## Citations


Conesa, M. R., Torres, R., Domingo, R., Navarro, H., Soto, F., & Pérez-Pastor, A. (2016). Maximum daily trunk shrinkage and stem water potential reference equations for irrigation scheduling in table grapes. Elsevier. Retrieved July 22, 2019.
