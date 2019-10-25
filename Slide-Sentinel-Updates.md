## Slide Sentinel Updates

 ### October 23rd, 2019 - Rover PCB SPDT Analog Switch, Bi-directional Communication

The very first locally tested prototype for this system was had a unidirectional data pathway. For rover units the data output lines from the radios were tied directly to the GNSS receiver. The radios data input line on the base station was tied directly to GNSS receiver, thus the base station was constantly wasting energy dispatching correctional RTK data even when no rover on the network was awake. Figure 1 depicts a block diagram of the old system. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/OldDiagram.png)


 ### October 10th, 2019 - Rover PCB Freewave Z9-T or Z9-C Interface

In order to dispatch large quantities of correctional RTK data (RTCM) for 1Hz centimeter-level positional updates from the rover a high powered radio is required. Last winter the team settled on using Freewave's 900MHz series of OEM radios, specifically the Z9-T and Z9-C. These radios are capable of sending data at link distances as far as 60 miles with clear line of sight with high throughput.  

The only difference between the Freewave Z9-T and Z9-C is the communication interface. The Z9-T communicates over serial at TTL voltage levels and the Z9-C has an RS232 interface. If anyone has ever used DigiKey, they know that available inventory can be an annoying issue, the rover PCB was designed to interface with both the TTL and RS232 versions of the radio. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/RS232%20Interface.png)

When the Jumper blocks located at the bottom of the PCB are down, the communication lines from the Freewave radio are piped through an RS232 interface and the board can be used with the Z9-C. When the jumpers are up the RS232 interface is bypassed and disabled. The below routing diagram shows the two state the PCB can be configured in. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/routingRS232.png)
 **Kamron Ebrahimi**`