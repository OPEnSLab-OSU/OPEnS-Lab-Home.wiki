When looking for a new pump for the eDNA project, we found this tiny pump on [Amazon](https://www.amazon.com/Peristaltic-Dosing-Vacuum-Aquarium-Analytical/dp/B07HDQJT8P/ref=sr_1_4?keywords=peristaltic%2Bpump&qid=1552694540&s=gateway&sr=8-4&th=1) that deliver the desired flow-rate as well as pressure. However, the draw is the noise created by the motor is enough to corrupt all of our I2C sensors, thus hang the whole system. 

Measure to [reduce motor noise in power line](http://www.open-sensing.org/opensamplerblog/2017/8/14/accounting-for-signal-and-power-line-noise-on-an-arduino-caused-by-a-brushed-dc-motor?rq=noise) has been implemented by Mitch Nelke in previous version of the OpenSampler. eDNA electronic inherent this design completely from Mitch. However, the motor now has the ability to corrupt data even on separate power supply. The motor was powered with a bench power supply, while the Feather M0 and sensors are powered via laptop USB. Looking around the internet suggested that the spark at DC motor brushes are causing the interference. I found more suggestion on  
 [StackExchange](https://electronics.stackexchange.com/questions/173085/motor-noise-interfering-with-i2c) , [GM3 Noise Suppressor](https://reprap.org/wiki/GM3_Noise_Suppressor_v1.0), [Polulu](https://www.pololu.com/docs/0J15/9). 

The first step that I took is adding one 0.1uF capacitor between the motor terminals.

| 0.1uF capacitor added    |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/64558798-9e895200-d2f9-11e9-8eef-92f6dc8f289f.jpeg" width="80%" /> |


