# Project Name | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/COVIDSampler-Updates) | [Github](https://github.com/OPEnSLab-OSU/SingleSampler)
Project Leads: Hadi Al-Agele, Bao Nguyen, Liam Zimmermann, and Gurpreet Singh

## Overview

What if you could tell if an area was exposed to COVID19 well before symptomatic people report to a hospital for testing? Analyzing sewage water for pathogens like the COVID19 virus could enable early detection of infected areas. Samples are usually taken from one location over one day, then combined before testing. However, manual sampling is a labor-intensive task and makes it difficult to increase the number of sampling locations. In response to the rising demand for wastewater testing, the OPEnS Lab at OSU has developed a water sampler using open-source hardware/software and off-the-shelf components for rapid assembly. The COVID Sampler aims to provide a fully automated composite sampler. The system is equipped with a 3L container, a lightweight frame, and a battery that can last multiple sampling days. We designed the sampler to fit into a regular manhole for better concealment and security. 

![COVIDSampler_front_top_combo](https://user-images.githubusercontent.com/11322073/100800316-4a293100-33db-11eb-998a-d0c8be86127d.png)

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

![COVIDSampler_top separate](https://user-images.githubusercontent.com/11322073/100800436-75138500-33db-11eb-8764-93b4a7f148bf.png)

2. Battery, pump motor, attachments: Underside of acrylic disc showing pump motor, battery, load cell with a hook for the bag, pressure sensor, and valve connections.

![COVIDSampler_underside_labeled](https://user-images.githubusercontent.com/11322073/100800486-85c3fb00-33db-11eb-8615-c5c4342b2f1e.png) 

3. Sample (left) Ice (right)

![COVIDSampler_empty](https://user-images.githubusercontent.com/11322073/100800272-3b427e80-33db-11eb-883a-1d02ffa36223.png)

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
![COVIDSampler_electronics_system](https://user-images.githubusercontent.com/11322073/100800229-2665eb00-33db-11eb-8337-497afc627606.png)

### Software, Usage

#### Operational state machine
![COVIDSampler_operational_state_machine](https://user-images.githubusercontent.com/11322073/100800375-64fba580-33db-11eb-9489-a09d60416928.png)

#### Button interface

* Run
  * Pre-set sequence with weight and pressure based stopping criteria
* Clean
  * Pre-set sequence with time based stopping criteria

#### Serial interface

* Arduino based interaction for changing time, pressure, and weight thresholds

## Future
* Sampler Pressure Tare
  
  The code:
  The new state will be right after set up, called tare pressure using a lambda in setcondition(), which is run every update, we will: wait 40 seconds 
  (max time for water to reach the pump in the flush state) than for ~20 average the pressure every update and get a new pressure value then, using that, 
  we will create a range (for example max = avg_pressure + 50mBar, min = avg_pressure - 50mBar) to use during the samples. The machine will then run as 
  normal. We will need empirical testing to find a reasonable range - unless we want to use the range found in the tare state, but that has potential for 
  error (for example, an extreme 1 frame pressure spike that would otherwise be skipped over by normal pressure noise-canceling logic would be registered 
  as a  maximum or minimum). This empirical testing can be done simultaneously to development. After this, we would want to test the machine.

* Add a lift system to the Covid Sampler
  
  In the current version of Covid Sampler, it is hard for the user to change the bag and the battery. For the second version, we are adding a lift 
  system to the Covid Sampler so that one person can easily change the bag without having to hold up the whole system.
  
  ![Lift System 2](https://i.ibb.co/4NkBf4X/Lift-System1.jpg)
  ![Lift System 2](https://i.ibb.co/89rSHjh/Lift-System2.jpg)
* Improve manufacturability
* Higher accuracy reading in loadcell
* Reduce pump pulsation
* Deep sleep code for longer deployment

## Resource List

* [Bill of Materials](https://docs.google.com/spreadsheets/d/1A4wVjXk7ajEdqRW4KA_7IjkSnRmmeGCj1bDFF8HqeQc/edit#gid=0)
* [Bill of Electronic Component's](https://docs.google.com/spreadsheets/d/1_x6gV2RmXj6bRAi1T07jQfRvMCb5-UUOdgalYJ7d_pU/edit#gid=0)
* [Quick start guide](https://docs.google.com/document/d/1ZD09mKggdMEbBrxTypCKNG2dzLxJIquLO6VnpD-IWb8/edit)
* [Single Sampler Info Sheet](https://docs.google.com/document/d/13y3t-bIpsMumDjlDg-aN1g_fTpepajRzCWrgx0rnNZU/edit#heading=h.o6554n5eunqf)
* [Covid Sampler Video Demonstration](https://drive.google.com/drive/u/0/folders/1u5S3OCk5vBrjzzduLD4mDafwhwkTKiDT)
* [Lab Test Results](https://docs.google.com/spreadsheets/d/1wzMl-CMTXuleIIsSEhqjV-Ckboy-pMZP/edit#gid=1812762254)
* [How to Change Covid Sampler Parameters with Arduino IDE](https://drive.google.com/drive/u/0/folders/1ppzIZYRPWstKruFJ-rZ_z--GYjzM8LlG)
* [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)
* [OPEnSampler Github Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/OPEnSampler)
* [eDNA Sampler Github Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-Sampler)
* https://github.com/alageleh/Fusion360/blob/main/pressure%20sensor1.stl
* [Covid Sampler Poster](https://drive.google.com/drive/u/1/folders/1husI4-CGYoRy851VWcAV5a9G3E2p_UxJ)