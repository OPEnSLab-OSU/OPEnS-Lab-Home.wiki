## eDNA - PolyWAG Updates
### July 19, 2019 Filter - New Filter Setup
Author: Kawin P. and Bao Nguyen
  * New design for inverted casing that will fully submerge filter in alcohol

<details>
<summary>Show More</summary>
Kawin and I just completed a new filter set up and ready for more testing. Here are some development notes that had in the past month.
 
#### Problem:
The filter, when oriented in the upright position as shown below provides better air drying capability. However, as we have demonstrated, the alcohol would flow right through the unclogged filter. This problem motivated us to explore other alternatives. 

One design adjustment we have come up with involves inverting the filtering unit.  However, this design consideration poses another challenge: The remaining water in the filter casing would dilute the high concentration of alcohol. So how exactly do you get water out of the filtering unit? 

Our solution is to use a 3D printed mass to displace the unwanted volume inside the filtering unit. This reduces the amount of water retained in the filtering unit after the sample state, which ensures that the concentration of alcohol when injected in the preserve state is at its maximum.

| Filter Orientation     |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64197186-3e4a6a00-ce3a-11e9-9e1a-a367b78b036e.png" width="60%" /> |

#### Attempt 1: We try to fill the air gap with ABS printed design. A vial septum is also added to act as a weak check valve. It took us many fail designs to get to the tight fit version.



</details>


### June 29, 2019 Filter - Alcohol Issue
Author: Bao Nguyen
  * Low alcohol retention in upright unclogged filter

<details>
<summary>Show More</summary>

#### Problem
Dr. Taal and I just went on the first field test for the eDNA. The website and the tubing worked without any leak. We weren't able to reach 10 psi even though the total filtered volume was more than 1.3L. With the filter was not completely clogged, the alcohol did not retain in the filter. The filter used for the field test is also larger in pore size in comparison to the one we have before. 

When the machine is first designed, we were always aiming for the filter getting clogged before injecting alcohol. However, in clear water, the filter failed to reach stop pressure and was stopped with a timeout. With little sediment on the filter, the alcohol just went through in preservation step. 

#### Possible solution
In the next week, we are planning to test a new filter orientation and design. Originally, I have an idea about inverting the filter, then the water/air/alcohol can be pushed from bottom up. However, this design does not allow us to dry the filter and the alcohol solution will get diluted. A solution to that problem is getting rid of all of the air gap in the filter casing. I have talked to Dr.John, and he suggested me to use silicone to fill the larger gap. The smaller gaps will be tested with just a straw and see if the design will perform well under pure ethanol. 

So the plan for next week and the week after that is to made and test the new filter orientation/design. Inverting the filter will let us keep the filter fully submerged in alcohol and no contact with air.

</details>


<img align="right" src="https://user-images.githubusercontent.com/48141945/64194967-35a36500-ce35-11e9-890b-f9dd93e92ed3.jpg" width="25%">

### April 30, 2019 WIFI, TPIC and Programming Mode Switch

Author: Bao Nguyen

  * Physically preventing Feather from going to sleep and using latching solenoid valve to reduce power consumption

<details>
<summary>Show More</summary>

We have made some solid process since week 4. Bugs on hardware and software are slowly identified and fixed. originally, the WIFI module and the TPICs were sharing the same SPI pins. This has resulted in only once component can be used in one specific code, either WIFI or TPICs. By separating WIFI pins completely from TPICs pins, we are able to run both of them at the same time. However, this takes away two more pins from the Feather. With the rewiring, we have the WIFI, TPIC, and motor all working as expected.

Future development on the hardware include rewiring the TPIC, and also the motor to free pin 13. Then we are planning to add one WAKE/NO SLEEP switch to manually wake up the Power Board while keeping the SQW of the RTC functional. The sketch is included below. We are also planning to use a latch valve for the water intake to reduce power consumption. This valve will need to be driven by an H-bridge. To reduce the number of pin use, this H-bridge would be driven by the first TPIC since we still have 6 more registers available. The sketch is also included below.

The TPIC when activated will sink current (ground the pin, active low), but the H-Bridge is active high. To accommodate this, we add inverters to flip the logic. This two inverters will be power with 5V, which will be switched off when the Feather is as sleep.

|       |        |
| ------------- |:-------------:|
| <img src="https://user-images.githubusercontent.com/43661519/63887809-782af480-c992-11e9-9a5d-a8e77a4c1a94.jpg" width="500px">     | <img src="https://user-images.githubusercontent.com/43661519/63887867-9133a580-c992-11e9-8b69-a031094d850c.jpg" width="500px"> |

This post is development note. Actual product will depend on later update.

</details>



