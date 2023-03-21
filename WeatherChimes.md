# WeatherChimes | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/WeatherChimes-Updates) | [Github](https://github.com/OPEnSLab-OSU/WeatherChimes)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7328528.svg)](https://doi.org/10.5281/zenodo.7328528)

Project leads: **Winnie Woo**   -  woow@oregonstate.edu | **Will Richards** - richawil@oregonstate.edu

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/143159439-cc65cfd4-8d51-4ed0-8439-64bd989775d4.png" width = "600">
<p>


## Abstract
WeatherChimes is an open-source weather monitoring and sonification system, low-cost hardware and software suite that enables near real-time access to in-situ environmental sensor data (including light, temperature, relative humidity, and soil moisture) anywhere with a WiFi internet connection. Scientists, educators, and artists alike can use this tool to obtain and interact with environmental data in new and innovative ways, as well as collaborate remotely. Transforming data collection processes of environmental sensors into Internet of Things (IoT) compatible formats opens new doors into accessing, understanding, and interacting with natural phenomena. WeatherChimes not only enables users to observe data online, but can also transform data into auditory signals and soundscapes through sonification processes or creative animations using newly-created computer applications.


| Specification |  Sensor       | Resolution   | | Accuracy      |               |Full Range     |   |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- |------------- |
|  | | **Value**|**Metric**| **Value** | **Metric**|  **Value** | **Metric**|
| Senses Ambient Temperature| SHT30| 0.01| ℃| ±0.3 | ℃| -40 - 125 |℃|
| Senses Humidity |SHT30| 0.015|%RH| ±3|%RH|  0 - 100 |%RH|
| Senses Volumetric Water Content (VWC) |GS3| ±3 |%| ±3|% | 0 - 100|%|
| Senses Electrical Conductivity |GS3| ±0.03 |%| ±10| % |0 - 23 |dS/m|
| Senses Luminosity | TSL2591||||| 188 - 8.8*10<sup>10</sup>|uLux |
| Senses Pressure   |MS580302|30 - 110|kPa|±0.15|kPa
| 6 Watt Solar Panel|        |||||||
| Data Collection Frequency | |  | | ||15| Minutes|
| Battery life (10050 mAh)	|  |  |||| 27.32 | Days|
| Project Cost |  |  |  |||<800 | $|
| Logs Data to SD |  |  | | ||Time | date/hour/min |	
| SD and USB are easily accessible |		




## Hardware In Context
Each *Chime* can measure soil moisture, soil electrical conductivity, and soil temperature (Meter GS3); air temperature and humidity (SHT31/SHT30); and solar luminosity (TSL2591), and log data at user defined intervals to the cloud database: MongoDB. Beyond the sensors used in this paper, the *Chime* is capable of using a variety of analog, digital, I2C, SDI-12, and other serial sensors via footprints on the Printed Circuit Board (PCB) detailed in the sections below. While many other sensors like rainfall, air quality, and wind direction could have been chosen, we selected the current combination of sensors to cover a proof of concept with broad applications using only a few sensors to start. The Chime can operate for up to 27 days on a battery capacity of 10050 mAh with a logging period of every ten minutes. The logging period is arbitrary and can be adjusted to accommodate any power requirements. The total operation duration of the system can be lengthened significantly with the addition of a solar panel and better power management, which we hope to achieve in the next iteration. In this proof of concept, we present the IoT hardware and software system as well as examples of data sonification and visualization tools, like the software platform Max8 by Cycling74. 
\
The sonification of weather data could allow researchers to detect new patterns and structures, particularly those that emerge over time. Using sound to translate environmental data could highlight aspects of the data not readily apparent from visualizations. However, it could also be done for aesthetic purposes, something as complex and unpredictable as weather can produce compelling compositions. 
\
[Weather Works](https://www.icad.org/Proceedings/2004/Polli2004.pdf) [1], by environmental artist and writer Andrea Polli, was a storm sonification project, and is a great example of sonification in action. The 2004 study took meteorological data, such as atmospheric pressure, temperature, and humidity, from storms on the East Coast and created a model of the conditions at various elevations. The framework of this project in regards to its sonification of meteorological data is similar to WeatherChimes, but the technology that was used to acquire the sonified data set was not something that could be feasibly replicated by the average user. WeatherChimes strives to bridge the gap between high-level scientific data collection and user-friendly, creative platforms. Providing intentionally designed tools for seamless functionality with the WeatherChimes project, via the use of MongoDB and Max8 applications, allows individuals to jump into the creative process for which this device was designed.
\
The WeatherChimes device produced at the OPEnS Lab aims to translate environmental data into an audible signal that gives us insight into natural phenomena like ambient light, music, sound, and projections in an engaging, and aesthetically pleasing way. Data is streamed in real time via a local server to MongoDB, an online database. Computer applications can subscribe to these data stream feeds and translate into musical, visual, and other artistic representations of the environment. 




## Hardware Description
**Version 1**
\
The Pelican case has two holes drilled on the side to accommodate for the PG7 cable glands and waterproof cable set. This allows for the [SHT30](https://www.adafruit.com/product/4099) and [GS3](http://library.metergroup.com/Manuals/20429_GS3_Web.pdf) sensor to be swapped out easily. Inside the case, a custom base plate made from 1/8" acrylic sheet holds the Featherwing doubler, TSL2591 and battery securely in place. A Feather M0 WiFi and [Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) v3.2 board are used to store data collected by a light sensor (TSL2591), temperature & humidity sensor (SHT30) and soil moisture sensor (Meter GS3). A v3.2 Hypnos must be used because the pin 10 for SD functionality does not interfere with the SDI pin 11, as well as turn peripherals on and off to preserve power, wake up at intervals using the embedded DS3231 RTC, transmit data via WiFi and store data onboard a microSD card.

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/168912400-d5cba36d-2503-4fcb-b135-b2932a9f886b.png" width = "400">
<p>

<p align = "center">
Figure 1: WeatherChimes v1 PCB with footprints for analog, digital, I2C, SDI-12, and other serial sensors
</p>

 Other I2C and SDI12 sensors may also be connected as long as there is relevant code to handle requesting data on the Feather M0. There are footprints for other components included on the PCB for future utility including a push button, audio jack, and 3-pin JST receptacles for analog signals. These are not used in this version of the project.



**Version 2**
\
With the next iteration of WeatherChimes, the use of components such as the [SARA-R4 4G board](https://www.sparkfun.com/products/14997) for 4G cellular connectivity, solar charger and 6 Watt solar panel is implemented.

<p>&nbsp;</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/86391366/211128052-06c3cc1f-2016-45e7-a550-5e60b2416697.png" width="400" >
  <img src="https://user-images.githubusercontent.com/86391366/196842799-3aeaa9b8-f0f1-409d-9717-922774ac002a.png" width="400" > 
</p>
<p align="center">
Figure 2: WeatherChimes PCB with footprints for solar charger, pressure sensor and LTE board / Fully built WeatherChimes device 
<p>

**Version 3**
\
The size of the PCB was changed, with the solar charger footprint integrated directly on the PCB as well as moving the standoffs for the TSL2591 from the base plate to the PCB. By consolidating the size of our PCB, the Pelican 1050 can be used instead of the Pelican 1060. Screw terminals replaced the JST connectors for better mechanical reliability. 
<p>&nbsp;</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/86391366/221718868-eac888cc-2eb4-45fa-b0db-c01b8a32234e.png" width="400" >
</p>


## Electronics

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/210273450-46d1da98-d1b9-467a-98f1-c0fd3ebece9b.PNG" width = "400">
<p>

<p align = "center">
Figure 3: Block diagram of WeatherChimes electronics
</p>

The most relevant features of the electronics system are the following:
* Measures soil dielectric (volumetric water content), electrical conductivity, temperature
* Measures air temperature and humidity
* Measures infrared, full spectrum, and visible light
* Saves data to SD
* Onboard RTC and power switching relays for power savings
* WiFi access to upload data to MongoDB server


## Current Draw Test
<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/167509252-332a4d7e-60e6-4997-b2ec-00b88ba90b25.png" width="600"> 
<p>

The Chime device draws 107.5 mA when initializing and 108.9 mA during WiFi. It sleeps for 10 minutes in-between data cycles and uses 14.8 mA. When running on an 10050 mA battery, the device will approximately last 27.32 days.

## State Machine Diagram

Each sample cycle is triggered by RTC alarm to wake from a low-power sleep mode, the Feather M0 requests data from each of the sensors with the Loom Measure code and formats the data according to each logging platform: comma separated for local storage on microSD and JSON for telemetry. After all sensor information has been collected and formatted, the Feather will initiate a message over WiFi to a remote MQTT (Message Queueing Telemetry Transport) broker which is being run on an OSU server. 

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/197929365-be600fcc-4041-4b7c-9415-00b3615b0d02.png" width="800"> 
<p>

<p align = "center">
Figure 4: Data-flow handling chart
</p>

MQTT brokers work by utilizing a publish/subscribe paradigm, this paradigm works on the basis that there are “topics” that are public to everyone viewing the broker. Users can subscribe to topics which allows them to receive a callback when new data is published to the topic. For WeatherChimes, all data messages are sent over a topic, the topic is formatted with the “Site Name”/”Device Name” + “Device Number”  to distinguish between the devices and their locations and determine the destination, i.e. collection, in the MongoDB database. Assigning a two part topic to each message allows multiple devices, even with the same name, to publish to different collections of data. 







## Outcomes
### Deployment at OPEnS Lab (November 23, 2021)
<details>
<summary>Show More</summary>
The system was programmed to wake up every 5 seconds and the data set shown below is a result of it being deployed for 193 hours. 

<p>&nbsp;</p>
<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/144148610-8a7c959e-96c6-4d61-a886-8b610ab74b9a.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: TSL2591 
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/144148905-3309e59e-26c1-4f53-b1fd-f34299dcb9a6.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: GS3 
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/144148825-3df3d794-f81b-4c52-aaee-4fd6849a9728.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: SHT31
<p>

</details>

### Deployment outside Gilmore Annex (November 24, 2021)
<details>
<summary>Show More</summary>
The system was programmed to wake up every minute and the data set shown below is a result of it being deployed for 50 hours. 

<p>&nbsp;</p>
<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/143639136-7976ca2f-2498-45f3-8d13-491d33e6dcf4.jpg" width="65%"> 
<p>
<p align="center">
Chime 2: TSL2591 
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/143921165-a2fd59f1-5866-4d63-b0ed-e41fdb823c5a.jpg" width="65%"> 
<p>
<p align="center">
Chime 2: GS3
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/143637059-9f811175-1d13-429d-bc21-74fdef5d767c.PNG" width="65%"> 
<p>
<p align="center">
Chime 2: SHT31
<p>

</details>

### Deployment at OPEnS Office (November 30, 2021)
<details>
<summary>Show More</summary>
The system was programmed to wake up every 5 seconds and the data set shown below is a result of it being deployed for 500 hours

<p>&nbsp;</p>
<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/147396317-2b4a3e1a-2319-4a0c-86d8-2c8cf2ebe05e.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: TSL2591 
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/147396337-9168ab5b-1e14-4785-a42d-3479eec8915f.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: GS3
<p>

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/147396344-e05a38dc-4887-461f-af4b-b471c3d3a7ab.jpg" width="65%"> 
<p>
<p align="center">
Chime 1: SHT31
<p>

</details>


### Deployment at Sitka Sound Science Center (November 2 - November 7, 2022)
<details>
<summary>Show More</summary>

13 units of the WeatherChimes v2.6 was shipped to Sitka Sound Science Center for the Sitka Whalefest workshop. 
<p>&nbsp;</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/86391366/199594809-f9a463c5-d705-4c47-8c60-69b75e4adbbe.png" width="450" height="300" >
  <!--- <img src="https://user-images.githubusercontent.com/86391366/199596119-78886e22-dd6c-442e-8550-49dfbf9b4ea2.jpg" width="150" height="200" > --->
  <!---<img src="https://user-images.githubusercontent.com/86391366/199596462-c6fe1bdb-1510-4f32-b1b6-c4fbed60b789.jpg" width="150" height="200"> --->
</p>
<p align="center">
Build team (left to right): Aiden Olsen, Will Richards, Winnie Woo, Luca Rianda
*Not included: Isaac Goshay and Chet Udell
<p>


<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/200969906-1f914246-270f-4ed5-b064-8a940d49e187.jpg" width="25%"> 
<p>
<p align="center">
Chime 0 installed on the south side of the Sitka Science Center
<p>

Chet Udell, a professor at Oregon State University, demonstrated WeatherChimes at the Whalefest 2022 Workshops hosted at the Sitka Sound Science Center in Sitka, Alaska on November 2nd - November 7th 2022. WeatherChimes hardware was installed on the south side of the Sitka Sound Science Center building days in advance of the workshop. [Video](https://youtu.be/Pn_51CSp9FU) of exhibits inside of the science center were collected, including the touch tanks containing star fish, anemones, and urchins was also recorded in advance. In this example, higher-value data will play a higher pitch on the scale, and lower-value data will play lower pitches. The red balance of the touch tank video (top-right) is determined by the data in the plot on the right; higher-value data increases red balance, and vice versa for lower-value data. This is one of many possible configurations for relating environmental sensor data to music and visual elements.



</details>




## Resource List
* [HardwareX Article](https://www.sciencedirect.com/science/article/pii/S2468067223000093)

* [Bill of Materials](https://docs.google.com/spreadsheets/d/1MVfcaWf-ngQtx6M30O72baVwdPBAdmcui0FpqLowZek/edit#gid=700197844)

* [Build Guide](https://docs.google.com/document/d/1GEz6TniiCkyVJEQ1pW2CY4VUsa4j7f_cYcETQBzS96c/edit?usp=sharing)

* [Power Budget](https://docs.google.com/spreadsheets/d/1JvEoA3bKAHnuwdlADwK3NVbHGGMLVKzisJuQMVjQb0Y/edit?usp=sharing)

* [PCB v2.6 Files](https://drive.google.com/drive/u/1/folders/1z8xhNTEyYCRwclVFDMOIhYSsXmt_TG_Y)

* [Audio Files](https://drive.google.com/drive/folders/1hzXO7Sh4tXNVu2spRAyJIuAItRm4qF3K?usp=share_link)

* [Loom4Max Repository](https://github.com/udellc/Loom4Max)



## Tutorials

*  [MongoDB manual](https://docs.mongodb.com/manual/)

*  [Max](https://cycling74.com/products/max)

## References
[1]  Polli, Andrea. "Atmospherics/Weather Works : A Spatialized Meteorological Data Sonification Project." Leonardo, vol. 38 no. 1, 2005, Project MUSE

