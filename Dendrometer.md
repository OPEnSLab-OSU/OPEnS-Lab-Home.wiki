# Dendrometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer-Updates) | [Github](https://github.com/OPEnSLab-OSU/Dendrometer)

***Changes are actively being made, check updates for current progress***

## Overview of Novel Linear Magnetic Sensor Design
The dendrometer is a low-cost system to measure the diurnal change in grape trunk diameter for varying sizes of grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSSa1G5RXpA7uS5ru9Dg8P958dC_NdkULbdM-to_sE5GN_vQlIn&usqp=CAU)<!--- {{ :assembly_1_pic2.png?400|}} -->

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 25 and 50 mm. 

## Sensor Description

The new sensor that this design is integrating is an extremely high-resolution magnetic linear sensor, the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf). According to its data sheet, along with rough in lab testing, this linear sensor is able to precisely measure linear movement with a resolution of up to ~488nm. Contrast this to the previous design, which utilized a 3048L linear potentiometer and had a precision of ~12.5 microns.

Additionally, tests have indicated that the previous design had a serious temperature dependency that resulted in inaccurate readings that prevent it from being deploy-able. In response to that, lab tests were conducted with the new sensor with temperatures ranging up to 42 degrees Celsius. As a result, it has been demonstrated that this magnetic sensor has an error of ~.002% within this temperature range. As can be seen in the chart below, with fluctuating temperatures and humidity, the magnetic sensor is able to output a consistent value.

![chart](https://user-images.githubusercontent.com/46464630/78179510-29f13e80-7416-11ea-9265-a8bdfa15eb1f.png)

Contrast that to tests performed with the previous potentiometer design, where a slight fluctuation in temperature was able to significantly impact the data outputted. Furthermore, the AS5311 magnetic sensor is less than half the price of the previous potentiometer when this wiki was written.

![chart (1)](https://user-images.githubusercontent.com/46464630/78179697-7d638c80-7416-11ea-88e8-e06c0dc70443.png)


### Board

A feather M0 and Adalogger Featherwing + RTC are used to store data collected by linear magnetic sensor. Every 5 minutes a sample is collected by the sensor. When three samples have been stored, the average is taken and then written to the micro SD card as well as written to a specified Google Sheet, so that there will be one data point every 15 minutes. 

### Mechanical Structure

Since this magnetic sensor does not require direct contact, it introduces the possibility of many different design choices. Our team is currently in the process of integrating a linear magnet design.

![download](https://user-images.githubusercontent.com/46464630/78180597-dd0e6780-7417-11ea-8ff3-22815db0bc02.jpg)


## Overview of Alternative Collar Design

![](https://user-images.githubusercontent.com/43661519/63887170-08683a00-c991-11e9-92d6-e267b45d84a0.png)<!--- {{ :assembly_1_pic2.png?400|}} -->

## Description

A BOM can be found [here](https://docs.google.com/spreadsheets/d/1jLklSs2wjnokgG-9Z9Yn7B-REX7bBFcVIsDoNeyyzog/edit?usp=sharing).

### Sensor

A 3048L linear potentiometer with a 12 mm stroke is used to measure the diurnal change in grapevine trunks over the course of 24 hours. The current precision is in increments of 12.5 microns. Based on previous research, Conesa et al. (2016) recorded a maximum daily trunk shrinkage (MDS) of up to 200 μm. While this research was conducted on significantly older grapes (11-year old drip-irrigated table grapes), the dendrometer project is starting with younger vines in greenhouses. 

The sensor was tested for accuracy using digital calipers with 10 micron precision to move and track the motion of the magnet. The values produced by the calipers and the linear sensor were compared to ensure that the sensor was accurately recording the changing movements of the magnet. Small movements were produced by placing pieces of paper in series with the magnet (which was mounted to a wooden block) and removing individual pieces, theoretically producing a movement of 0.07mm each time. 

![image](https://user-images.githubusercontent.com/63613841/84579758-9f1db000-ad85-11ea-9e18-924bd6ce7d2f.png) 

### Board

A feather M0 and Adalogger Featherwing + RTC are used to store data collected by a linear potentiometer. Every 5 minutes a sample is collected by the sensor. When three samples have been stored, the average is taken and then written to the micro SD card, so that there will be one data point every 15 minutes. 

### Mechanical Structure - Version 1

The frame was designed using Autodesk Fusion 360 and printed on Fusion3 F410 printer. Brass M2 Heat inserts provide hold for the screws and 30 mm long steel socket head screws are used as well.

![](https://user-images.githubusercontent.com/43661519/63887283-4feec600-c991-11e9-91b6-2835ca75be49.jpg)<!--- {{ :dendrometer_prototype_1.jpg?300|}} -->

## Mechanical Structure - Version 2 
The frame was built using carbon fiber planks and the magnet is held in place with a tension spring. The mount securing the magnet to the spring is also made of carbon fiber. The magnet moves relative to the side of the vine opposite of where the dendrometer is primarily mounted; this movement corresponds to diurnal fluctuations of the grapevine and is tracked using the magnet/AS5311 sensor.

## Citations


Conesa, M. R., Torres, R., Domingo, R., Navarro, H., Soto, F., & Pérez-Pastor, A. (2016). Maximum daily trunk shrinkage and stem water potential reference equations for irrigation scheduling in table grapes. Elsevier. Retrieved July 22, 2019.
