# Dendrometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer-Updates) | [Github](https://github.com/OPEnSLab-OSU/Dendrometer)

***Changes are actively being made, check updates for current progress***

## Overview of Novel Linear Magnetic Sensor Design
The dendrometer is a low-cost system to measure diurnal changes in diameter of plant stems or vines; the OPEnS dendrometer is tailored for grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/100190255-b4ede000-2ea2-11eb-8083-da8f9961c015.jpg" width="650">   
</p>

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 25 and 50 mm. 

| Specification  | Accuracy Range |  | Full Range |  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  | **Metric** | **Value**| **Metric** | **Value** | 
| Senses Linear Motion   | µm  | 0.5 | cm | 0-1.5 |
| Senses Ambient Temperature |	℃ | 0.3 | ℃ | -40-125 |
| Senses Humidity | % | 3 | %RH | 20-80 |
| Data Collection Frequency | Seconds | 1 | Minutes | 15 |
| Fits Grapevines around Stem Diameter |  |  | mm | 25-40 | 
| Battery life (2000mAh)	|  |  | Months  | 9 |
| Low Cost |  |  | $ | <300 |
| Logs Data to SD |  |  | Time | date/hour/min |		
| SD and USB are easily accessible |		
| Removable for winter time |

## Hardware in Context
Understanding the water stress that crops are experiencing provides valuable information regarding plant development and gives feedback that can assist in more effective irrigation schedules. Water scarcity in regions common for fruit production, coupled with an increasing world population makes the use of precise irrigation techniques in orchards unavoidable [2]. Past research indicates a tendency to over-irrigate early in the season, when water supplies are plentiful, leading to enhanced drought in later months and sacrificing overall crop health. Continuous measurements of plant water stress can conserve water, leading to healthier crops and sustaining essential ecosystems. This increased robustness can have long-lasting effects on the overall well-being of agricultural areas. 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/100190178-8a9c2280-2ea2-11eb-82f5-c45278c9ce0e.JPG" width="600">   
</p>

_Figure 1: Shows general pattern of diurnal fluctuations in plant stems. Expected Maximum Daily Shrinkage (MDS) in grapevines is around 200um._

### Board
A Feather M0 Wifi board and Hypnos board are used to store data collected by linear magnetic sensor. Every 15 minutes, 16 samples are collected by the sensor. The average of these samples are then written to the micro SD card so there is one data point every 15 minutes. 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/46464630/78180597-dd0e6780-7417-11ea-8ff3-22815db0bc02.jpg" width="600">   
</p>

### Mechanical Structure - Version 2 
The frame was built using carbon fiber planks and the magnet is held in place with a tension spring. The mount securing the magnet to the spring is also made of carbon fiber. The magnet moves relative to the side of the vine opposite of where the dendrometer is primarily mounted; this movement corresponds to diurnal fluctuations of the grapevine and is tracked using the magnet/AS5311 sensor.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/105966162-267c1300-6039-11eb-8e5a-597ac4b57150.png" width="700">   
</p>

## Outcomes
### Deployment at Woodhall III Vineyards (Alpine, OR)
Two dendrometers were deployed simultaneously at an OSU research facility for 10 days starting October 3, 2020. One dendrometer was implemented on an 11-year old vine with Merlot grapes. The other was installed nearby on a Pyrex graduated cylinder (known to have no thermal expansion) to evaluate potential temperature dependency present in dendrometer data. 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/105965604-7c9c8680-6038-11eb-930b-945c9fb7ac8f.png" width="700">   
</p>

_Displacement is recorded as a distance from initial position._

Results from Woodhall Vineyard Deployment:
* Consistently tracking daily stem diameter changes of approximately 150-200µm
* Device is mostly insensitive to temperature fluctuations
  * Maximum 30µm recorded movement per day on Pyrex cylinder

Note: There are some initial jumps in displacement from the Dendrometer on Pyrex; the source of these jumps has not been identified. However, the measurements seem to stabilize after about 1.5 days. Additionally, gaps in the data exist from removed data values. At times, the Dendrometer recorded a serial position that did not reflect true position, which was evident because the data would jump to the beginning or end of the serial values (either 0 or 4095). To reduce noise in the graph, these values were removed. 

### Sensor Validation
**Temperature Dependency**

The new sensor that this design is integrating is an extremely high-resolution magnetic linear sensor, the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf). According to its data sheet, along with rough in lab testing, this linear sensor is able to precisely measure linear movement with a resolution of up to ~488nm. Contrast this to the previous design, which utilized a 3048L linear potentiometer and had a precision of ~12.5 microns.

Additionally, tests have indicated that the previous design had a serious temperature dependency that resulted in inaccurate readings that prevent it from being deploy-able. In response to that, lab tests were conducted with the new sensor with temperatures ranging up to 42 degrees Celsius. The results demonstrate that this magnetic sensor has an error of ~.002% within this temperature range. As can be seen in the chart below, with fluctuating temperatures and humidity, the magnetic sensor is able to output a consistent value.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/106110218-4a099100-60ff-11eb-9895-611c672e3756.jpg" width="700">   
</p>

Contrast that to tests performed with the previous potentiometer design, where a slight fluctuation in temperature made a significant impact on the data outputted. Furthermore, the AS5311 magnetic sensor is less than half the price of the previous potentiometer.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/46464630/78179697-7d638c80-7416-11ea-88e8-e06c0dc70443.png" width="700">   
</p>
Data from Version 1 Potentiometer Design. Temperature caused the displacement measurements to vary substantially.

**Measurement Accuracy**

The AS5311 sensor was tested for accuracy using digital calipers with 10 micron precision to move and track the motion of the magnet. The values produced by the calipers and the linear sensor were compared to ensure that the sensor was accurately recording the changing movements of the magnet. 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/84579758-9f1db000-ad85-11ea-9e18-924bd6ce7d2f.png" width="700">   
</p>

## Future
Eventually, LoRa (Long Range Communication) will enable dendrometer data to be transmitted up to 15-20km, allowing farmers and researchers to obtain information regarding the growth of their vines without physically interacting with the system.

Additionally, we are in the process of evaluating the use of a waterjet cutter for producing mechanical dendrometer components. If successful, the waterjet cutter could significantly reduce production time and improve accuracy in the machining process.

Furthermore, mechanisms for further reducing any possible interference from weather are being developed to improve the overall robustness of the design and ensure a high level of data accuracy.

## Keywords
Vineyard, Woody Plants, Arduino, Carbon Fiber, Irrigation, Water-stress indicator, Maximum daily shrinkage, Trunk growth rate

## Citations
[1] Conesa, M. R., Torres, R., Domingo, R., Navarro, H., Soto, F., & Pérez-Pastor, A. (2016). Maximum daily trunk shrinkage and stem water potential reference equations for irrigation scheduling in table grapes. Elsevier. Retrieved July 22, 2019.

[2] J.E. Fernandez and M.V. Cuevas, “Irrigation scheduling from stem diameter variations: A review,” Agricultural and Forest Meteorology, no.10, pp.136-149, Nov. 2009, doi: 10.1016/j.agrformet.2009.11.006.
