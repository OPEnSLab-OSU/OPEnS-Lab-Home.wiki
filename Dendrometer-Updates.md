## Dendrometer Updates | [Main Page](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer)

### Summer 2023 Deployments

Author: Nicholas Le

<details>
<summary>Show More</summary> 
During the Summer 2023 growing season from approximately May to October, we deployed dendrometer devices on multiple different types of plants at different locations. 

* 32 dendrometers were installed on grape plants at Southern Oregon Research and Extension Center (SOREC).
* 15 dendrometers were installed on blueberry plants at Lewis-Brown Farm.
* 6 dendrometers were installed on hazelnut plants at North Willamette Research and Extension Center (NWREC)

Teros 10 Soil moisture probes were used with the dendrometer for the first time at LB and NWREC.


</details>

---

### May 8, 2022 - DANCIN Vineyards / SOREC Summer Deployment

Author: Cameron Clonch

<details>
<summary>Show More</summary> 
On April 30th, 2022, we visited the Southern Oregon Research and Extension Center (SOREC) for our first deployment. We installed 12 devices at DANCIN Vineyards in collaboration with out stakeholder, Dr. Alexander Levin. Each plant has two dendrometers; we installed on plots receiving two different water treatments. Each device is operating with 4G telemetry capabilities; 5 - 6 times daily, a data packet from each node is sent to a central hub (deployed in the vineyard and being powered via a solar panel) and is then transmitted to the research station a few miles away. The devices will be running for the duration of the growing season (May - September). We intend to do a second deployment consisting of 20 dendrometers (for a total of 32) in the beginning of June - and will use the same installation strategy of 2 devices per plant. 


<img align="center" img  src="https://user-images.githubusercontent.com/63613841/170112207-cb0e5bc3-0997-448b-a4b3-9aaf0efae9ba.jpg" width="60%">  


<img align="center" img  src="https://user-images.githubusercontent.com/63613841/170112796-1f6959c9-12de-4e65-b1a2-a5f86059329d.jpg" width="60%">


<img align="center" img  src="https://user-images.githubusercontent.com/63613841/170112820-54c0a7ad-6a82-4d97-9061-6d9812e80468.jpg" width="60%">


</details>

---

### March 31, 2022 - Lewis Brown Deployment Test

Author: Bryson Goto

<details>
<summary>Show More</summary> 
Collaborating with both the Lewis-Brown farm and the Southern Oregon Research and Extension Center (SOREC), the Dendrometer team have deployed 21 dendrometer units to measure diurnal fluctuations for blueberry plants as a validation test for our later deployment on grapevines. This field test will reveal any remaining bugs in the code to fix before our summer SOREC deployment as well as provide data for the Lewis-Brown farm about the status of their blueberry plants. 

<a href="https://ibb.co/NsL7mbz"><img src="https://i.ibb.co/FKBn0Ct/group.png" alt="group" border="0"></a>
<a href="https://ibb.co/71GfsSd"><img src="https://i.ibb.co/wzKk5dF/install.png" alt="install" border="0"></a>
<a href="https://ibb.co/d4wh51Z"><img src="https://i.ibb.co/4RnQV9k/dendro.png" alt="dendro" border="0"></a>
<a href="https://ibb.co/zn84FKT"><img src="https://i.ibb.co/LkQZr4X/cam-ricky.png" alt="cam-ricky" border="0"></a>

</details>

---

### February 16, 2022 - Assembly, Refurbishment, & Optimization

Author: Henry McCreery

<details>
<summary>Show More</summary> 
In the past months, we have manufactured parts for the 12 new dendrometers and refurbished the electronics of the 20 original dendrometers. The maximum diameter the dendrometers need to accommodate has been increased from 40 to 55mm, so new slider parts are being manufactured to meet that requirement. 3d printed case inserts have been designed and manufactured in order to hold the node electronics when the case is in an upright position. We will be doing two deployments, one in the sprint and one at the beginning of the summer, and the spring deployment dendrometers will need to survive the more intense sprays and rains during that time. As such, a weatherproofing system has been designed and prototypes manufactured. In order to extend the life of the batteries in the field, the code has been altered so that live updates are transmitted much less frequently (data is still stored locally at the original ~15 minute interval).

</details>

---

### January 11, 2022 - Stakeholder Meeting with Dr. Levin

Author: Bryson Goto

<details>
<summary>Show More</summary> 
After meeting with our stakeholder Dr. Levin, we have decided to continue with the dendrometer deployment in the summer of 2022 in the SOREC vineyard. We have learned a lot from this previous deployment from the data as well as the dendrometer making and deploying process that will help us with a better deployment. This summer we'll be deploying 32 dendrometer nodes with 1 central LoRa hub that will be installed to upload each node's data through a 4G network. This node will be charged with a solar panel throughout the day to ensure it will last in the field when connecting to the internet. 

We look forward to continue working with Dr. Levin in the SOREC deployment and hope we both gain a lot from this experience. 

</details>

---

### December 14, 2021 - Winter Testing, Design Updates, and Publications

Author: Cameron Clonch

<details>
<summary>Show More</summary> 

**Winter Testing**

To further test/validate the dendrometer, we are performing several experiments during the off-season using the devices from the summer SOREC deployment. For on-plant tests, we have acquired an orange tree and greenhouse space. We are also continuing to collect data from blueberry plants at Lewis-Brown farm. Some examples of experiments we will carry out are: installing each dendrometer on a Pyrex cylinder (known for its extremely small thermal expansion coefficient) to verify temperature independence and evaluate drift; putting the dendrometer on a pipe and running water (at various temperatures) through the pipe; and installing several dendrometers on the same plant to test redundancy. These are just a few examples of the experiments we hope to conduct. Each experiment will take place for at least two weeks.

Thus far, eight dendrometers have undergone Pyrex testing for at least two weeks. A few of the dendrometers show a drift of about 10 microns, while others have only recorded fluctuations of +/-0.5um (and remain centered at zero relative displacement). We will continue to test to evaluate this observed drift, as well as occasional random jumps in the data. The two dendrometers installed on the orange tree have shown average daily diameter fluctuations of 50-60um; the data from each device closely match one another. 


**Design Updates**

On top of validation efforts, the dendrometer design will be updated with additional protection mechanisms to avoid interference from wind, rain, and other weather-related events. Namely, a protective cover is being designed. The cover will be separate from the device itself, but attach to the vine in a similar manner.

The electronics are being updated to have 4G capabilities and improved LoRa communication. The new version of the dendrometer will also have an updated PCB.

**Publications**

The HardwareX paper for the dendrometer project has officially been published. It can be found [here](https://www.sciencedirect.com/science/article/pii/S246806722100078X).

We are also in the process of pursuing several design patents.

</details>

---

### October 3, 2021 - Deployment Results and Updates

Author: Cameron Clonch

<details>
<summary>Show More</summary> 


**SOREC Deployment with Dr. Alexander Levin**

The bulk of the data from our deployment at the Southern Oregon Research and Extension Center (SOREC) with Dr. Levin has been collected. The SOREC deployment involved plants undergoing two different water treatments. Dendrometers were placed on ten different plots (there are typically 6-8 plants per plot); two dendrometers within each plot (although a couple plots only had one dendrometer due to limited supplies). Five of the plots received one water treatment, while the other five plots were on a different irrigation schedule. It is expected that the data trends from dendrometers within the same plot will be the most similar. 

Despite some battery issues, we were able to collect data (displacement, temperature, humidity) on most devices from July 1st to mid-August. Of the seventeen deployed dendrometers, sixteen successfully tracked daily fluctuations in trunk diameter. However, the data still contains some noise and there are periods of time within the overall deployment range in which some devices were not collecting usable data. It is believed that some of these issues were due to interference from vineyard maintenance as the dendrometers were only able to be checked on once every 1-2 weeks. The results further prove a need for an improved form of shelter for the dendrometer mechanical body and value of telemetry capabilities. Further analysis is currently being conducted by our OPEnS dendrometer team and Dr. Levin.

**Lewis-Brown Deployment with Dr. Maria Zamora Re**

2/3 dendrometers have continued to successfully transmit data using LoRa telemetry. There are some gaps in the data acquired with telemetry, which are theorized to have been caused by weather interference. Despite the dysfunctional telemetry on the third dendrometer; we confirmed that it has been logging data to SD; just the telemetry element is not working. The devices were moved on 9/30 to different plants and the LoRa hub was relocated to a more open spot that will hopefully improve data transmission rates / telemetry functionality.


</details>

---

### September 13, 2021 - Deployment Testing: Lewis-Brown Farm

Author: Bryson Goto

<details>
<summary>Show More</summary> 

Another stakeholder of ours, [Maria Zamora Re](https://bee.oregonstate.edu/users/maria-zamora-re), requested us for 3 dendrometers to be used for testing in the Lewis-Brown farm on blueberry plants. We deployed last week with 3 dendrometers as well as a LoRa hub connected to Ethernet for telemetry to upload the data to a Google Sheets page. 2/3 dendrometers consistently upload to the Google Sheets page while the last dendrometer hasn't connected thus far. This is the first time we're testing our telemetry in a deployment and we'll be sure to improve the design for better results. 

<img align="left" img  src="https://i.ibb.co/NZx41KL/IMG-5440.png" width="47%">   
<img align="center" img  src="https://i.ibb.co/DL5Kmdk/IMG-5441.png" width="47%">   

</details>

---

### July 6, 2021 - Deployment Testing: Alexander Levin's Vineyard Pt. 2

Author: Bryson Goto

<details>
<summary>Show More</summary>

Cameron and I went to SOREC for the second part of Dr. Alexander Levin's deployment where we deployed 8 more dendrometers into the vineyard, checked up on the previous 10 dendrometers, collected the saved data, and uploaded new code onto the first set of deployed dendrometers. The code was uploaded for minor fixes and enhancements. 

Out of the 10 previously deployed ones, 8 were still functioning as intended. 1 had battery issues and 1 was taken back for repair. Below shows one of the graphs that was collected from the vineyard. It graphs the displacement (vine shrinkage / growth) in relation to the vapor pressure deficit (VPD) at the time. 

<img align="center" img  src="https://user-images.githubusercontent.com/55998145/124673213-4d9f0200-de6d-11eb-91b4-f363336658d1.png" width="100%">   

</details>

---

### June 21, 2021 - Deployment Testing: Alexander Levin's Vineyard Pt. 1

Author: Bryson Goto

<details>
<summary>Show More</summary>

Cameron and I went to the Southern Oregon Research and Extension Center (SOREC) to deploy 10 dendrometers in Dr. Levin's vineyard. These 10 have been tested for at least 2 weeks in the Lewis-Brown Farm for functionality. We will have another deployment in the next coming weeks for the last 10 dendrometers. 

We split up the deployment into 2 parts so that 10 of the dendrometers can capture June data while the remaining 10 can be used to test functionality of new code additions in LB farms. Once the new additions are proven to work, the new code will be uploaded into the first 10 dendrometers so that all 20 will have the same code for the growing season. 

<img align="center" img  src="https://i.ibb.co/8bbhtK4/vineyard.png" width="400">  
<img align="center" img  src="https://i.ibb.co/q0nPpDR/deployed.png" width="400">  
<img align="center" img  src="https://i.ibb.co/FYPgXsK/bryson.png" width="288"> 
<img align="center" img  src="https://i.ibb.co/N3C0NHS/cameron.png" width="512">  

</details>

---

### May 22, 2021 - Deployment Testing: Lewis-Brown Farm Results

Author: Bryson Goto

<details>
<summary>Show More</summary>

We got the results from the Lewis-Brown Farm deployment for some of the dendrometers as seen below. While most of the data was what we expected from our prototype, there were some graphs that had data that didn't seem accurate ranging from the displacement to temperature. For temperature, there were some outliers that we deduced was from direct sunlight over the sensor-- heating it up to a temperature not reflecting the environment. The inaccurate displacement data came from user errors such as magnet positioning during deployment to manufacturing errors. These errors are noted and will be marked down for future deployments and can be easily fixed. 

<img align="center" img  src="https://user-images.githubusercontent.com/55998145/122815871-df621900-d28a-11eb-91ae-6c322ea266d3.png" width="100%">  
Figure 1: Good dataset for Displacement (mm) vs VPD


<img align="center" img  src="https://user-images.githubusercontent.com/55998145/122815880-e2f5a000-d28a-11eb-8bf8-4e66e1f578ba.png" width="100%">  
Figure 2: Bad dataset for Displacement (mm) vs VPD

</details>

---

### May 10, 2021 - Deployment Testing: Lewis-Brown Farm

Author: Bryson Goto

<details>
<summary>Show More</summary>

Cameron and Logan (an OPEnS lab intern) deployed the currently made dendrometer prototypes at the Oregon State's [Lewis-Brown Farm](https://agsci.oregonstate.edu/lewis-brown-farm) for initial testing before being deployed at Dr. Levin's vineyard. Changes were made during this time which include a different type of clamp for mounting the dendrometer as well as a LoRa antenna. However, the LoRa has not yet been configured to transfer at a reasonable range as of yet. All of the prototypes will be tested for functionality and durability for 2 weeks before deemed ready for deployment at Dr. Levin's vineyard. 

The plants we used for testing were blueberries instead of grapevines, but it was still a good indicator whether the prototypes were functioning as expected. 

<img align="center" img  src="https://i.ibb.co/KDb7zvm/logan.png" width="400">  
<img align="center" img  src="https://i.ibb.co/fvvst6x/clamp.png" width="400">  
<img align="center" img  src="https://i.ibb.co/2tTt1D4/deployed-LB.png" width="800">  

</details>

---
### April 2021 - Waterjet Cut Mechanical Design

Author: Cameron Clonch

<details>
<summary>Show More</summary>

We are officially transitioning to a waterjet cutter for dendrometer manufacturing. The design of the device has been modified such that the wishbone is one piece and the slider can move within slots on the wishbone. The frame has also been condensed to one continuous piece.

</details>

---
### March 2021 - Stakeholder Dr. Levin Dendrometer Order

Author: Bryson Goto

<details>
<summary>Show More</summary>

The Dendrometer stakeholder, [Alec Levin](https://owri.oregonstate.edu/users/alexander-levin), was pleased with the progress that the Dendrometer project was making. After having a meeting with him as well as the lab director, it was decided that an order of 20 dendrometers would be made for the summer and fall growing season. The deadline for these orders would be end of May or mid June to capture the growing period of the crops. Efforts will be geared toward production and testing the system.

After the meeting, it was also discussed that telemetry is also desired via Long Range (LoRa) communication which would then upload to a Google Spreadsheet. In addition to production, progress toward telemetry will also be made aimed with a distance of 3-4 miles between the nodes and hub.

</details>

---

### February 2021 - Deployment Testing: John's House

Author: Bryson Goto

<details>
<summary>Show More</summary>

The latest version of the Dendrometer was deployed on a camellia plant for 3 days (February 3-5). Despite being winter time, the dendrometer was deployed to verify the prototype's functionality with the upgraded changes from the October deployment (including pelican box, PCB design, LED indicator, and error bug tracking). 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/55998145/108143994-d22ee680-706c-11eb-99a0-15fbe2a94318.png" width="700">   
</p>

_Displacement and temperature logged for each measurement_

<p align="center">
 <img  src="https://user-images.githubusercontent.com/55998145/108287409-d6bbd380-712e-11eb-91e8-fea6476cd692.png" width="700">   
</p>

_Displacement and Vapor Pressure Deficit (VPD) showing that despite temperature changing, displacement changes with respect to VPD_

Results:
* Consistent tracking of daily stem diameter between 15-33µm
* Error tracking reported 0 bugs during the 3 days

Overall, the results were more successful than the last deployment in which there were 0 bugs that were found in this trial compared to the October trial. This means that no measurements were excluded due to system functionality issues and all of the movements were tracked and recorded. The stem fluctuations were smaller compared to the last trial due to the time of year as well as a different plant being tested. Through this trial, more features are being planned to increase the value of the prototype such as VPD calculations as well as LoRa communication. 

</details>

---

### January 2021 - LED Indication System / HardwareX

Author: Cameron Clonch and Bryson Goto

<details>
<summary>Show More</summary>

The addition of an LED indication system is almost complete, save for a couple small issues with the code. We are continuing to work on documentation, including an instructional video, and building more prototypes. Plans for further testing on a Hydrangea plant in Corvallis, OR are set to commence in the couple weeks. Efforts are also being made to submit an open-source paper about this project to HardwareX very soon! 

</details>

---

### November 2020 - PCB Design

Author: Cameron Clonch, Mark Huynh, Bryson Goto

<details>
<summary>Show More</summary>

After performing multiday tests on a grapevine at Woodhall vineyards, we have gained several insights on current functionality of the system. The data continues to show that the dendrometer readings are largely independent of ambient temperature fluctuations and changes in grapevine diameter were recorded that match expected values. We are continuing to test the dendrometer on plants and on Pyrex cylinders to further identify necessary improvement and affirm that the data is truly temperature-independent.

For the mechanical design, we are in the process of evaluating the use of a waterjet cutter for producing dendrometer parts. If successful, the waterjet cutter could significantly reduce production time and improve accuracy in the machining process.

To improve the integration of the electronics and mechanical design, as well as to make the dendrometer more intuitive for user, we are working on incorporating an LED and push-button sensor check mechanism. Another thing that is currently being worked on is a custom PCB to connect all of the electronics. Having a custom PCB would remove the need to hand solder the wires and make it easy to connect / disconnect wires for assembling and disassembling the circuit. 

![image](https://user-images.githubusercontent.com/55998145/106064975-ae483880-609e-11eb-8e2e-c2081fc1ecdc.png)

</details>

---

### August 27, 2020 - Mechanical System Testing

Author: Cameron Clonch

<details>
<summary>Show More</summary>

The magnet and sensor are working well together and outputting accurate data when tested using a serial monitor in a controlled environment. Tests outside are being conducted on the branch of an apple tree to evaluate and refine the SD output and generate further considerations for the user interface/experience in all aspects of system design.

We have adjusted the mechanism for securing the dendrometer to the vine so that the only point of contact for the piece responsible for moving the magnet (the T-shaped part) is at the back of the vine. This will maintain that motion is only being created by one point on the vine, reducing measurement uncertainty that could otherwise be produced by something that squeezes/touches the vine at multiple points. This change also makes installation easier - the piece securing the magnet (and its mount) to the back of the vine slides onto the rods (sandwiching them), then two nuts are used to tighten the apparatus together and against the vine.

We are currently working on adding a feature that provides indication of proper setup so that all parameter requirements for the AS5311 sensor are maintained. We will also continue to perform outdoor tests and work to refine the design so that it is more user friendly and the product/process is easy to repeatedly duplicate.

![image](https://user-images.githubusercontent.com/63613841/91469055-bed25980-e847-11ea-903f-fe2bbffcedf0.png)

_24 hour test of the dendrometer in an apple tree outside_

</details>

---

### August 6, 2020 - Mechanical System Development

Author: Cameron Clonch

<details>
<summary>Show More</summary>

A mechanical design is currently being tested, and small adjustments are being made in the process. The design utilizes zero-thermal expansion carbon fiber, mitigating inaccuracies from material behaviors. It also relies on spring tension to create and track movements from diurnal changes in the grapevine. Using a spring-based design prevents friction or other barriers from impeding on the motion created by the diurnal fluctuations. 

The design is being refined based on observations and considerations for system installation/deployment (how easy it is to put on a grapevine and start getting data), stability, electrical compatibility, ease of maintenance and data collection, and improving measurement accuracy by evaluating the dendrometer's interaction with the vine/vine growth.

We are also in the process of integrating the electronics prototype with the mechanical design, as well as testing their combined functionality.

![image](https://user-images.githubusercontent.com/63613841/89564815-6d97f280-d7d2-11ea-9ae6-f970216eedaa.png)

Goals:
 1. Ensure the magnet is moving linearly and level with the AS5311 sensor, retaining the distance between the top surface of the magnet and the sensor
 2. Successfully record data from the electronics prototype when connected to the mechanical structure
 3. Run tests on a grapevine for several days to see if data is collected and evaluate the accuracy of the data output
 4. Improve installation process by installing the device on several vines and adjusting design to accommodate common issues/concerns, then create a thorough implementation guide to accompany the design for field testing
 5. Fix issues with the code/electronics erroneously outputting random numbers
6. Provide enclosure for protecting the dendrometer from weather, animals, etc. in the field

</details>

---

 ### May 2020 - Mechanical System Progression

Author: Mark Huynh
 
*  Obtained magnets for testing and currently prototyping possible structures

<details>
<summary>Show More</summary>

A mechanical engineer has been hired onto the team and is working on possible mechanical systems to attach the sensor to a grapevine on the field. Various designs are currently in discussion, including a possible clamp-style Dendrometer, while also taking into consideration past designs as well. 

Having recently obtained new 2mm pole length magnets, our team can start planning for tests to verify the resolution of the sensor. We are currently in the process of obtaining a micrometer tool in order to ensure that the outputted readings of the sensor are accurate under various conditions such as temperature.
 
</details>

---

 ### March 2020 - Loom Integration and Spring Plans

<details>
<summary>Show More</summary>

#### Loom Integration
The [Hypnos Board](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) was added to this project, which incorporates SD card and RTC functionality. In addition to this, [Loom](https://github.com/OPEnSLab-OSU/Loom) software was integrated, allowing old code to be remove and have the functionality offloaded to this library. In the future, this will potentially allow for the use of Sleep mode which allows for less power consumption once deployed.

#### Spring Plans
For this upcoming Spring, a mechanical specialist will be on-boarded for this project and will focus on the mechanics of the system. In the meantime, we are trying to get a hold of a viable magnet supplier in order to be able to perform future tests with various magnet shapes and sizes.

#### Sensor Validation
**Temperature Dependency**

The new sensor that this design is integrating is an extremely high-resolution magnetic linear sensor, the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf). According to its data sheet, along with rough in lab testing, this linear sensor is able to precisely measure linear movement with a resolution of up to ~488nm. Contrast this to the previous design, which utilized a 3048L linear potentiometer and had a precision of ~12.5 microns.

Additionally, tests have indicated that the previous design had a serious temperature dependency that resulted in inaccurate readings that prevent it from being deploy-able. In response to that, lab tests were conducted with the new sensor with temperatures ranging up to 42 degrees Celsius. The results demonstrate that this magnetic sensor has an error of ~.002% within this temperature range. As can be seen in the chart below, with fluctuating temperatures and humidity, the magnetic sensor is able to output a consistent value.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/106110218-4a099100-60ff-11eb-9895-611c672e3756.jpg" width="500">   
</p>

Contrast that to tests performed with the previous potentiometer design, where a slight fluctuation in temperature made a significant impact on the data outputted. Furthermore, the AS5311 magnetic sensor is less than half the price of the previous potentiometer.

<p align="center">
 <img  src="https://user-images.githubusercontent.com/46464630/78179697-7d638c80-7416-11ea-88e8-e06c0dc70443.png" width="500">   
</p>

Data from Version 1 Potentiometer Design. Temperature caused the displacement measurements to vary substantially.


**Measurement Accuracy**

The AS5311 sensor was tested for accuracy using digital calipers with 10 micron precision to move and track the motion of the magnet. The values produced by the calipers and the linear sensor were compared to ensure that the sensor was accurately recording the changing movements of the magnet. 

<p align="center">
 <img  src="https://user-images.githubusercontent.com/63613841/84579758-9f1db000-ad85-11ea-9e18-924bd6ce7d2f.png" width="500">   
</p>

</details>

---

 ### February 2020 - New Magnetic Sensor Testing and WiFi Integration

<details>
<summary>Show More</summary>

#### New Sensor (AS5311)
After determining that the previous potentiometer design was too temperature dependent, a magnetic linear encoder was introduced as a possible solution. 

This sensor is the [AS5311](https://ams.com/documents/20143/36005/AS5311_DS000200_2-00.pdf) and its data sheet indicates a resolution of up to ~488nm, which was much more accurate than the previous linear potentiometer. In order to confirm that this sensor is not temperature variant like the previous design, tests were run with this sensor in a controlled oven.

***(Todo: Insert graph here)***

This test was conducted with the sensor outputting serial data with a stationary magnet on top of it. Ideally, the serial output of the AS5311 should remain constant (within a range of 0-4096) which signifies that the sensor is correctly determining the magnet on top of it is not moving. 

As can be seen by the graph, with large fluctuations in temperature the sensor is able to accurately depict that the magnet on top of it is stationary.


#### Google Sheets Integration

For convenience with testing and deployment, the data that is outputted by the sensor can be logged onto a Google Sheet. This was done through interacting with [Google's Google Sheet API](https://developers.google.com/sheets/api). 

#### Plans moving Forward

While a mechanical specialist focuses on incorporating the new sensor onto the single point attachment style for future testing, the software will slowly migrate to become integrated with [Loom](https://github.com/OPEnSLab-OSU/Loom). Capabilities such as SD writing, temperature sensing, and possibly Google Sheet logging will become offloaded onto the Loom platform to allow robustness and will help will power efficiency in the future of this project.

**Mark Huynh**

</details>

---

 ### November 2019 - Sensor Testing and Redesign

<details>
<summary>Show More</summary>

#### Collar Redesign

We are moving away from the previous design to a single point attachment style.  

The old design:
![](https://user-images.githubusercontent.com/43661519/63887170-08683a00-c991-11e9-92d6-e267b45d84a0.png)<!--- {{ :assembly_1_pic2.png?200|}} -->


The first iteration of the single point style:
![](https://github.com/OPEnSLab-OSU/Dendrometer/blob/master/Pictures/Assembly%20v6.png?raw=true)<!--- {{ :assembly_1_pic2.png?400|}} -->

Drawing can be found [here](https://github.com/OPEnSLab-OSU/Dendrometer/blob/master/drawing%20v4.pdf).

There are a few reasons behind this decision. 
1. The collar design was unstable at small grape trunk diameters (<20 mm). It was unclear if even at larger diameters (20-40 mm) the collar design would have been able to withstand the usual weather and and debris from being outside in the field.

2. Moving to the single point attachment style reduces the number of components that could affect the measurement due to thermal expansion.

2. The single point attachment style greatly simplifies the design. 

The new design is loosely based off of this design by [Phytech](https://www.phytech.com/almonds) which is designed for almond orchards. The above model is designed for the small grape trunk diameter, as well as the linear motion potentiometer.

#### Sensor Testing

In October we discovered we were having some significant problems with temperature sensitivity. 



For the last month we have been doing tests on other possible linear motion potentiometers. To start, we have been testing the [P3 LMC8](https://p3america.com/lmc8-series/), [P3 LMC8R](https://p3america.com/lmcr8-series/) (same as first sensor listed but with a spring return), and [Sensata 9610](https://www.digikey.com/product-detail/en/sensata-bei-sensors/9610R3.4KL2.0/1724-1064-ND/6244983?WT.z_cid=ref_neda_dkc_buynow&utm_source=ecia&utm_medium=aggregator&utm_campaign=buynow). 

 ** Gabie Griffin **

</details>