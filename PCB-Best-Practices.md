# PCB Design Best Practices

This page is continuously updated for best practices for PCB designing. Note that some of these practices are industry standard, while others are defined in the OPEnS lab. If there are some questions / topics that are not covered in this documentation, reach out for help so it can be answered and documented. 

## Table of Contents
- [I2C Connections](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/PCB-Best-Practices#i2c-connections)
- [Ordering PCBs](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/PCB-Best-Practices#ordering-pcbs)
- [Tolerances](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/PCB-Best-Practices#tolerances)

## I2C Connections
In the OPEnS lab, I2C wire connections are color coded yellow and white, SCL and SDA respectively, to easily recognize wire connections. When creating PCBs, the I2C connection ports are as followed: VCC, GND, SCL, SDA. 

## Ordering PCBs
We have two main locations where we order PCBs: OSHPARK and PCBWAY. PCBWAY is normally cheaper per board, but higher shipping. OSHPARK is in Portland but their board is $5 per square inch and takes around 2 weeks to receive. To order from OSHPARK, you will need the .sch and .brd files. To order from PCBWAY, you will need the .sch, .brd, and gerber files. Refer to [this guide](https://learn.sparkfun.com/tutorials/using-eagle-board-layout) to generate the gerber files. First and foremost, you will need to ask Dr. Udell for approval for the board and for ordering. 

Afterward you will want to email both Dr. Udell and Cara with the following:
- Number of boards
- Manufacturing location (OSHPARK or PCBWAY)
- What type of shipping
- The required files (.sch, .brd, and/or gerber files)
- A nice thank you!

The last thing you will need to do is order any parts / components that your board needs by adding it to the OPEnS shopping list. The spreadsheet is in the shared Google Drive named "OPENS shopping list." Follow the previous orders for the proper formatting. 

## Tolerances
When making traces on your PCB, the thickness of your trace is important to carry the appropriate amount of power and current. For our purposes, power and ground traces can be around 0.3 mm and any signal traces can be around 0.2 mm. If you are going to make the traces larger, make sure that there is a good amount of space between the different traces on your board to avoid any problems. 