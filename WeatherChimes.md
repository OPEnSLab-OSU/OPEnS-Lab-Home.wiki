# WeatherChimes | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/update-template) | [Github](https://github.com/OPEnSLab-OSU/WeatherChimes)
Project leads: **Winnie Woo**   -  woow@oregonstate.edu  |  **Rij Dorfman**   -  dorfmanr@oregonstate.edu@oregonstate.edu | **Carter Peene** - peener@oregonstate.edu

<p align="center">
<img src="https://user-images.githubusercontent.com/44516223/134250524-097c0fb9-f07d-41c9-a773-49bbf0047ae9.png" width = "550">
<p>

## Flow Chart of Data
<p align="center">
<img src="https://user-images.githubusercontent.com/44516223/134070618-015b09d8-83c5-4a15-a480-e0deb71371de.jpg" width="550"> 
<p>

## Abstract
WeatherChimes is an Internet of Things (IoT) project that uses Loom from the OPEnS lab to send weather data from an Arduino Feather M0 to Max. Much like how a wind chime converts wind information into sound, WeatherChimes strives to use a variety of weather sensors to gather data and then process that information into media like generative music and visual art for users. 


## Hardware In Context
_A short description of the hardware, putting into context of similar open hardware and proprietary equipment in the field._
* _Why do we need this invention?_
* _What problem is solved?  Why is it a problem?_
* _Past solutions?  Why were they inadequate?_
* _My idea for a solution.  Why it is better._
* _Why it is worth pursuing._
* _Specific objectives: How I am going to do it._

## Hardware Description

_Describe the hardware, highlighting the customization rather than the steps of the procedure. Highlight how it differs/which advantage it offers over pre-existing methods. For example, how could this hardware: be compared to other hardware in terms of cost or ease of use, be used in the development of further designs in a particular area, and so on. Add 3-5 bulleted points to broadly explain to other researchers how the hardware could be potentially useful to them, for either standard or novel laboratory tasks, inside or outside of the original user community._

* _Hierarchical: big picture to details_
* _Overview: major parts & functions_
* _Integration: how does it work (diagram of logic, steps, material flow, …?)_
* _Parts, sub-parts, sub-sub-parts in logical order_
* _Clear, informative headings that map where each detail is in the bigger picture_

## Electronics
A Feather M0 WiFi and [Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) board are used to store data collected by a light sensor (TSL2591), temperature & humidity sensor (SHT30) and soil moisture sensor (Meter GS3). The samples collected by the sensors are written to the micro SD card. 

## State Machine Diagram
<p align="center">
<img src="" width="550"> 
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

* Operating Instructions

*  ex. [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)

### Tutorials

*  [MongoDB manual](https://docs.mongodb.com/manual/)

*  [Max](https://cycling74.com/products/max)

## References

*  Example

*  *Mariotte, E. (1679). Essais de Physique : ou Mémoires pour servir à la science des choses naturelles, Paris.*
