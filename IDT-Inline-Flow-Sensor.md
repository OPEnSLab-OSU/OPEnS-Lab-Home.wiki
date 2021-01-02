Content created by **Bao Nguyen** (outdated - sensor unstable for eDNA purpose)

Date: September 20th, 2019
# [GitHub: Code + PCB](https://github.com/OPEnSLab-OSU/eDNA/tree/master/Hardware/Electrical%20Components/Sensor%20-%20Flow)

We use this inline flow sensor to measure flow for eDNA. Flow is then translated to volume which is crucial for organism quantification with environmental DNA. We were looking at the [FS1012](https://www.mouser.com/ds/2/464/IDT_FS1012-Datasheet_DST_20170720-1143610.pdf) but this product requires external amplifier and analog-to-digital converter to effectively communicate with the Feather M0. Temperature compensation for ADC and amplifier also need to be considered. After amplifying the output, the sensor would required calibration with an industry-standard flow sensor. The output voltage is then mapped to flow rate for logging data.

For the time being and the hassle of calibrating the sensor, we have decided to go with the newer version of the sensor, [FS2012](https://www.mouser.com/ProductDetail/IDT/FS2012-1002-LQ?qs=%2Fha2pyFaduh8IXQ0wUyPg0yYUomxl%252Bkavxfjh3PmzOCdGcT0F8GDAw%3D%3D). The FS2012 is factory calibrated, with I2C digital output. All we need to do is find a way to mount the sensor to the eDNA, and getting data back from it.

After reading the datasheet, the sensor works best at 5V while the I2C signal line to-and-from the Feather is only 3.3V. Here is where the [Sparkfun Logic Level Converter](https://www.digikey.com/product-detail/en/sparkfun-electronics/BOB-12009/1568-1209-ND/5673795?WT.srch=1&gclid=EAIaIQobChMIkJqT9r7g5AIVgsJkCh1T0wOSEAQYBCABEgKWxfD_BwE) comes to the rescue. This logic converter allows digital communication between a LOW and HIGH voltage system, in this case, is 5V and 3.3V. The pull up resistor for the I2C bus would only need to be on one side, either 3.3V line or 5V line but not both.

| Flow Sensor on eDNA   |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/48141945/65363545-60294800-dbc1-11e9-8334-1010b2b67ff0.jpg" width="70%" /> |


| Sparkfun Logic Level Converter     |
|:-------------:|
| <img src="https://cdn.sparkfun.com//assets/parts/8/5/2/2/12009-06.jpg" width="70%" /> |

Code to communicate with the sensor, as well as PCB design can be found on the [GitHub page](https://github.com/OPEnSLab-OSU/eDNA/tree/master/Hardware/Electrical%20Components/Sensor%20-%20Flow).

