## eDNA - PolyWAG Updates
#### July 14, 2019 eDNA New filter Update

#### April 30, 2019 TPIC and Programming Mode Switch

We have made some solid process since week 4. Bugs on hardware and software are slowly identified and fixed.
On the hardware side, we are able to run the TPIC and the WIFI at the same time. However, this requires separating the WIFI pins completely from the TPIC pins. This takes away two more pins from the Feather. The SPI pins slowly shows unusable when WIFI is activated in the system. With the rewiring, we have the WIFI, TPIC, and motor all working as expected.

Future development on the hardware include rewiring the TPIC, and also the motor to free pin 13. Then we are planning to add one WAKE/NO SLEEP switch to manually wake up the Power Board while keeping the SQW of the RTC functional. The sketch is included below. We are also planning to use a latch valve for the water intake to reduce power consumption. This valve will need to be driven by an H-bridge. To reduce the number of pin use, this H-bridge would be driven by the first TPIC since we still have 6 more registers available. The sketch is also included below.

|       |        |
| ------------- |:-------------:|
| <img src="https://user-images.githubusercontent.com/43661519/63887809-782af480-c992-11e9-9a5d-a8e77a4c1a94.jpg" width="500px">     | <img src="https://user-images.githubusercontent.com/43661519/63887867-9133a580-c992-11e9-8b69-a031094d850c.jpg" width="500px"> |

This post is development note. Actual product will depend on later update.

Peace out,
Bao Nguyen

