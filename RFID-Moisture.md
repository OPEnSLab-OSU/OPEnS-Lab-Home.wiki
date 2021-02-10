# RFID Moisture | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RFID-Moisture-updates) | [Github](https://github.com/OPEnSLab-OSU/RFID-VWC/tree/master)
Project Team:

Electrical & Firmware Lead: **Natalie Clouse**

Mechanical Lead: **Max Chu**

## Overview

<img align="right" src="https://github.com/OPEnSLab-OSU/RFID-VWC/blob/master/Documentation/picture%20of%20project.jpg" width="50%" height="25%">

OPEnS RFID aims to address common overwatering and financially demanding issues to agricultural grown by providing a cheap, wireless, battery-less solution to large area moisture sensing. OPEnS RFID integrates the newest advances in ultra-high frequency (UHF) radio frequency identification (RFID) technology into our sensors, which make them a fraction of the cost of other sensors. When set up on an irrigation boom at a common greenhouse, all moisture processing can be done locally onboard a powerful microcontroller, allowing for precise and autonomous control over the watering of these crops.

### Current Problem

Overwatering is ubiquitous in agriculture. Whole fields are grossly overwatered to ensure that no single plant experiences water stress. Farmers typically overwater their crops by 20-50% as a precautionary measure. Higher yields and low water costs make this behavior rational. However, recent improvements in water sensors and precision irrigation will make it possible to significantly reduce agricultural water use while maintaining yields.

According to the World Wildlife Fund, agriculture consumes 70% of the planet’s accessible freshwater1. For comparison, 8% of water is used municipally for drinking, sewage and industry. In water strained regions like California, Northern China, and Pakistan, increasing agricultural and municipal demands compete for a finite waters supply.

Another impact of overwatering is agricultural runoff. When soil is oversaturated, the resulting runoff carries environmentally hazardous pollutants and fertilizer into local water systems. Fertilizers consist of nitrogen-based compounds that are harmful to freshwater ecosystems. This runoff also depletes soil of its nutrients, further exacerbating the need for fertilizer.

Precision irrigation systems exist and can substantially reduce agricultural water use; the current bottleneck for these systems is soil moisture data. Without corresponding moisture data the water savings for these systems largely go unrealized. The soil moisture sensors that exist are either too costly, obstructive, or too inaccurate to use in conjunction with precision irrigation. In the following section we describe these limitations.

### Hardware Description 
The main components of this system are the Passive RFID Tags, RFID reader, Adafruit Feather M0, and a relay. Passive RFID tags are inserted into the soil of a potted plant the rest of the components are housed in a pelican case that is attached to an irrigation boom with the antenna also attached to the boom. Inside the pelican case the relay, feather M0 LoRa, hypnos board, and RFID reader are stacked on top of each other. The feather M0 gets power via a 5V 2A AC to DC wall power adapter through micro USB the feather then supplies the hypnos and the relay with 3.3V and the RFID reader with 5V. 

<img align="center" src="https://github.com/OPEnSLab-OSU/RFID-VWC/blob/master/Documentation/labled_boards.jpg" width="30%" height="30%"> 

Block Diagram

<img align="center" src="https://github.com/OPEnSLab-OSU/RFID-VWC/blob/master/Documentation/BLOCKDIAGRAM.jpg" width="65%" height="50%">

### Current Solutions

The two primary solutions for soil moisture data have been capacitance probes and satellite imaging. Capacitance probes are the industry standard for taking cheap, accurate soil moisture measurements; however, capacitance probes require a continuous supply of power and often need to be checked manually. These sensors are relatively cheap but installing the number of probes necessary for a precision irrigation grid is costly. For these reasons capacitance probes are impractical for large area moisture sensing.

Satellite imaging is a cost-effective solution, but the results from these images come sporadically (less than once per day) and have low granularity (measure on a hectare scale). For these reasons they are ineffective for managing water usage on a day-to-day basis.

## Outcomes

### Initial Adafruit STEMMA Soil Moisture Sensor Trial

<img align="right" src="https://user-images.githubusercontent.com/39818100/76660138-75aa7980-6535-11ea-9021-8e6f23285102.png" width="30%">

Initial field testings were done with the Adafruit Capacitive I2C Soil Moisture sensors at Peoria Gardens, mapped to their subjective 1-5 rating scale, where 1 is considered very dry and 5 is considered very wet. The Adafruit Capacitive Soil Moisture sensors contain 10-bits of resolution, designed to serve as the control for the RFID Soil Moisture sensor moisture correlation. The idea behind these data points is to provide accurate mapping of the RFID sensor soil moisture to the proven Adafruit Capacitive I2C Soil Moisture sensor. Updates on these correlations can be found in the Updates page.

### Proven Correlation with the 5TM Moisture Sensor

After conducting 48 trials at 9 moisture levels, the data showed a correlation between the RFID tag's sensor values and the 5TM's measure of relative permittivity. This implies that SmarTrac's Dogbone RFID tags are sensitive enough to be used as a moisture sensor. Using the linear, empirically derived equation to map the RFID values to the 5TM,g(x), and then the Topp  equation (Topp et al 1980) to map from relative permittivity to volumetric water content (VWC),f(x), the equation relating the RFID to VWC is below:

f(g(x)) = -8.82803×10^-8*x^3 -2.47337*10^-5*x^2 -3.88447*10^-3*x+0.306477

### Field Testing

After the correlation was proven in the lab, the team traveled up to OSU's Hermiston Agriculture Research Center to conduct field tests. Using a portable version of the RFID reader that sent data to a companion app over Bluetooth, we read the RFID tags and moisture values as a center pivot irrigation arm passed over. Using this app, we were able to visualize the water seeping down to the depth of the tag.

## Future

### Market Opportunity

Total Available Market (TAM): International capital-intensive agriculture. Regions that use modern agricultural practices are more likely to adopt our sensor system. To realize the full water savings, it is necessary that the OPEnS RFID System work in tandem with high-precision irrigation systems. Places and industry segments which already use applied irrigation are more likely to adopt our system. For example, center pivots can be easily retrofitted with variable rate nozzles and variable rate rotation motors to provide high precision water application.
TAM.PNG

Serviceable Available Market (SAM): Agriculture in California and the Pacific Northwest. Most US agricultural output occurs between the two aforementioned regions. OPEnS Sensors would be ideal for roughly $14 billion of agricultural output.

Serviceable Obtainable Market (SOM): Our first market will be focused on potato growers in Southeastern Washington and Northeastern Oregon, with a regional agricultural annual output of approximately $650 million. We plan to capture 20% of this market in the first two years of commercial production.

It will be a priority for our company to get endorsed by the Potato Commission of Oregon and Washington which will greatly expedite adoption. After the system is tested using potatoes, an ideal crop, we intend to branch out to other water intensive crops with and without canopies.

### Additional Projects

The correlation between the SmartTrac Dogbone RFID tags to soil moisture sensor can lead to many different projects for the OPEnS Lab. Currently for RFID Irrigation System, soil moisture data is done locally onto the system via an onboard microSD card, running autonomously. On an Irrigation System with cellular connectivity, a TCP connection can be made on the system, streaming moisture value data onto a Google spreadsheet rather than a local .csv file. This can lead to a more manual control on the irrigation boom as well. With internet connectivity, a GUI can be implemented to adjust different calibration curves of the RFID tags, thus changing the rate of plant watering.

## Resource List

*  [RFID GitHub](https://github.com/mattguo5/RFID-VWC)

*  [RFID Dogbone Sandwich](http://www.open-sensing.org/rfidmoistureblog/2017/8/9/shield-sandwich-for-dogbone-tags)

*  [ThingMagic Nano Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/ID/Nano_Design_Guide_rev01E.pdf)

### Tutorials

*  [Simultaneous RFID Tag Reader Hookup Guide](https://learn.sparkfun.com/tutorials/simultaneous-rfid-tag-reader-hookup-guide)

## Keywords

* RFID

* Dogbone

* Soil Sensor

## References

*   Water Scarcity.” WWF, World Wildlife Fund, 2018, www.worldwildlife.org/threats/water-scarcity.

*   Karthikeyan, L., et al. “Four Decades of Microwave Satellite Soil Moisture Observations: Part 1. A Review of Retrieval Algorithms.” Advances in Water Resources, vol. 109, 2017, pp. 106–120., doi:10.1016/j.advwatres.2017.09.006.

*   “SMAP: Specifications.” NASA, NASA, 2 June 2015, smap.jpl.nasa.gov/observatory/specifications/.

*   “ECH2O 5TM | Soil Moisture and Temperature Sensor | METER Environment.” METER, 2017, www.metergroup.com/environment/products/ech2o-5tm-soil-moisture/.

*   “Gravity: Analog Capacitive Soil Moisture Sensor- Corrosion Resistant.” DFRobot, www.dfrobot.com/product-1385.html.

*   Kelly, J. (2016). Addressing Data Resolution in Precision Agriculture (Doctoral dissertation). Retrieved from Oregon State University. (https://ir.library.oregonstate.edu/downloads/bv73c3274). Corvallis Oregon: Oregon State University.

*   Gollehon, Noel, et al. Water Use and Pricing in Agriculture. Economic Research Service [US], www.ers.usda.gov/webdocs/publications/41964/30286_wateruse.pdf?v=41143.

*   “US Water Supply and Distribution.” US Water Supply and Distribution Factsheet, University of Michigan Center for Sustainable Systems, Aug. 2017, css.umich.edu/sites/default/files/U.S._Water_Supply_and_Distribution_Factsheet_CSS05-17_e2017.pdf.

*   Topp, G.C., J.L. David, and A.P. Annan 1980. Electromagnetic, Determination of Soil Water Content: Measurement in Coaxial Transmission Lines. Water Resources Research 16:3. p. 574-582.

*   Meter Environment. ECH2O 5TM Soil Moisture and Temperature sensor. https://www.decagon.com/en/soils/volumetric-water-content-sensors/5tm-vwc-temp/

*   SmartTrac. Sensor Dogbone. https://www.smartrac-group.com/sensor-dogbone.html

*  *Mariotte, E. (1679). Essais de Physique : ou Mémoires pour servir à la science des choses naturelles, Paris.*
