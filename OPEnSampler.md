# OPEnSampler | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/OPEnSampler-updates) | [Github](https://github.com/OPEnSLab-OSU/OPEnSampler)
Hardware: **Hadi Al-agele** and **Bao Nquyen**

Software: **Kawin Pechetratanapanit**

Email: OPEnSampler@lists.oregonstate.edu

## Overview

The OPEnSampler is an openly published water sampler capable of sampling from various sources into either mylar bags or hard plastic bottles. Printed circuit boards interface with an Feather M0 microcontroller to control an array of 24 solenoid valves, allowing the sampling containers to be sealed from the environment when they are done filling. The frame is assembled with Misumi's 15mm aluminum extrusion, cut to length by the manufacturer. The universal mounting system of aluminum extrusion allows users to add their own modifications to the sampler, such as sensors or additional mechanical components. The entire device fits in Pelican's 80QT Wheeled Cooler which retains ice for up to 10 days. 

![OPEnSampler2019](https://user-images.githubusercontent.com/48141945/71384465-533c3c00-2596-11ea-843a-088a77462cbc.jpg)

### Description
The first concept focused on including as many sample containers as possible in a given space. Bottles were arranged in a foam grid, a cheap peristaltic dosing pump was used to move water, and solenoid valves were controlled by an Arduino to direct the flow. The second design, use a bigger pump, 24 foil-lined bags, and smaller overall footprint.

The current design uses a rigid frame made with aluminum extrusion cut to length by an online supplier. Custom PCBs were designed and soldered using reflow oven. The code is redesigned by Kawin with local host web application, where user can access wirelessly with any decide. Operator can configure the machine via wifi without touching the code. Hardware interface is simplified down just to one switch to toggle between automation/manual operation.

### Technical Specs

<details>
<summary>Show More</summary>

* Max pump rate: 0.6 L/min
* Microcontroller: [Feather M0 Wifi](https://www.adafruit.com/product/3010)
* 24 foil-lined bags, store up to 250mL - 5.80L total
* Mechanical support + Lock for bag
* Push-to-connect action for bags and other hydraulic
* Access Point - Web Server interface with any device (PC, MAC, Android, iOS) without extra App

| Brand New Browser Application     |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64079473-c135be00-cc9c-11e9-970d-f40bbd2a448e.png" width="90%" /> |
* >Note: This is the interface of eDNA Sampler. The OpenSampler interface will be modified for less sensor and steps

</details>

### Objectives

*  The OPEnSampler was designed to allow direct customization by the user when choosing different sensor for data logging purpose.
*  Preserve the low cost of DIY samplers in addition to the wide range of applications of many commercial samplers. 


## Outcomes

![20191115_101247](https://user-images.githubusercontent.com/48141945/68971699-f7181800-079e-11ea-9786-e22e98e155ee.jpg)

![20191115_101339](https://user-images.githubusercontent.com/48141945/68971700-f7181800-079e-11ea-93d4-460954d05b6d.jpg)

![20191115_101406](https://user-images.githubusercontent.com/48141945/68971701-f7b0ae80-079e-11ea-8707-8a8c7a817fd0.jpg)

## Current development

The goal of this project is to have it grow on its own; we want you to help develop it. By publishing the design, code, and instructions, we will enable others to add their own modifications to fit their applications with minimal effort. We will serve as the hub of activity, sharing new developments publicly so that a database of ways to use the OPEnSampler and how to modify it to fit specific needs can be viewed by anyone working on similar projects around the world.

The current update include:
*  Adafruit M0 Feather Wi-Fi board
*  Modular PCB design for easier troubleshoot and replacement
*  Ability to communicate/set up/modify task wirelessly
*  Implement OPEnSPower 7.3 – Low power sleep mode


## Resource List

*  [Bill of Materials](https://docs.google.com/spreadsheets/d/1CiQBcN_FwdCR2p2slGNNoMuiKQWvrlUARlanEUn93Fc/edit?usp=sharing)

*  [Code]( )

*  [Video of operation]( )

*  No external sensors are currently used

*  No data currently available.

### Tutorials

*  No tutorials currently available.

## Keywords

OPEnSampler. Water Sampler. 3D Printing. Customizable Instrument. Arduino. eDNA. Power module. Logic Module

## References

The studies linked below, conducted by the EPA in the 70's and 80's, form the basis of the decisions behind qualities of many commercial samplers. We also based many of our design criteria on the discussion of ideal water sampler characteristics. The EPA's studies are also great references for how to collect and store samples in the field to achieve the best results.

[1] United States Environmental Protection Agency, (1982). [Handbook for Sampling and Sample Preservation of Water and Wastewater.](https://nepis.epa.gov/Exe/ZyNET.exe/30000QSA.TXT?ZyActionD=ZyDocument&Client=EPA&Index=1981+Thru+1985&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C81thru85%5CTxt%5C00000001%5C30000QSA.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL) Cincinnati, OH, EPA. [Accessed Nov 20, 2017].

[2] Harris and Keffer, United States Environmental Protection Agency, (1974). [Wastewater Sampling Methodologies and Flow Measurement Techniques](https://nepis.epa.gov/Exe/ZyNET.exe/20008TNT.TXT?ZyActionD=ZyDocument&Client=EPA&Index=Prior+to+1976&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C70thru75%5CTxt%5C00000000%5C20008TNT.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL#) [Accessed Nov 20, 2017].

[3] United States Environmental Protection Agency, (1977). [Sampling of Water and Wastewater](https://nepis.epa.gov/Exe/ZyNET.exe/9101QYXK.TXT?ZyActionD=ZyDocument&Client=EPA&Index=1976+Thru+1980&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5Czyfiles%5CIndex%20Data%5C76thru80%5CTxt%5C00000034%5C9101QYXK.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=1&SeekPage=x&ZyPURL#). Cincinnati, OH, EPA. [Accessed Nov 20, 2017].
