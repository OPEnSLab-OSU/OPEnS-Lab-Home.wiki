# Cosmic Rays for Environmental Sensing (CRES) | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/CRES-updates) | [Github](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v2)
Project Leads: **Emre Akbulut**, **John Selker**, **Nick van de Giesen**

![EJ-280](https://user-images.githubusercontent.com/55994278/67985990-45e28100-fbe7-11e9-84e9-23392000199d.jpg)

## Overview

Cosmic Rays for Environmental Sensing aims to make use of the waves and subatomic particles that shower down on earth in cosmic rays, by radiation detection to obtain data about the environment. The current focuses of CRES are obtaining the snow water equivalency (SWE) through gamma ray detection, and the soil moisture content over a 100 meter radius through detecting high and low energy neutrons. These are well known techniques, however the current technologies for these methods can cost around $30,000, for example the [GMON3](https://www.campbellsci.com/gmon3-article) from Campbell science. We are currently focused on building neutron detection instruments. 

With radiation detection equipment like silicon photomultiplier emerging and replacing PMT Tubes, it is becoming easier to make cheap, compact, and robust radiation detection instruments. A silicon photomultiplier can be thought of like a photoresistor, but a diode. PMT Tubes and silicon photomultiplier are used with a scintillator, a crystal or plastic that emits light when it detects a particle or wave, to create a voltage pulse to get event counts and the intensity of the count. 

To start understanding radiation detection systems we assembled [Cosmic Watch Muon Detector](http://cosmicwatch.lns.mit.edu/about), where multiple units can be put together in a muon telescope which can be used geological mapping of things like caves, volcanoes, or finding hidden rooms of the Pyramids of Egypt. This detector costed about $250, with many spare components to use for CRES.

### Description

Cosmic rays produce a flash of particles and electromagnetic energies. When the rays reach earth’s surface they interact with matter; detection these cosmic rays reveals valuable information about the environment. 

**WATER MOLECULES IN SNOW ABSORB GAMMA RAYS**

In the mountains rocks considered non-radioactive give off constant gamma rays for the location. When snow falls on these rocks, the water molecules in the snow absorb some of the gamma rays which is exemplified in the image below.

Beer’s law is applied to calculate the maximum water content of the snow for forecasting. The equation used is: I(snow) = I(initial) × exp(α×Z). Where I is intensity of the waves, α is the attenuation coefficient, and Z is the path length or distance of the medium; which in this case Z will be the water content of the snow. With a gamma ray detector the only unknown variable we will have is the path length, so the equation is rearranged to be: Z = -ln( I(snow)/I(initial) ) × 1/α.

![gamma_ray_flux_snow_image](https://user-images.githubusercontent.com/55994278/67985907-1af82d00-fbe7-11e9-804c-a6c958572682.png)

**SOIL MOISTURE FOUND BY NEUTRON ENERGY RATIO**

Neutrons have an atomic mass of 1, and start off with a high energy level. In the air above earth neutrons collide into other subatomic particles and elements which causes them to bounce around in the atmosphere, this bouncing around is called atmospheric scattering. Due to the mass of neutrons most of their collisions are inelastic which results in little energy loss. When a neutron collides with a hydrogen atom in a water molecule, it goes from high to low energy; this is called thermalization. Hydrogen causes energy loss to the neutron is because it also has an atomic mass of 1 which results in an inelastic collision. By obtaining the ratio of high to low energy neutrons we will know the the soil moisture for a 100 meter radius.

### Objectives

*  Modify [Cosmic Watch](http://cosmicwatch.lns.mit.edu/) to detect gamma rays, and prevent other cosmic rays from interfering with gamma ray data. 

*  Make use of scintillators to transform the Cosmic Watch to detect neutrons.

*  Work with the Radiation Detection Group at Oregon State to implement and to test our equipment against theirs to ensure ours is working accurately.

## Resource List

*  [Sensors: Minerva Scintillator](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v2/blob/master/Datasheets/MINERVA_scintillator.pdf)

*  [Videos: OSU Low-Cost, Miniature Gamma Spectrometer Demonstration](https://www.youtube.com/watch?v=UmirNBEoGYU&feature=youtu.be)

*  [CosmicWatch BOM](https://github.com/spenceraxani/CosmicWatch-Desktop-Muon-Detector-v2/blob/master/Purchasing%20List.xlsx)

### Tutorials

*  [CosmicWatch Tutorial1: Intro](https://youtu.be/e4IXzNiNxgU)
*  [CosmicWatch Tutorial2: Main PCB](https://youtu.be/zdVC8El_Xt8)
*  [CosmicWatch Tutorial3: SiPMPCB](https://youtu.be/yFgin5wlw4I)

## Keywords

Muon, Gamma Ray, Neutrons, Detection, Arduino Nano, Cosmic Watch v2, scintillators, Water Density Sensing.

## References

*  [1] “ARDUINO NANO–CHINA,” Sri Lakshmi Electronics, 01-Aug-2018. http://sle6.com/product/arduino-nano-china/. 

