# Project Name | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/COVIDSampler-Updates) | [Github](https://github.com/OPEnSLab-OSU/)
Project Leads: Hadi Al-Agele, Bao Nguyen, Liam Zimmermann

## Overview

What if you could tell if an area was exposed to COVID19 well before symptomatic people report to a hospital for testing? Analyzing sewage water for pathogens like the COVID19 virus could enable early detection of infected areas. Samples are usually taken from one location over one day, then combined before testing. However, manual sampling is a labor-intensive task and makes it difficult to increase the number of sampling locations. In response to the rising demand for wastewater testing, the OPEnS Lab at OSU has developed a water sampler using open-source hardware/software and off-the-shelf components for rapid assembly. The COVID Sampler aims to provide a fully automated composite sampler. The system is equipped with a 3L container, a lightweight frame, and a battery that can last multiple sampling days. We designed the sampler to fit into a regular manhole for better concealment and security. 

![COVIDSampler](https://oregonstate.box.com/s/zqxkn5slsgchmqy1gwk7y4as1uzqv3x7)

### Objectives

*  Automatic sampling from sewer manholes for COVID-19 sampling

## Outcomes

### Specifications

* Outside diameter less than 0.5 m
* 1/4" ID PVC tubing minimum throughout the machine
* 12V system works with any 12V  battery
* 24 samples on one 12V 10Ah Lead-acid battery with 5m of head
* Max lift is 5m of head
* Non-contact method (weight) for setting quantity for each sample
* Composite sample of up to 3 L into a bag
* Inlet pressure monitored for clogging and to ensure sampling liquid not air
* Two valves: one for flushing, one for sampling
* Two buttons: one for cleaning, one for operation
* LED for feedback to user

### System Layout

The interior space of the COVIDSampler is split into four sections from top to bottom:

1. Electronics: Topside acrylic disc showing elements visible when the enclosure is opened: pump, valves, electronics box.

![Electronics](https://oregonstate.box.com/s/dkflcuicvjgjbq9yk6p2gmnlo7qtf3yk)

2. Battery, pump motor, attachments: Underside of acrylic disc showing pump motor, battery, load cell with a hook for the bag, pressure sensor, and valve connections.

![Battery, pump, etc.](https://oregonstate.box.com/s/bgtekj4su3arqktlulgdd0ihdq6hdkvu) 

3. Sample (left) Ice (right)

![Bottom inside of COVIDSampler](https://oregonstate.box.com/s/o6j4g3hhwrx7yr4syoqhht7ipru9i22b)

### Description of Major Design Elements

* Loadcell Specification:
  * Range: 0 - 5kg
  * Accuracy: ± 2% full-range

* Inline Pressure Sensor Specification:
  * Range: 7.58 - 15.95 psi (absolute pressure)
  * Accuracy: ± 0.04 psi

* Data recorded to SD card:
  * Sensor logs/error for water level
  * Config file for the duration/weight limit

* Pump Specification:
  * 2 roller peristaltic
  * 6V‑24V DC
  * Flow Range: 560~3150 ml/min at 0 ft

* Valve Specification:
  * 1/2" brass motorized ball valves
  * 9-24V DC
  * Operating time: 3-5 seconds

### Overview of the electronic system

Power Module controls all of the actuators/pumps, Logic Module controls the machine state and Sensor Module collects data from peripherals.
![Electronics system](https://drive.google.com/file/d/1YfiV-LtfR5gRSQ9lLCH1s6zoxGlGtG8m/view?usp=sharing)

### Software, Usage

#### Operational state machine
![Operational State Machine](https://drive.google.com/file/d/1Yg-AAe5dFmy6DteQIQUX_CYG2CLtXlKW/view?usp=sharing)

#### Button interface

* Run
  * Pre-set sequence with weight and pressure based stopping criteria
* Clean
  * Pre-set sequence with time based stopping criteria

#### Serial interface

* Arduino based interaction for changing time, pressure, and weight thresholds

## Future

* Improve manufacturability
* Higher accuracy reading in loadcell
* Reduce pump pulsation
* Deep sleep code for longer deployment

## Resource List

* [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)
* [OPEnSampler Github Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/OPEnSampler)
* [eDNA Sampler Github Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-Sampler)
