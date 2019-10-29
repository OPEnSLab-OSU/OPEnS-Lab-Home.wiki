# RFID Moisture | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RFID-Moisture-updates) | [Github](https://github.com/OPEnSLab-OSU/)
Project Leads: Brett Stoddard

## Overview

An overview of the project.

### Current Problem

Overwatering is ubiquitous in agriculture. Whole fields are grossly overwatered to ensure that no single plant experiences water stress. Farmers typically overwater their crops by 20-50% as a precautionary measure6. Higher yields and low water costs make this behavior rational. However, recent improvements in water sensors and precision irrigation will make it possible to significantly reduce agricultural water use while maintaining yields.

According to the World Wildlife Fund, agriculture consumes 70% of the planet’s accessible freshwater1. For comparison, 8% of water is used municipally for drinking, sewage and industry. In water strained regions like California, Northern China, and Pakistan, increasing agricultural and municipal demands compete for a finite waters supply.

Another impact of overwatering is agricultural runoff. When soil is oversaturated, the resulting runoff carries environmentally hazardous pollutants and fertilizer into local water systems. Fertilizers consist of nitrogen-based compounds that are harmful to freshwater ecosystems. This runoff also depletes soil of its nutrients, further exacerbating the need for fertilizer.

Precision irrigation systems exist and can substantially reduce agricultural water use; the current bottleneck for these systems is soil moisture data. Without corresponding moisture data the water savings for these systems largely go unrealized. The soil moisture sensors that exist are either too costly, obstructive, or too inaccurate to use in conjunction with precision irrigation. In the following section we describe these limitations.

### Current Solutions

The two primary solutions for soil moisture data have been capacitance probes and satellite imaging. Capacitance probes are the industry standard for taking cheap, accurate soil moisture measurements; however, capacitance probes require a continuous supply of power and often need to be checked manually. These sensors are relatively cheap but installing the number of probes necessary for a precision irrigation grid is costly. For these reasons capacitance probes are impractical for large area moisture sensing.

Satellite imaging is a cost-effective solution, but the results from these images come sporadically (less than once per day) and have low granularity (measure on a hectare scale). For these reasons they are ineffective for managing water usage on a day-to-day basis.

### Objectives

OPEnS RFID aims to address these issues by providing a cheap, wireless, battery-less solution to large area moisture sensing. OPEnS RFID integrates the newest advances in ultra-high frequency (UHF) radio frequency identification (RFID) technology into our sensors, which make them a fraction of the cost of other sensors.

## Outcomes

What are the results of the project? Include any graphs and pictures.

## Future

This section includes the future expectations of this project.

## Resource List

*  List of resources used

*  [RFID GitHub](https://github.com/stoddabr/SparkFun_Simultaneous_RFID_Tag_Reader_Library)

*  [Simultaneous RFID Tag Reader Hookup Guide](https://learn.sparkfun.com/tutorials/simultaneous-rfid-tag-reader-hookup-guide)

*  [RFID Dogbone Sandwich](http://www.open-sensing.org/rfidmoistureblog/2017/8/9/shield-sandwich-for-dogbone-tags)

*  [ThingMagic Nano Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/ID/Nano_Design_Guide_rev01E.pdf)

### Tutorials

*  Tutorials helpful for the project

*  ex. [Learning About Adafruit Feathers](https://learn.adafruit.com/adafruit-feather)

## Keywords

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
