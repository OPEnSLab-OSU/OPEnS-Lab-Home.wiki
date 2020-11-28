# PNNL Flux Tool | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/PNNL-updates) | [Github](https://github.com/OPEnSLab-OSU/PNNLFluxV1)
Project Leads: **Paul Gasper**, **Zack Pelster**, **Bradley Best**, and **Cara Walter**

Past Project Leads: **Joshua Hannah**, **Sean Sullivan**

## Overview

The PNNL (Pacific Northwest National Lab) Flux Tool project is a collaboration between PNNL and OPEnS lab to design a probe capable of measuring pressure, temperature, and electrical conductivity (EC) measurements within a streambed. Flux Tool aims to measure Darcy flux and transient pore velocity through the collection of build and fluid EC measurements. 

### Description

Flux Tool is composed of two parts: a Delrin (acetal plastic) rod with an attached spike tip, and a head unit containing the data logging electronics. The total length is 139cm. Along the rod length, 5 pressure/temperature/EC measurement pods (OsmoPod) are placed 25cm apart, starting 9cm above the spike tip. 16 ring electrodes measuring bulk EC are distributed evenly between 5-95cm relative to the spike tip. The head contains one Arduino Feather M0 board, one Hypnos v3.2 board (see https://github.com/OPEnSLab-OSU/OPEnS-Hypnos), one rod interface board, and one 3.7v lithium ion cell. Rod and head components are joined after rod installation, reducing damage to head electronics upon installation. PNNL Flux Tool V1 implemented five OsmoPod fluid EC measurements in one road, PNNL Flux Tool V2 aims to implement 16 rods in addition to 5 OsmoPods. 

### Objectives

*  5 sensors measuring pressure, temperature, and fluid EC

*  16 ring electrodes measuring bulk EC

*  EC probe range of 0.001 to 0.1 S/m

*  5 m underwater depth rating

*  6-month battery life

*  5-10 minute data collection frequency

*  Onboard SD card data storage

## Outcomes

Five OsmoPods were successfully implemented into Flux Tool, and a complete prototype Flux Tool was deployed at the Hanford Site in Richland, WA, on 9/17/20. Previous lab tested had shown accurate temperature, pressure, and EC readings, however, the accumulation of condensation within the head resulted in data collection ending prematurely. Collected data shows inconsistency of results. 

## Future

The revision phase consists of improving waterproofing of head electronics, developing reliable means of sealing rod body with flown epoxy, improving installation process through development of refined installation procedure and improved probe shape, revised assembly process, and implementation of 16 ring electrodes and the necessary Wenner measurement scheme. OsmoPod will also be updated to operate on a four-wire measurement design implementing the Wenner measurement scheme. To reduce design complexity, communication between modules within the rod will operate on a bus-switching architecture, dramatically reducing the number of soldered connections upon assembly and therefore the defect probability.

Possible revisions that could be done with the project include implementing LoRa for wireless data transmission and the creation of a device to easily extract the probe from the riverbed. Communication between rods and designated receiver was considered for the purpose of mapping fluid conductivity in 3D. 

## Resource List

*  [Soil Resistivity](https://en.wikipedia.org/wiki/Soil_resistivity)

*  [Conductivity (electrolytic)](https://en.wikipedia.org/wiki/Conductivity_(electrolytic))

*  [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)

<!-- ### Tutorials

<!-- *  Tutorials helpful for the project

*  ex. [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather) -->

## Keywords

PNNL, Pressure, Temperature, EC, Flux, Probe

<!-- ## References

<!-- *  Example

*  *Mariotte, E. (1679). Essais de Physique : ou Mémoires pour servir à la science des choses naturelles, Paris.* -->
