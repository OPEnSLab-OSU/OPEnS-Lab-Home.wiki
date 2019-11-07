# Project Name | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/OPEnSampler-updates) | [Github](https://github.com/OPEnSLab-OSU/OPEnSampler)
Project Leads: **Hadi** and **Bao Nquyen**

OPEnSampler@lists.oregonstate.edu

## Overview

The OPEnSampler is an openly published water sampler capable of sampling from various sources into either mylar bags or hard plastic bottles. Printed circuit boards interface with an Arduino Uno microcontroller to control an array of 24 solenoid valves, allowing the sampling containers to be sealed from the environment when they are done filling. The frame is assembled with Misumi's 15mm aluminum extrusion, cut to length by the manufacturer. The universal mounting system of aluminum extrusion allows users to add their own modifications to the sampler, such as sensors or additional mechanical components. 3D printing is used extensively to create new bag caps that interface with both the aluminum extrusion and silicone or teflon tubing, as well as for electronics mounts and containers. The entire device fits in Pelican's 80QT Wheeled Cooler which retains ice for up to 10 days. 

![Screen+Shot+2017-11-06+at+9 21 45+AM](https://user-images.githubusercontent.com/55994278/68428175-7fc00400-0160-11ea-9a07-9ba3990eec64.png)

### Description
The first concept focused on including as many sample containers as possible in a given space. Bottles were arranged in a foam grid, a cheap peristaltic dosing pump was used to move water, and solenoid valves were controlled by an Arduino to direct the flow.

The current design uses a rigid frame made with aluminum extrusion cut to length by an online supplier. SLA printed bag caps hold and seal foil-lined mylar bags. Custom PCBs were ordered and hand-soldered. Arduino code was optimized and improved, allowing the user to enter simple Serial commands to perform tasks such as opening a specific valve, powering the pump forward or reverse, and setting the sample interval. An operator interface consists of simple buttons and switches, as well as a USB port. The user is able to set up the settings ahead of time such that field initialization consists of switching the power on and pressing a button, though changing settings with a laptop in the field is possible.

The OPEnSampler is equipped with 24 foil-lined bags, each storing up to 250mL of sampled water for a maximum of 5.80 L of sample water. The pumps can draw water at a rate of 1L/ min and solenoid valves, controlled by an Arduino Uno microcontroller, direct the flow into each bag. The pump can be operated in reverse if the bags are oriented upside-down to draw water from specific sample bags for testing. 3D printed mates for mounting components to the aluminum extrusion as well as 3D printed bag caps were designed. 


### Objectives

*  The OPEnSampler was designed to allow direct customization by the user both when choosing parts for assembly and before field use
*  preserve the low cost of DIY samplers in addition to the wide range of applications of many commercial samplers. 


## Outcomes

![opensampler+late+summer+goodbye](https://user-images.githubusercontent.com/55994278/68428109-5606dd00-0160-11ea-84e6-ad7c34872b54.jpeg)

We have recently shipped the first OPEnSampler to Zurich, Switzerland, where it will be field tested and compared to other samplers already in use. We are currently building two newer versions of the OPEnSampler: the bagged sampler shown in the CAD, and a larger bottled sampler.

## Future

The goal of this project is to have it grow on its own; we want you to help develop it. By publishing the design, code, and instructions, we will enable others to add their own modifications to fit their applications with minimal effort. We will serve as the hub of activity, sharing new developments publicly so that a database of ways to use the OPEnSampler and how to modify it to fit specific needs can be viewed by anyone working on similar projects around the world.

Future upgrades for the newer version will include:
*  Adafruit M0 Feather Wi-Fi board
*  OLED screen for displaying information
*  Spread out PCB design for easier assembly
*  Ability to communicate and upload scripts wirelessly
*  Implement OPEnS Power Control Board – 641 days on 2000mAh 12V battery 


## Resource List

*  [Bill of Materials](https://github.com/OPEnSLab-OSU/OPEnSampler/blob/master/2017%20Q4/OPEnSampler%20Bag%20Bill%20of%20Materials%20v1.xlsx)

*  [Code](https://github.com/OPEnSLab-OSU/OPEnSampler/tree/master/2017%20Q4/Code)

*  [Video of operation](https://www.youtube.com/watch?v=T-VEwkAiAM0)

*  No external sensors are currently used

*  No data currently available.

### Tutorials

*  No tutorials currently available.

## Keywords

OPEnSampler. Water Sampler. 3D Printing. Customizable Instrument. Arduino.

## Refrences

The studies linked below, conducted by the EPA in the 70's and 80's, form the basis of the decisions behind qualities of many commercial samplers. We also based many of our design criteria on the discussion of ideal water sampler characteristics. The EPA's studies are also great references for how to collect and store samples in the field to achieve the best results.

[1] United States Environmental Protection Agency, (1982). [Handbook for Sampling and Sample Preservation of Water and Wastewater.](https://nepis.epa.gov/Exe/ZyNET.exe/30000QSA.TXT?ZyActionD=ZyDocument&Client=EPA&Index=1981+Thru+1985&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C81thru85%5CTxt%5C00000001%5C30000QSA.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL) Cincinnati, OH, EPA. [Accessed Nov 20, 2017].

[2] Harris and Keffer, United States Environmental Protection Agency, (1974). [Wastewater Sampling Methodologies and Flow Measurement Techniques](https://nepis.epa.gov/Exe/ZyNET.exe/20008TNT.TXT?ZyActionD=ZyDocument&Client=EPA&Index=Prior+to+1976&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C70thru75%5CTxt%5C00000000%5C20008TNT.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL#) [Accessed Nov 20, 2017].

[3] United States Environmental Protection Agency, (1977). [Sampling of Water and Wastewater](https://nepis.epa.gov/Exe/ZyNET.exe/9101QYXK.TXT?ZyActionD=ZyDocument&Client=EPA&Index=1976+Thru+1980&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C76thru80%5CTxt%5C00000034%5C9101QYXK.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL#). Cincinnati, OH, EPA. [Accessed Nov 20, 2017].
