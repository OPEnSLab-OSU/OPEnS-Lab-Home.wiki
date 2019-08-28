# eDNA Sampler

## Overview

Project leads: **Kawin Pechetratanapanit** and **Bao Nguyen**

Organisms leave traces of DNA as they move through their environments. The extraction of these DNA traces is known as environmental DNA (eDNA). eDNA provides scientists and researchers a non-invasive and sensitive way to detect and quantify species. However, traditional eDNA sampling consists of manually filtering water, which is labor and cost-intensive for remote locations. Furthermore, commercialized solutions are expensive and require a field operator. This eDNA sampler project aims to provide an affordable, open-sourced, remotely deployable, fully automated, and customizable alternative. 
### Description

The eDNA Sampler can run up to 24 inline filter units with support for different conditions including pressure, time and volume limit. The pumps can deliver maximum 400mL/min of flow with solenoid valves separating each inline filter to minimize cross-contamination. At the end of each sample, the desired stabilizing solution can be injected to fully submerge the filter for long term storage. An optional river depth sensor can provide a proxy for flow to correct eDNA concentrations to allow for improved quantification of organisms. Data acquired during operation including water depth, pressure, temperature, and flow rate will be stored on microSD card as a CSV file, which allows easier data export and analysis. A web application is specially designed for the eDNA Sampler for in-field programming, real-time sensor updates, scheduling tasks, and manual operations. The full sampler is estimated to be $1900 each, with add-on river depth sensor and 10ah 12V battery.

### Objectives

*  [Depth Sensor](Depth Sensor)

*  [Inline Pressure Sensor](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Inline-Pressure-Sensor)

*  [Inline Flow Sensor](Inline Flow Sensor)

## Outcomes

We are currently working on the filter unit assembly and the electronic side of the project. More test will be performed on the system as a whole to determine the level of cross-contamination between different filter.

<!--- {{:filtermcmastercarrcheck.jpg?nolink&500 |}} {{:20190701_141619.jpg?nolink&500 |}} -->




## Resource List

*  List of resources used

*  [eDNA GitHub](https://github.com/OPEnSLab-OSU/eDNA)



## eDNA Updates

7/14/2019 eDNA New filter Update

4/30/2019 eDNA TPIC and Programming Mode Switch

The project updates can be found under the [wiki](https://github.com/OPEnSLab-OSU/eDNA/wiki) on the [eDNA](https://github.com/OPEnSLab-OSU/eDNA) page.



## Problems & Solutions

What problem we have encountered in the development of the series and the solution that we have come up with:


*  [Reducing motor noise](Motor Noise Suppressor)


*  Alcohol retention for unclogged filter

Feel free to contact the lab/developer if you have other ideas to solve, improve, or upgrade the eDNA sampler.



## Refrences



