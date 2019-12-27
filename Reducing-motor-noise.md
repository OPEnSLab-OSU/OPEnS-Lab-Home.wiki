Author: Bao Nguyen

Date: September 9, 2019

When looking for a new pump for the eDNA project, we found this tiny pump on [Amazon](https://www.amazon.com/Peristaltic-Dosing-Vacuum-Aquarium-Analytical/dp/B07HDQJT8P/ref=sr_1_4?keywords=peristaltic%2Bpump&qid=1552694540&s=gateway&sr=8-4&th=1) that delivers the desired flow-rate as well as pressure. However, the noise created by the motor is enough to corrupt all of our I2C sensors, thus hang the whole system. 

Measure to [reduce motor noise in power line](http://www.open-sensing.org/opensamplerblog/2017/8/14/accounting-for-signal-and-power-line-noise-on-an-arduino-caused-by-a-brushed-dc-motor?rq=noise) has been implemented by Mitch Nelke in the previous version of the OpenSampler. eDNA electronic inherent this design completely from Mitch. However, the motor now has the ability to corrupt data even on a separate power supply. The motor was powered with a bench power supply, while the Feather M0 and sensors are powered via laptop USB. Looking around the internet suggested that the spark at DC motor brushes are causing the interference. I found more suggestion on [StackExchange](https://electronics.stackexchange.com/questions/173085/motor-noise-interfering-with-i2c) , [GM3 Noise Suppressor](https://reprap.org/wiki/GM3_Noise_Suppressor_v1.0), [Polulu](https://www.pololu.com/docs/0J15/9). 

The first step that I took is adding one 0.1uF capacitor between the motor terminals. The motor is then run for 3 hours as an effort to shape the commuters to reduce sparks. 

| 0.1uF capacitor added    |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64558798-9e895200-d2f9-11e9-8eef-92f6dc8f289f.jpeg" width="80%" /> |

So we add more capacitors between the terminal and the casing. After that, a ferrite bead was also added on the power cable to reduce noise. The result was promising since the sensor would work around 5 inches away from the motor without hanging the whole system. This solution lasts us for around 2 months before the noise starts to corrupt the pressure sensor.


| More capacitors and ferrite bead   |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64565004-a819b680-d307-11e9-9906-bbef8df5e4c6.jpg" width="80%" /> |

Another suggestion by Kawin and Dr.John S Selker is to use a Faraday cage to block the interference. We tried with a Fanta aluminum soda can and it seems to work for a couple days before interference happens again. A solution that I should have thought of at the start, is just to move the sensor further away from the motor. The sensor is then moved to the other side of the machine, furthest away from the motor.

| Before   | After
|:-------------:|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64569094-4d855800-d311-11e9-9fb1-717ac98ee310.jpg" width="80%" /> | <img src="https://user-images.githubusercontent.com/48141945/64569469-6cd0b500-d312-11e9-8e75-3c03ac302506.jpg" width="80%" /> |

By changing just the location of the sensor, it still did not work until we purchase [TitanRF](https://www.amazon.com/Shielding-Bluetooth-Blocking-Military-Conductive/dp/B01M294MGK/ref=cm_cr_arp_d_product_top?ie=UTF8) on Amazon. 3 layers of this material around the motor is good enough for us to have a stable connection. We have been running the machine for 1 weeks now without any slowdown or fail in I2C communication.

Keep in mind when installing this material, the whole fabric is conductive. Tape the motor with Kapton tape to prevent short across the motor terminal.

| Added Faraday Fabric    |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/65361046-01f76780-dbb7-11e9-8240-01cb568f2cbd.jpg" width="80%" /> |

*update: System still works fine as of December 20th, 2019