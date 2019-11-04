# Pied Piper | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Pied-Piper-updates) | [Github](https://github.com/OPEnSLab-OSU/)
Project Leads: **Elijah Shumway**

## Overview

The Pied Piper is a microcontroller based system that analyzes incoming vibration signals for the presence of insects on vines, and then plays back a matching mating call to lure the bugs into a trap.
### Description
The current system consists of a feather m4 express, a contact microphone, and a Linear Resonant Actuator(LRA). The PiedPiper "listens" to vibrations along the vine which the microphone is attached to, and then passes the resulting signal through a detection algorithm. If the algorithm determines that an insect is present, the LRA is activated and the matching female mating call is played back at the entrance to a trap.

### Objectives

*  Effectively recognize when an insect is present

*  Simultaneous playback and sampling 

## Outcomes

The PiedPiper is still in its developmental stage, but currently it is able to recognize audio playback of the male mating call. Further development and prototyping is needed before the system is ready for more field testing.

## Future

As development continues on, the sensitivity and accuracy of the PiedPiper will be improved upon. Currently, a new sound chip is being tested to remove noise and improve the quality of the incoming signal to the microcontroller. Additionally, the possibility of solar power is being considered in order to extend field battery life indefinitely.

## Updates
11/4/19 PCB for Pied Piper package has been designed and ordered

## Resource List

*  List of resources used

*  ex. [Loom GitHub](https://github.com/OPEnSLab-OSU/Loom)

### Tutorials

*  Tutorials helpful for the project

*  ex. [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)

## Keywords

## References

*  Example

*  *Mariotte, E. (1679). Essais de Physique : ou Mémoires pour servir à la science des choses naturelles, Paris.*
