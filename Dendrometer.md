# Dendrometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer-Updates) | [Github](https://github.com/OPEnSLab-OSU/Dendrometer)

***Changes are actively being made, check updates for current progress***

## Overview of Novel Linear Magnetic Sensor Design
The dendrometer is a low-cost system to measure diurnal changes in diameter of plant stems or vines; the OPEnS dendrometer is tailored for grapevines. Measurements of daily fluctuations in trunk size can be used to determine the amount of water stress a plant is under, as well as predict veraison of the fruit.

![MDS Fernandez](https://user-images.githubusercontent.com/63613841/100190178-8a9c2280-2ea2-11eb-82f5-c45278c9ce0e.JPG)

_Figure 1: Shows general pattern of diurnal fluctuations in plant stems. Expected Maximum Daily Shrinkage (MDS) in grapevines is around 200um._

Working with Dr. Alexander Levin, the base modular system is being developed to measure the radial trunk fluctuations for a grapevine with a diameter between 25 and 50 mm. 

| Specification  | Accuracy Range | -- | Full Range | -- |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| -- | Metric | Value| Metric | Value | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Senses Linear Motion   | µm  | 0.5 | cm | 0-1.5 |
| Senses Ambient Temperature |	℃ | 1 | ℃ | 0-45 |
| Fits Grapevines around Stem Diameter | -- | -- | mm | 25-40 | 
| Battery life	| -- | -- | Months  | 9 |
| Data Collection Frequency | Sec | 1 |	Min | 15 |
| Low Cost | --	| -- | $ | <300 |
| Logs Data to SD | time | date/hour |		
| SD and USB are easily accessible |		
| Removable for winter time |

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

![Dendrometer Model Capture](https://user-images.githubusercontent.com/63613841/100190272-bfa87500-2ea2-11eb-9a59-3aa831e8330a.JPG)

## Outcomes
### Deployment at Woodhall III Vineyards (Alpine, OR)
Two dendrometers were deployed simultaneously at an OSU research facility for 10 days starting October 3, 2020. One dendrometer was implemented on an 11-year old vine with Merlot grapes. The other was installed nearby on a Pyrex graduated cylinder (known to have no thermal expansion) to evaluate potential temperature dependency present in dendrometer data. 
![WoodhallDataPlot](https://user-images.githubusercontent.com/63613841/100190216-a0a9e300-2ea2-11eb-8d91-7fe99510e9b7.jpg)
_Displacement is recorded as a distance from initial position._

![WoodhallTempTestPlot](https://user-images.githubusercontent.com/63613841/100190224-a4d60080-2ea2-11eb-855c-3ed11693e12b.jpg)
Results:
* Consistently tracking daily stem diameter changes of approximately 150-200µm
* Slight drift over time
* Device is mostly insensitive to temperature fluctuations - maximum 30µm recorded movement per day on Pyrex cylinder

![Woodhall3-cropped](https://user-images.githubusercontent.com/63613841/100190255-b4ede000-2ea2-11eb-8083-da8f9961c015.jpg)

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
