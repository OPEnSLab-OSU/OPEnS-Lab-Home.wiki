## OPEnSampler Updates

### July 30, 2020 - First spin against COVID-19
Author: Bao Nguyen
  * The OpenSampler code and hardware will be modified slightly for sewage water sampling

<details>
<summary>Show More</summary>

Check out this quick article to see what sewage water can tell you: [Coronavirus found in Paris sewage points to early warning system](https://www.sciencemag.org/news/2020/04/coronavirus-found-paris-sewage-points-early-warning-system)

Due to the serge in sampling machines, we are taking the OpenSampler for a spin and get it ready for tough manhole environment.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48141945/88981945-f7e4d180-d27b-11ea-9d38-a9631c99ffae.jpg"  width="70%" />
</p>

Deployment is planned for early next week. After the first deployment, we will redesign OpenSampler to COVID Sampler with minimal hardware for much smaller footprint.

<p align="center">
  <img src="https://user-images.githubusercontent.com/48141945/88981581-1f876a00-d27b-11ea-8b5e-87546cb9e217.jpg"  height="600px" />
<img src="https://user-images.githubusercontent.com/48141945/88981582-1f876a00-d27b-11ea-93d2-e4e4eef00da5.jpg"  width="60%" />
</p>

That is Hadi, our hardware lead and Bao is behind the camera.

</details>

---


<img align="right" src="https://user-images.githubusercontent.com/48141945/74388982-b043b980-4db1-11ea-812b-d5f3bf3352e8.JPG" width="26%">

### January 28, 2020 - Changing tubing vendor
Author: Bao Nguyen
  * McMasterCarr PE tubing seem to hold up better

<details>
<summary>Show More</summary>

In the past, the project has been using PE tubing from HomeDepot as local and cheap source for PE tubing. However, the tubing seem to fail after some time. The tube would start to crack and eventually lead to a major system leak/failure.

Here are the picture of a crack with [HomeDepot PE tubing](https://www.homedepot.com/p/Everbilt-1-4-in-O-D-x-1-6-in-I-D-x-25-ft-Polyethylene-Tubing-701873/207144363).
![2016_0513_014408_001](https://user-images.githubusercontent.com/48141945/74388982-b043b980-4db1-11ea-812b-d5f3bf3352e8.JPG)

To address this, we found better quality PE tubing from [McMasterCarr](https://www.mcmaster.com/5181k39).

| From HomeDepot                    |
|-------------------------------|
| ![20200115_161123](https://user-images.githubusercontent.com/48141945/74389191-4aa3fd00-4db2-11ea-8017-8d81e28aa9a8.jpg) |

| From McMasterCarr                     |
|-------------------------------|
| ![20200115_161110](https://user-images.githubusercontent.com/48141945/74389188-4a0b6680-4db2-11ea-9559-417561980a9c.jpg) |

</details>

---

### December 23, 2019 - Sequence review
Author: Bao Nguyen
  * Internal pressure is high when pushing water to bags

<details>
<summary>Show More</summary>

<img align="right" src="https://user-images.githubusercontent.com/48141945/71380359-b5d80c80-2583-11ea-9ab4-97e4220be16e.jpg" width="30%">

The machine is programmed to run a demo sequence for AGU which includes FLUSH -> VACUUM -> FLUSH -> SAMPLE. However, we have noticed that during the sample sequence, some water is getting pushed to another main-valve connector tubing. We ran some crude pressure test with the setup on the right. The flush valve is disconnected and the main tube is extended to a vertical tube for water level as a pressure gauge. Running normal AGU SAMPLE sequence from valve 1 to 3, the water column was around 1m, which [converts](https://www.convertunits.com/from/PSI/to/water+column+[inch]) to 1.42 psi.

With high internal pressure is that water might get pushed to other main-valve connector and introduce contamination for later run. By slowing the motor down, we allow more time for water to go through the valve that connected to the target bag but will lower the overall flow-rate. To meet the EPA requirement for attaining representative samples of suspended sediments, the required flow-rate for this 11/64" ID tubing is 550+ mL/min [[Link](http://www.open-sensing.org/opensamplerblog/2017/8/30/nhk8xqiawnmvm1xz3hcew7boq2mboy)]. More testing will be done to determine if slowing the motor down is a viable option.

</details>

---

### November 22, 2019 - Push-to-connect bag + Lock
Author: Bao Nguyen
  * New bag connection design and mechanical support

<details>
<summary>Show More</summary>
Check out our new design for the bag. User can now quickly swap the bag with only one pull and one push. 

The lock is 3D printed and the push-to-connect is off the shelf just like the bag cap.

<img src="https://user-images.githubusercontent.com/48141945/69453014-e6741e80-0d17-11ea-86ac-e7ebb00a1f7d.jpg" width="90%" />

More information of the update can be found on [eDNA Update](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-updates#november-15-2019---testing-new-voltage-regulator-for-edna-logic-module)

</details>

---

<img align="right" src="https://user-images.githubusercontent.com/48141945/69107199-73bc2800-0a25-11ea-9a95-4245f6efa430.jpg" width="20%">

### November 21, 2019 - New Logic Module under testing
Author: Bao Nguyen
  * Testing new voltage regulator for Logic Module

<details>
<summary>Show More</summary>
The previous voltage regulator was a bit bulky and overpower. The LM2575Sx-5.0 was rated for 1A continuous, but provide less than 78% efficiency at 100mA normal draw from the Feather. The old design also use large inductor, as well as capacitors that increase the total height of the system.

<img src="https://user-images.githubusercontent.com/48141945/69107909-cf87b080-0a27-11ea-8c3d-b6fdffc2d380.jpg" width="50%" />

More information of the update can be found on [eDNA Update](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-updates#november-15-2019---testing-new-voltage-regulator-for-edna-logic-module)

</details>

---

### November 14, 2019 - OPEnSampler get revised using design from eDNA
Author: Bao Nguyen
  * OPEnSampler get re-modeled based on the eDNA electronic and hydraulic

<details>
<summary>Show More</summary>
Here is a sneak peak of the new design. Hadi has been working hard on the project and we have made great design chances in comparison to the previous version.

![20191115_101247](https://user-images.githubusercontent.com/48141945/68971699-f7181800-079e-11ea-9786-e22e98e155ee.jpg)

![20191115_101339](https://user-images.githubusercontent.com/48141945/68971700-f7181800-079e-11ea-93d4-460954d05b6d.jpg)

![20191115_101406](https://user-images.githubusercontent.com/48141945/68971701-f7b0ae80-079e-11ea-8707-8a8c7a817fd0.jpg)

More update will be posted later!!!
</details>

---

### [Updates for previous development](http://agsci-labs.oregonstate.edu/openslab/category/opensampler/)

Thank you Mitch Nelke, for setting the ground work for the machine. He was the first hardware developer for the previous versions of the OPEnSampler before the OPEnSlab decided to migrate to GitHub.