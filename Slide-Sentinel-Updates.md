## Slide Sentinel Updates

---

<img align="right" src="https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/Screen%20Shot%202019-11-24%20at%2010.11.45%20PM.png" width="24%">

### October 23rd, 2019 - Rover PCB SPDT Analog Switch, Bi-directional Communication
Author: Kamron Ebrahimi

<details>
<summary>Show More</summary>

The very first locally tested prototype for this system was had a unidirectional data pathway. For rover units the data output lines from the radios were tied directly to the GNSS receiver. The radios data input line on the base station was tied directly to GNSS receiver, thus the base station was constantly wasting energy dispatching correctional RTK data even when no rover on the network was awake. Figure 1 depicts a block diagram of the old system. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/OldDiagram.png)
**Figure 1**

Notice how the radio output (data picked up by the radio) on the rover is directly tied to the GNSS receiver and the radio input (data being sent from the base station) is only tied to the receiver. Both lines only carry RTK correctional data. This configuration makes it impossible to remotely configure rover units on the network, and is extremely power inefficient. Figure 2 displays the new system architecture. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/NewDiagram.png)

Using a single pole double throw analog switch, we can multiplex data sent to and from the radios to touch the processors which govern the systems state. With this new implementation, the base and rover perform a handshaking protocol, the base receives a request to be serviced by the rover (i.e. radio output on the base station is routed to the feather M0), the base sends any configuration data it may have queued for the particular rover, the rover configures itself, then both devices assert the select bit on the analog switch and RTK correctional data is sent along the lines. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/PCB%20parts.png)

</details>

---


<img align="right" src="https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/RS232%20Interface.png" width="24%">

 ### October 10th, 2019 - Rover PCB Freewave Z9-T or Z9-C Interface
Author: Kamron Ebrahimi

<details>
<summary>Show More</summary>

In order to dispatch large quantities of correctional RTK data (RTCM) for 1Hz centimeter-level positional updates from the rover a high powered radio is required. Last winter the team settled on using Freewave's 900MHz series of OEM radios, specifically the Z9-T and Z9-C. These radios are capable of sending data at link distances as far as 60 miles with clear line of sight with high throughput.  

The only difference between the Freewave Z9-T and Z9-C is the communication interface. The Z9-T communicates over serial at TTL voltage levels and the Z9-C has an RS232 interface. If anyone has ever used DigiKey, they know that available inventory can be an annoying issue, the rover PCB was designed to interface with both the TTL and RS232 versions of the radio. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/RS232%20Interface.png)

When the Jumper blocks located at the bottom of the PCB are down, the communication lines from the Freewave radio are piped through an RS232 interface and the board can be used with the Z9-C. When the jumpers are up the RS232 interface is bypassed and disabled. The below routing diagram shows the two state the PCB can be configured in. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/routingRS232.png)
 **Kamron Ebrahimi**`
</details>

---

<img align="right" src="https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/MAX4280.png" width="24%">

 ### October 20th, 2019 - MAX4820 Relay Driver Block
Author: Kamron Ebrahimi

<details>
<summary>Show More</summary>

In order to dispatch large quantities of correctional RTK data (RTCM) for 1Hz centimeter-level positional updates from the rover a high powered radio is required. Last winter the team settled on using Freewave's 900MHz series of OEM radios, specifically the Z9-T and Z9-C. These radios are capable of sending data at link distances as far as 60 miles with clear line of sight with high throughput.  

The only difference between the Freewave Z9-T and Z9-C is the communication interface. The Z9-T communicates over serial at TTL voltage levels and the Z9-C has an RS232 interface. If anyone has ever used DigiKey, they know that available inventory can be an annoying issue, the rover PCB was designed to interface with both the TTL and RS232 versions of the radio. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/RS232%20Interface.png)

When the Jumper blocks located at the bottom of the PCB are down, the communication lines from the Freewave radio are piped through an RS232 interface and the board can be used with the Z9-C. When the jumpers are up the RS232 interface is bypassed and disabled. The below routing diagram shows the two state the PCB can be configured in. 

![](https://github.com/OPEnSLab-OSU/SlideSentinel/blob/feature_readingQuality/Documentation/Photos/Hardware/routingRS232.png)
 **Kamron Ebrahimi**`
</details>

---
