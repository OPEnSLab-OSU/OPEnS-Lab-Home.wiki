# FloDar Updates | [GitHub](https://github.com/OPEnSLab-OSU/FloDar) | [Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar)

---


### [Current Gantt Chart](https://docs.google.com/spreadsheets/d/1TNkQBXQy0qusBkv9vE0QN-KX5LpCrWjgkfWWk5THLzs/edit#gid=0)

### Current Project Phase: Lab/Field Testing

***

### February 18 - Transducer Casing CAD

Author: Dexter Carpenter

* Re-did the CAD file for Transducer Casing
* Casing is for 3/4" PVC Pipe
* CAD File is Easily Modifiable 

<details>
<summary>Show More</summary>

### Description

We wanted to increase the flow rate through the pipe, so we decreased the diameter to the smallest feasible. The smallest we found that still worked with the transducers that were are currently using was 3/4". The transducer spec sheet (see our [Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar)) rates the diameter of the pipe to be between 15mm and 200mm (0.590551" to 7.87402"). The Transducer needs to have decent contact with the pipe for at least 13.5mm (0.5314961"). For pipes with small diameters, in order to get closer to the 13.5mm we would have to create a flat surface on the pipe via milling a part of it flat so the transducer could have better contact and get a more accurate reading. It is possible to have the transducer contact the full 13.5mm on a 1/2" pipe, however doing so leaves only a few thousandths of the pipe's wall felt, and so we went with a more comfortable 50 thousandths with a 3/4" pipe.

In design, the casing is much the same as the pervious version as seen below. I re-did the CAD entirely since it was easier for me than modifying the already existing design. Some key differences are obviously the pipe diameter, and the distance between the transducers (currently a work in progress). Most everything else is the same or similar.

### Old:

<img align="center" src="https://user-images.githubusercontent.com/19594085/108473526-fe03c500-7242-11eb-88de-eb253133bdaa.PNG">

<br />
<br />

### New:

<img align="center" src="https://user-images.githubusercontent.com/19594085/108473622-1c69c080-7243-11eb-9461-fe93d574cf5e.PNG">

</details>

---
 
### February 18 - Timing Fixes and Tests 

Author: Andrew Walker
 
*  Learning from Field Tests
*  Update Hypnos Timing Software
*  Running Tests to Understand Sensing Errors

<details>
<summary>Show More</summary>

### Description

After receiving the data from the field, there appeared to be two problems: 1) The recorded timing was off as well as the timing intervals & 2) The USFM was not reporting the flow correctly. (Figure 1) To replicate the errors shown in the field, an in lab test was run for a few hours. (Figure 2) It appeared that the timing was correct but that inaccurate flow was recorded for odd periods of time. For diagnosis of the first problem, it was found that the software for the Hypnos was not completely up to date. This was a rather simple fix and after working with Martin of the SmartRock Project, the timing was fixed. Another test was run for a full battery cycle to see if the patterns of inaccuracy became more regular over a longer period of time. However, the test showed that it was not until the the very end of the battery's life that the inaccuracies occurred. (Figure 3) It appears that keeping the battery above a certain level is necessary for proper data recording, something we hope the solar system we are planning to implement will remedy.

<img align="center" src="https://user-images.githubusercontent.com/54047049/108457736-07336880-7228-11eb-9d08-b3ffb732062e.JPG">
Figure 1: First Field Test Data Graph

<img align="center" src="https://user-images.githubusercontent.com/54047049/108457766-0dc1e000-7228-11eb-8320-85789c8b7b41.JPG">
Figure 2: Replication Test Data Graph

<img align="center" src="https://user-images.githubusercontent.com/54047049/108457742-0a2e5900-7228-11eb-9fd8-3c914220e343.JPG">
Figure 3: Full Battery Test Data Graph
</details>


---

### January 13, 2021 - Accuracy Testing

Author: Andrew Walker
 
*  Accuracy vs. Flow Rate Experiment

<details>
<summary>Show More</summary>

### Description
To ensure the Ultrasonic Flowmeter selected for this system would provide accurate results, an experiment was devised to test the percent error in relation to the flow rate within the Calibration System mentioned below. The sensor's technical manual describes a limit to the accuracy associated with low flows, which was also seen in the experiment. However, the experiment also showed that as the flow rate increased the error rate decreased for most trials. Because mean error for the error rate increased between the final two flow settings, the experiment may need to be conducted again with higher flows to see if the error rate is parabolic or if the error rate truly shows a exponential approaching zero. 

Testing Methodology:
1) Turn on the pump at 20% of maximum flow rate
2) Wait until all bubbles and air gaps have been removed from system
* If some gaps will not leave the system, turn the flow rate up to 40% until they leave and then turn back down to 20%
3) Place your 500mL volumetric measuring equipment into the collection basin
4) Turn on USFM
5) Reset your stopwatch to zero
6) With one hand, place outflow tube over your 500mL volumetric measuring equipment, starting the timer immediately
7) Wait until 500mL has been reached then immediately stop the stopwatch
8) Record trial
9) Look at reading on USFM, record trial
10) Turn off USFM
11) Empty 500mL volumetric measuring equipment
12) Repeat steps 3-11 until you have at least 5 trials for flow rate
13) Repeat steps 3-12 for 30%, 40%, 50%, & 60%

<img align="center" src="https://user-images.githubusercontent.com/54047049/104539490-8521a580-55d2-11eb-8943-635de4b68933.JPG" width="100%">
Table 1: Statistical Results of the Accuracy vs. Flow Rate Experiment

<img align="center" src="https://user-images.githubusercontent.com/54047049/104539985-75ef2780-55d3-11eb-988d-8839536569fd.JPG" width="100%">
Graph 1: Display of Percent Error vs. Flow Rate for Each Trial and Each Condition 



 
</details>


---
 
### April 11, 2020 - New Lab System 

Author: Andrew Walker
 
*  New Lab Calibration System

<details>
<summary>Show More</summary>

### Description

<img align="center" src="https://user-images.githubusercontent.com/54047049/79081420-14abc800-7cd2-11ea-8a88-1f896f707376.jpg" width="80%">

This section contains the removable & replaceable PVC housing for both the thermocouple and turbidity section. The unions at both ends allows for easy access to both components. The turbidity sensor is highly dependent on a clear pathway from one end to another for accurate reading. Because buildup can happen overtime, the user will be able to clear any debris if needed or a new section can be crated to take the place of a disfuctional piece. 

<img align="center" src="https://user-images.githubusercontent.com/54047049/79081421-170e2200-7cd2-11ea-8275-a7e94facae3e.jpg" width="80%">

This section connects the other end of the ultrasonic flowmeter section. This allows for easy calibration and creation for each new kit. With all preliminary testing complete, both sections can be removed and given to researchers to implement in the field. Both sides make it easy to insert in the field or reinsert in the lab system for any troubleshooting.

<img align="center" src="https://user-images.githubusercontent.com/54047049/79081427-19707c00-7cd2-11ea-86f6-2198d71a345f.jpg" width="80%">

This is the whole lab system piping configuration. Both the left and right ends contain nozzles, the left acting as inlet and the right acting as outlet. These will stay in the lab and allow for efficient testing and calibration of the system.



 
</details>


---

 
### February 19 - Lab Testing 

Author: Andrew Walker
 
*  Currently testing the sensors in the Lab

<details>
<summary>Show More</summary>

### Description

I have been testing the completed board and hardware configuration for a few weeks now. We are running into some issues with both the ultrasonic flowmeter and the turbidity sensor. We are hoping that creating a lab experiment that is more reflective of the current field use will increase the accuracy of the flowmeter, but for now the sensor is reporting values far too low. When the pump is on, bubbles and turbulence form in the fluid and may be the primary cause for inaccuracies. We will not know until we test, so we are hoping to make changes quickly.

The turbidity sensor has many problems associated with it at the moment. We are hoping to address these through collaboration between other OPEnS Lab members as it is in multiple projects. For now, the sensor can only indicate qualitative differences accurately, all quantitative measurements varying from one day to another. This will be an ongoing effort and we will do out best to update you as we make progress.

![](https://user-images.githubusercontent.com/54047049/74879270-a116bb80-531d-11ea-9419-4c57690abf10.png)

 
</details>


---


 
### November 8, 2019 - Board Prototype Completed?

Author: Andrew Walker
 
*  Schematic for the PCB made and sent in for validation.

<details>
<summary>Show More</summary>

### Description

I think I have finally finished a completely integrated board for the FloDar project. It is currently being critiqued by the Chet and Cara, but it was a quite fulfilling project so far. We hope to know soon if it is good enough to get printed, populated, and implemented in the testing phase. Another large step toward finishing the first prototype of the project, but still many finishing touches to go!

![](https://user-images.githubusercontent.com/54047049/68517940-8b81f800-023e-11ea-82b1-892c91ebd4c6.png)

![](https://user-images.githubusercontent.com/54047049/68517950-976dba00-023e-11ea-901b-5624f63320af.png)

 
</details>

---



### November 1, 2019 - Turbidity and Thermocouple Inserted

Author: Andrew Walker

* Machined inserts for the thermocouple and turbidity sensor. 

<details>
<summary>Show More</summary>

### Description

Hadi and Bradley worked in the OPEnS Machine Shop to created a new pipe with the turbidity and thermocouple sensors inserted and in contact with the water. Though it took two tries - the first pipe breaking due to the stress of the leveling process - the product turned out great and is ready to start testing! It has shown to be be water proof, now for accurate sensor measurements.

![](https://user-images.githubusercontent.com/54047049/68060113-426cf980-fcbc-11e9-8a01-b0707d16d5e1.png)

</details>

---


### November 1, 2019 - Protoboard

Author: Andrew Walker

* Created a functioning protoboard circuit for testing.

<details>
<summary>Show More</summary>

### Description

We have been working to make a protoboard of the circuit we will be using. The breadboard was a bit difficult to handle! Hopefully we will be able to convert this board to a proper PCB soon so that we can begin working towards a final prototype. 

![](https://user-images.githubusercontent.com/54047049/68059833-32a0e580-fcbb-11e9-8e98-6cf84d08f783.png)

</details>

---

### October 21, 2019 - 3D Printed Compartments

Author: Andrew Walker

* 3D printed a holder for the transducers to easy installation process.

<details>
<summary>Show More</summary>

### Description

Hadi has created a great print to hold our flowmeter transducers. Installing the transducers has been a pain due to the awkward curve of the pipe and easy slippage. With the new compartments the transducers will be held in place while they are strapped down and set the exact distance apart thanks to the plastic spacing between them.

![](https://user-images.githubusercontent.com/54047049/67250763-84c34a80-f421-11e9-8e17-7df44ffbeda9.png)

</details>

---

### October 21, 2019 - Prototyping

Author: Andrew Walker

* Created most of the bread board circuit necessary to power all components and transmit them to the ADS1115.

<details>
<summary>Show More</summary>

### Description

 We are working on completing the necessary circuitry for the FloDar computing. So far we have implemented a 150Ohm resistor to convert the current analog from the flowmeter to voltage, implemented a voltage divider to step down the 5V from the turbidity sensor to 3V, and sending both signals to a 16 bit ADC for more accurate measurements. 

![](https://user-images.githubusercontent.com/54047049/67250479-70cb1900-f420-11e9-8a23-80efa7e4f4df.png)
 
</details>