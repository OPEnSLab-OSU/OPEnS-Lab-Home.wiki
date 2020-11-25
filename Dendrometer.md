# Dendrometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer-Updates) | [Github](https://github.com/OPEnSLab-OSU/Dendrometer)

***Changes are actively being made, check updates for current progress***

## Overview of Novel Linear Magnetic Sensor Design
The dendrometer is a low-cost system to measure diurnal changes of plant stems or vines; the OPEnS dendrometer is tailored for grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSSa1G5RXpA7uS5ru9Dg8P958dC_NdkULbdM-to_sE5GN_vQlIn&usqp=CAU)<!--- {{ :assembly_1_pic2.png?400|}} -->

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 25 and 50 mm. 

## Project Description
Understanding plant response to water deficit not only provides valuable information regarding plant physiology, but can inform decision support systems that assist producers in more effective irrigation management. The OPEnS dendrometer will help improve irrigation management methods by providing continuous, accurate, and precise measurements of plant water status. The refinement of this technology is crucial for conserving valuable freshwater resources, and advancing agriculture towards a more sustainable future.

### Sensor
The new sensor that this design is integrating is an extremely high-resolution magnetic linear sensor, the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf). According to its data sheet, along with rough in lab testing, this linear sensor is able to precisely measure linear movement with a resolution of up to ~488nm. Contrast this to the previous design, which utilized a 3048L linear potentiometer and had a precision of ~12.5 microns.

Additionally, tests have indicated that the previous design had a serious temperature dependency that resulted in inaccurate readings that prevent it from being deploy-able. In response to that, lab tests were conducted with the new sensor with temperatures ranging up to 42 degrees Celsius. The results demonstrate that this magnetic sensor has an error of ~.002% within this temperature range. As can be seen in the chart below, with fluctuating temperatures and humidity, the magnetic sensor is able to output a consistent value.

![chart](https://user-images.githubusercontent.com/46464630/78179510-29f13e80-7416-11ea-9265-a8bdfa15eb1f.png)

Contrast that to tests performed with the previous potentiometer design, where a slight fluctuation in temperature made a significant impact ton he data outputted. Furthermore, the AS5311 magnetic sensor is less than half the price of the previous potentiometer.

![chart (1)](https://user-images.githubusercontent.com/46464630/78179697-7d638c80-7416-11ea-88e8-e06c0dc70443.png)

### Board
A Feather M0 Wifi board and Hypnos board are used to store data collected by linear magnetic sensor. Every 15 minutes, 16 samples are collected by the sensor. The average of these samples are then written to the micro SD card so there is one data point every 15 minutes. 

![download](https://user-images.githubusercontent.com/46464630/78180597-dd0e6780-7417-11ea-8ff3-22815db0bc02.jpg)

### Mechanical Structure - Version 2 
The frame was built using carbon fiber planks and the magnet is held in place with a tension spring. The mount securing the magnet to the spring is also made of carbon fiber. The magnet moves relative to the side of the vine opposite of where the dendrometer is primarily mounted; this movement corresponds to diurnal fluctuations of the grapevine and is tracked using the magnet/AS5311 sensor.


## Outcomes
### Deployment at Woodhall III Vineyards (Alpine, OR)
Two dendrometers were deployed simultaneously at an OSU research facility for 10 days starting October 3, 2020. One dendrometer was implemented on an 11-year old vine with Merlot grapes. The other was installed nearby on a Pyrex graduated cylinder (known to have no thermal expansion) to evaluate potential temperature dependency present in dendrometer data. 

Results:
* Consistently tracking daily stem diameter changes of approximately 150-200µm
* Slight drift over time
* Device is mostly insensitive to temperature fluctuations - maximum 30µm recorded movement per day on Pyrex cylinder

### Sensor Validation
The AS5311 sensor was tested for accuracy using digital calipers with 10 micron precision to move and track the motion of the magnet. The values produced by the calipers and the linear sensor were compared to ensure that the sensor was accurately recording the changing movements of the magnet. 
![image](https://user-images.githubusercontent.com/63613841/84579758-9f1db000-ad85-11ea-9e18-924bd6ce7d2f.png)  

## Future
Eventually, LoRa (Long Range Communication) will enable dendrometer data to be transmitted up to 15-20km, allowing farmers and researchers to obtain information regarding the growth of their vines without physically interacting with the system.

Additionally, we are in the process of evaluating the use of a waterjet cutter for producing mechanical dendrometer components. If successful, the waterjet cutter could significantly reduce production time and improve accuracy in the machining process.

Furthermore, mechanisms for further reducing any possible interference from weather are being developed to improve the overall robustness of the design and ensure a high level of data accuracy.

## Keywords
Vineyard, Woody Plants, Arduino, Carbon Fiber, Irrigation, Water-stress indicator, Maximum daily shrinkage, Trunk growth rate

## Citations
Conesa, M. R., Torres, R., Domingo, R., Navarro, H., Soto, F., & Pérez-Pastor, A. (2016). Maximum daily trunk shrinkage and stem water potential reference equations for irrigation scheduling in table grapes. Elsevier. Retrieved July 22, 2019.

J.E. Fernandez and M.V. Cuevas, “Irrigation scheduling from stem diameter variations: A review,” Agricultural and Forest Meteorology, no.10, pp.136-149, Nov. 2009, doi: 10.1016/j.agrformet.2009.11.006.
