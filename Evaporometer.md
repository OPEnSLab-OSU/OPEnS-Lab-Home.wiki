# Evaporometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) | [Github](https://github.com/OPEnSLab-OSU/Evaporometer)

**Electrical**: Gurpreet Singh\
**Mechanical**: Emily Pannell
# Overview

The Evaporometer is an environmental sensing system that aims to create an open-source, load cell based system for collecting rainfall and evaporation data. 
<p align = "center">
<img width = "750" src = "https://user-images.githubusercontent.com/43661519/63888644-40bd4780-c994-11e9-8a5e-24c6dabd4350.png">

## Description

The Evaporometer system is housed in a custom 3D printed case and runs on 3.7V 2500mAh battery. Data collected by the system is logged onto a SD card via 
a Hypnos circuit board. All electronic circuitry is housed in the bottom part of the container and is protected from the outside elements by a weatherproofed 3D printed case. The evaporometer circuit uses a load cell to measure the weight of water in the upper collecting container which then connects to a series of filters and an amplifier in order increase the accuracy of the data collected. This data is then converted from analog to digital via an ADC circuit which transfers the data to a Feather M0 wifi and the Hypnos board for data logging. Eventually, LoRa radio connectivity will be put back into to the system to allow for remote transfer from the sensing station to a receiving collector hub.

The Evaporometer LITE is a variation of the Evaporometer, which measures only rain and evaporation rates. It is designed to connect with another hub. For lab and field testing purposes, a feather M0 and a FeatherWing RTC + SD were used to record results. 

<p align="center">
<img width = "500" src = "https://github.com/pannelle640/opensimages/blob/main/IMG_3708.jpg"> <img width = "500" src = "https://github.com/pannelle640/opensimages/blob/main/IMG_3709.jpg">

## Expected Operating Conditions
The evaporometer is expected to operate under a variety of conditions, but is most likely going to be sent to and operated in the highly variable equatorial climate of Kenya. As such, the evaporometer is going to be tested for temperature dependency and variance and calibrated to maintain accurate values under a variety of temperature and humidity conditions.

## Target Specs Table (in progress)

## Timeline
TBD

## Additional Logistics
_Bill of Materials (Work in Progress)_
_Inventory (Work in Progress)_
_Power Budget (Work in Progress)_

## Current Work
The Evaporometer team is currently working on updating the mechanical design of the evaporometer (new materials, etc.) and integrating solar power into the system.

# Outcomes (2019 Version)

### May 8th - May 10th, 2019

Evaporometer LITEs #3, #7, #10, and #11 were set up outside the south-facing wall of the OPEnS Lab. The Evap LITES were sitting outside of a south-facing wall, with two trees southwest of the location of set up. Around 300 grams of water were added to evaporometer LITE #3 for 20 minutes. Around 450 grams of water was added to #11 also for 20 minutes, one day into the test. No water was added to evaporometer #10 and #7. The evaporometer LITEs were allowed to sit for two days, from May 8th at 11 am to May 10th, at 2:30 pm. 

![](https://github.com/pannelle640/opensimages/blob/main/63888875-aa3d5600-c994-11e9-92e2-d531641f615a.png) ![](https://github.com/pannelle640/opensimages/blob/main/63888947-d35de680-c994-11e9-9e6e-d78fc0bcae28.png)
![](https://github.com/pannelle640/opensimages/blob/main/63888989-eb356a80-c994-11e9-8a4f-0b3be5032965.png)![](https://github.com/pannelle640/opensimages/blob/main/63889040-0902cf80-c995-11e9-9231-8ae34a2d43b9.png)

As seen in the graphs, there is significant oscillation appearing in the data even for #10, an empty evaporometer. The oscillation is more visible in #10 because of the smaller scale for the graph.

### May 15th - June 7th, 2019
A more extended test was conducted in order to determine how the Evaporometer LITEs would hold up under the weather conditions. The Evaporometer LITEs in trial two were sitting west of a wall and had trees providing shade on all sides. No water was artificially added to the evaporometer LITEs. The trends in the data are all from naturally occurring rain and evaporation. Evaporometer LITE #5 and Evaporometer LITE #7 were set up outside the OPEnS Lab on the west-facing side.

![](https://github.com/pannelle640/opensimages/blob/main/63889083-22a41700-c995-11e9-84a3-ad49fa1459b9.png)

### July 10th - July 15th, 2019
In addition to recording the raw ADC value, this test was set up to record specific voltages at different points in the circuit so that the trends could be compared. The goal of the test was to narrow down the point(s) at which temperature dependencies were affecting the output. Values were taken over the course of 5 days and processed in excel to produce the following graphs.

![](https://github.com/pannelle640/opensimages/blob/main/63889214-626afe80-c995-11e9-9fc3-2e86f5ae9099.jpg)

# Future
OPEnS is currently working on updating the Evaporometer circuitry and program in order to correct issues related to noise, load cell quality, and other such environmental factors. In the future, the goal is to reinstate LoRa transmission of data and to achieve accuracy goals while maintaining the low-cost nature of the project.
