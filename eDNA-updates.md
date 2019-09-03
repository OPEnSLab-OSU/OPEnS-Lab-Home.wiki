## eDNA - PolyWAG Updates
#### July 14, 2019 eDNA New filter Update
Author: Bao Nguyen

<img align="right" src="https://user-images.githubusercontent.com/48141945/64194967-35a36500-ce35-11e9-890b-f9dd93e92ed3.jpg" width="25%">

#### April 30, 2019 WIFI, TPIC and Programming Mode Switch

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



