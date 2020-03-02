### March 2, 2020 - TSL 2591 and NVDI
Author: **Brendan Miller, Colton Shaw, and Alyssa Berquist**
<details>
<summary>Update</summary>
An initial design for the case has been printed. We are now adding the TSL 2591 light sensor to measure the amount of sunlight while the spectroscopy sensor continues to read the light reflected from the ground. The data from the TSL will help us calibrate Weed Warden to work under any light conditions. <br />
<br />
We are also calculating the normalized difference vegetation index (NDVI) and the NDVI with the blue wavelengths. Testing will be done to see if the NVDI will help Weed Warden differentiate between what is a live plant and what is not. <br /> 
<br />
A new member has joined our team! Zachery McLaughlin is an Electrical Engineering student here at Oregon State University, and he will be assisting the electrical tasks of this project.

</details>

### January 8, 2020 - Lab testing
Author: **Brendan Miller, Colton Shaw, and Alyssa Berquist**
<details>
<summary>Update</summary>
A string of in-lab testings have been conducted in order to have lighting as a control. The tests concluded in erroneous data collected by the triad. We honed in on the problem which was insufficient lighting. Most tests will be conducted outside. 

We have created an algorithm that can now distinguish artificial green from plant green!

The weed warden enclosure has been drawn up and is ready for printing. Thanks Alyssa!

</details>

### January 8, 2020 - A Larger Team
Author: **Brendan Miller, Colton Shaw, and Alyssa Berquist**
<details>
<summary>Update</summary>
Back from the holiday, our team is back in full throttle.

In the coming weeks, a new enclosure will be designed and printed using a 3D printer. 

Future development of Weed Warden is dependent on the shipment of the UV lights that will be mounted onto the Weed Warden. An unexpected issue arose with the last shipment of UV lights, delaying our testing of our near-IR detection algorithm.  

Pseudocode has been developed for the Weed Warden, as shown below.
![pasted image 0](https://user-images.githubusercontent.com/10968117/72021391-c4305480-3222-11ea-8ff9-d7d69b19335a.png)
</details>

### December 4, 2019 - A Larger Team
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
This week we have added Alissa Bergquist onto our WeedWarden Project. She will be working on the mechanical aspects of the project. Welcome to the team Alissa!

Gathering as much data with the triad and TTL have been the main task this week. At the start of next year we will have another member join us who will be involved in creating an algorithm to enhance our weed detecting ability. In order for this to happen, massive amount of data must be collected.

</details>

### November 18, 2019 - Infrared Testing
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
* New software and hardware components are being implemented and await testing

A set of LEDs will be mounted onto the outside of the enclosure in order to increase the detection of vegetation. With data collected from testing with these new lights, we will be able to calibrate our software. 

The aforementioned PCB design has been completed.
The near-infrared sensor is still in development.
</details>

### November 13, 2019 - PCB and Infrared Development
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
A schematic for the WeedWarden is being developed in order to produce a PCB to consolidate wiring for our sensors. 

Field tests have been conducted successfully and the data collected has been added to our database which will be used for further tailoring of sensing. 

The near-infrared sensor is still in development.
</details>

### November 6, 2019 - Extra functionality and testing
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
Plants reflect green and near-infrared light, both of which our Weed Seeker has the ability to sense. Instead of using only UV light to sense weeds, we will be collecting data to incorporate the visible and IR spectrum.

WeedWarden is now using Loom 2, and after every ten seconds a picture is taken and data is stored. Both the data and pictures are clearly labeled to distinguish them from the data taken every two seconds.

A wagon mount was built to easily use the two sensors side by side and remain at a constant height. The sensors are spread three feet apart and are two feet off the ground.
</details>

### October 21, 2019 - Loom 2 migration and a second prototype
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
We are currently in transition from Loom to Loom 2.

The second prototype of the WeedWarden is complete. This second WeedWarden will allow us to field tests more effectively by doubling our ability to gathering data.

### September 10, 2019 - TTL Weatherproof Camera not saving a picture to SD
Author: **Brendan Miller and Colton Shaw**

To resolve this issue, I looked at how I split the camera setup and the snapshot function. The issue was that no new pictures were actually being taken, and the pictures would either be repetitive or would not save properly. By splitting up the functions the camera would not reset after each picture and would send the same or corrupted image to be saved. Instead of keeping these split, combining the functions allowed the camera to reset properly in order to take a new picture.
</details>

### September 20, 2019 - Weather Proof Container
Author: **Brendan Miller and Colton Shaw**
<details>
<summary>Update</summary>
We have migrated from our cardboard box to a more professional plastic container that houses all the nonwaterproof components of WeedWarden. On top of the box is the mounted TTL Weatherproof camera, and connected to the sides is a power switch and a 5V power source. Given that the front of the container is clear plastic, the triad sensor will be able to detect color with no issue.
</details>