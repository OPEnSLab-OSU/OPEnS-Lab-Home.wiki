# WeatherChimes | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/update-template) | [Github](https://github.com/OPEnSLab-OSU/WeatherChimes)
Project leads: **Winnie Woo**   -  woow@oregonstate.edu  |  **Carter Peene** - peener@oregonstate.edu

<p align="center">
<img src="https://user-images.githubusercontent.com/44516223/134250524-097c0fb9-f07d-41c9-a773-49bbf0047ae9.png" width = "550">
<p>


## Abstract
Wind chimes are an excellent example of something that translates an unseen environmental phenomenon into an audible signal that enables us to become more aware of the natural processes happening outside our own window that is both informative and aesthetically pleasing. One could argue that public policy’s slow response to the climate change crisis is in large part due to a lack of exposure and awareness of unseen and unheard environmental processes that occur over timescales beyond the typical human attention span. COVID social distancing has further driven us generally indoors into confined and climate-controlled spaces, further increasing this disconnect of our perception with the goings on of our neighborhood environment.
WeatherChimes seeks to make technologies that translate these unseen phenomena into real time aesthetically engaging sensory experiences like ambient light, music, sound, and projections. 


| Specification  | Accuracy Range |  | Full Range |  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|  | **Metric** | **Value**| **Metric** | **Value** | 
| Senses Ambient Temperature |	℃ |  | ℃ |  |
| Senses Humidity | % |  |  |  |
| Senses Soil Moisture | | | | |
| Data Collection Frequency | Seconds |  | Minutes |  |
| Battery life (2000mAh)	|  |  |   |  |
| Low Cost |  |  | $ |  |
| Logs Data to SD |  |  | Time | date/hour/min |		
| SD and USB are easily accessible |		
| Removable for winter time |



## Hardware In Context
The sonification of weather data could allow researchers to detect new patterns and structures, particularly those that emerge over time. Using sound to translate environmental data could highlight aspects of the data not readily apparent from visualizations. However, it could also be done for aesthetic purposes, something as complex and unpredictable as weather can produce compelling compositions. 
\
A Hubbard Brook Ecosystem study titled [WaterViz](https://hubbardbrook.org/waterviz) is a data visualization project involving hydrologic data from a watershed in New Hampshire, and generating a computer model with artistic and musical simulations of the water cycle in real time. The purpose of the project was to provide a tool for students and educators to visualize how the water cycle works in a forest and how it may be affected by human activities. 
\
Another study titled [Weather Works](https://www.icad.org/Proceedings/2004/Polli2004.pdf) by associate professor Andrea Polli is a storm sonification project. It takes meteorological data from storms on the East Coast. A model of the storm was created at different elevations, and variables like atmospheric pressure, temperature, and humidity were also recorded. The data files were then translated to spatialized sound using Max/MSP. The project aimed to create sonification of storm data that could be used in performances and provide an interactive interface for the audience. 
\
The WeatherChimes device produced at the OPEnS Lab aims to translate environmental data into an audible signal that gives us insight into natural phenomena like ambient light, music, sound, and projections in an engaging, and aesthetically pleasing way. Data is streamed in real time via a local server to MongoDB, an online database. Computer applications can subscribe to these data stream feeds and translate into musical, visual, and other artistic representations of the environment. 




## Hardware Description

The Pelican case has two holes drilled on the side to accommodate for the PG7 cable glands and waterproof cable set. This allows for the SHT30 and GS3 sensor to be swapped out easily. Inside the case, a custom base plate made from 1/8" acrylic sheet holds the Featherwing doubler, TSL2591 and battery securely in place. The JST connectors make it easy to connect and disconnect the sensors 

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/138504924-28aeeb80-40d9-42a6-8cab-dbb35a9bca72.PNG" width = "500">
<p>



_Describe the hardware, highlighting the customization rather than the steps of the procedure. Highlight how it differs/which advantage it offers over pre-existing methods. For example, how could this hardware: be compared to other hardware in terms of cost or ease of use, be used in the development of further designs in a particular area, and so on. Add 3-5 bulleted points to broadly explain to other researchers how the hardware could be potentially useful to them, for either standard or novel laboratory tasks, inside or outside of the original user community._

* _Hierarchical: big picture to details_
* _Overview: major parts & functions_
* _Integration: how does it work (diagram of logic, steps, material flow, …?)_
* _Parts, sub-parts, sub-sub-parts in logical order_
* _Clear, informative headings that map where each detail is in the bigger picture_

## Electronics
A Feather M0 WiFi and [Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) board are used to store data collected by a light sensor (TSL2591), temperature & humidity sensor (SHT30) and soil moisture sensor (Meter GS3). The samples collected by the sensors are written to the micro SD card. 

<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/137554496-33c4bf7b-c897-4be8-bda0-ab3f1d4856bd.png" width="616"> 
<p>

## State Machine Diagram
<p align="center">
<img src="https://user-images.githubusercontent.com/86391366/137061672-5c477522-a024-4305-9d61-d34f3c7ce8bb.png" width="380"> 
<p>

## Validation and Characterization

_Demonstrate the operation of the hardware and characterize its performance over relevant critical metrics:_
* _Demonstrate the use of the hardware for a relevant use case._
* _If possible, characterize performance of the hardware over operational parameters._
* _Create a bulleted list that describes the capabilities (and limitations) of the hardware. For example consider descriptions of load, operation time, spin speed, coefficient of variation, accuracy, precision and etc._

## Future

This section includes the future expectations of this project.

## Resource List

* [Bill of Materials](https://docs.google.com/spreadsheets/d/1uX9fioGPlSb6EPLqSNqS9fljZabWL6rv3EGTAPcsChk/edit?usp=sharing)

* [Build Guide](https://docs.google.com/document/d/1GEz6TniiCkyVJEQ1pW2CY4VUsa4j7f_cYcETQBzS96c/edit?usp=sharing)

### Tutorials

*  [MongoDB manual](https://docs.mongodb.com/manual/)

*  [Max](https://cycling74.com/products/max)

## References

*  Example

*  *Mariotte, E. (1679). Essais de Physique : ou Mémoires pour servir à la science des choses naturelles, Paris.*
