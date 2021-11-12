# Pied Piper | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Pied-Piper-updates) | [Github](https://github.com/OPEnSLab-OSU/PiedPiper)
Project Leads:
**Elijah Shumway shumwaye@oregonstate.edu**
**Vincent Vaughn-Uding vaughnuv@oregonstate.edu**

## Overview
![PiedPiper](https://user-images.githubusercontent.com/48225440/89575163-3a5d5f80-d7e2-11ea-9898-0d2952fc3c49.jpg)

The Pied Piper is a microcontroller based system that analyzes incoming vibration signals for the presence of insects on vines, and then plays back a matching mating call to lure the bugs into a trap.

### Target Specifications
|Specification | Range |
|--------------|-------|
|Insect Detection Accuracy|95%|
|Detection Range| 1 m|
|Insect Attraction|90%|
|Output Amplitude|1mm/s at 1m|
|Battery Life|3 Months|
|Low Cost|<250|
|Weatherproofing|IP66|

### Description
The system consists of a feather m4 express, a contact microphone, and a 30mm Dayton audio exciter. The PiedPiper "listens" to vibrations along the vine upon which the microphone is attached to, and then passes the resulting signal through a detection algorithm. If the algorithm determines that an insect is present, the audio exciter is activated and the matching female mating call is played back at the entrance to a trap. Additionally, at time of detection the incoming signal is sampled and recorded at 37.5kHz. 




**State Machine Diagram of Pied Piper**
![Pied Piper State Machine](https://user-images.githubusercontent.com/73308851/141541046-b66fbed6-6afe-4210-8094-5859b6d31da2.png)


### Objectives

*  Effectively recognize when an insect is present
*  Successfully attract insect into trap
*  Determine the time frame of the highest activity for the insects

### Project Specifications
*  90% accuracy for insect detection within distances of 1 meter
*  1mm/s peak for audio playback in substrate at a distance of 1 meter 
*  Successfully attract 90% of insects located on or near substrate

## PCB
The PCB for the Pied Piper consists of a Feather m4 express for controlling the board, an Adafruit Audio FX board for controlling playback of mating calls, an SSM2166S Preamp and compressor for adjusting the incoming signal, and a MAX9744 20W amplifier for amplifying the output for the vibration motor. The SSM2166S is controlled by 4 potentiometers that adjust the values of gain, compression, noise floor, and rotation point. Tweaking these resistor values allows the user to adjust these levels, conditioning the incoming audio signal into an optimal form for the detection algorithm. The current resistor values are as follows:
* Gain: 618 Ohms
* Compression: 10.44 kOhms
* Rotation Point: 28 kOhms
* Noise Floor: 948 kOhms

This set up limits the incoming signal to a max Vrms of .1 volt, and a minimum of <250 uVrms. The signal is compressed at a 2:1 ratio at unity gain. These levels allow for sensitive readings of the vibrations of the insects while filtering out other sounds present on the substrate.

**Pied Piper PCB**
<img src="https://user-images.githubusercontent.com/48225440/98746771-f8a4fd80-236a-11eb-9e55-7d20e077f207.png">
<img src="https://user-images.githubusercontent.com/48225440/85332125-340e6080-b48c-11ea-921e-70479f06c348.png">

**Pied Piper Schematic**
![piedPiper3.0.sch](https://user-images.githubusercontent.com/48225440/85332302-90718000-b48c-11ea-8b88-0ef97e35767c.png)

**Pied Piper Board**

<img src="https://user-images.githubusercontent.com/48225440/85334031-72f1e580-b48f-11ea-8611-ae2e9f548997.jpg" width=300>
<img src="https://user-images.githubusercontent.com/48225440/85334136-9a48b280-b48f-11ea-9ee5-36bbc0a93faf.jpg" width=300>
<br />
<img src="https://user-images.githubusercontent.com/48225440/85334084-87ce7900-b48f-11ea-8eb9-a11ad2623538.jpg" width=300 height=265>
<img src="https://user-images.githubusercontent.com/48225440/85334202-af254600-b48f-11ea-9825-9f2631edcd79.jpg" width=300>


## Trap
**Pied Piper Trap**
<br />
<img src="https://user-images.githubusercontent.com/48225440/80526371-7cefe000-8947-11ea-9abe-d859c85a8aae.jpg" width=500>
 
**Interior of Trap**
<br />
<img src="https://user-images.githubusercontent.com/48225440/80526210-431ed980-8947-11ea-9b6d-3b45231a6660.jpg" width=500>

## Outcomes

The Pied Piper is currently able to distinctly recognize a specific insect's mating call from other variations of insect mating calls. The system is 86.67% accurate at recognizing an insect's mating call at distances of 25 cm away from the source. Upon recognition, the system plays back the resulting insect call through a vibration motor into the substrate. 

## Future

As development continues on, the sensitivity and accuracy of the PiedPiper will be improved upon to reach a 90% detection rate at distances of up to one meter. The overall power consumption of the board will also be improved to lengthen the battery life in the field. The Pied Piper has entered its testing phase and two prototypes are currently being tested in field to determine its effectiveness at recognizing and attracting insects. A new version of the Pied Piper is also being worked on and will include i2c potentiometers and an improved board design.  


## References  

*  R. W. Mankin, D. K. Weaver, M. Grieshop, B. Larson, and W. L. Morrill, “Acoustic System for Insect Detection in Plant Stems: Comparisons of Cephus cinctus in Wheat and Metamasius callizona in Bromeliads1,2,” vol. 21, no. 4, p. 11, 2004.
