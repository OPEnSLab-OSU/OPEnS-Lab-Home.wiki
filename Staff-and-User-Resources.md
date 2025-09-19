# Utilizing the OPEnS Lab

## Quick Safety References

*  [Shop Safety Rules](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Shop-Safety-Rules)

*  [OPEnS Lab Safety Page](https://open-sensing.org/opens/lab-access/access-safety)

## Electronics, An Overview

Where to buy electronic components:
* [Sparkfun](https://www.sparkfun.com/account/make) (They offer an academic discount if you 
make a student account)
* [Adafruit](https://www.adafruit.com/)
* [Fritzing](http://fritzing.org/home/)

[Power Budget Instructions](https://docs.google.com/document/d/1jxpFynkOkrwNhAQKbfd7gO7529ifFAQ9Ym_0g3THln4/edit?usp=sharing)

[How to Calculate Continuous Current at a Specific Temperature](https://drive.google.com/file/d/1s4OETVdw3oHwBO_ZEFaE3LyY4RLYND5E/view?usp=sharing)

<details>
<summary>Upgrade your gray matter: Watch these videos on electronics </summary>

MAKE presents: Ohm's Law

[![MAKE presents: Ohm's Law](https://img.youtube.com/vi/-mHLvtGjum4/0.jpg)](https://www.youtube.com/watch?v=-mHLvtGjum4)


MAKE presents: The Resistor

[![MAKE presents: The Resistor](https://img.youtube.com/vi/VPVoY1QROMg/0.jpg)](https://www.youtube.com/watch?v=VPVoY1QROMg)


MAKE presents: The Capacitor

[![MAKE presents: The Capacitor](https://img.youtube.com/vi/ZYH9dGl4gUE/0.jpg)](https://www.youtube.com/watch?v=ZYH9dGl4gUE)


MAKE presents: The Multimeter

[![MAKE presents: The Multimeter](https://img.youtube.com/vi/BW3Wj7UD-_s/0.jpg)](https://www.youtube.com/watch?v=BW3Wj7UD-_s)


Collin's Lab: Schematics

[![Collin's Lab: Schematics](https://img.youtube.com/vi/9cps7Q_IrX0/0.jpg)](https://www.youtube.com/watch?v=9cps7Q_IrX0)


Collin's Lab: Breadboards and Perfboards

[![Collin's Lab: Breadboards and Perfboards](https://img.youtube.com/vi/w0c3t0fJhXU/0.jpg)](https://www.youtube.com/watch?v=w0c3t0fJhXU)


Collin's Lab: Switches

[![Collin's Lab: Switches](https://img.youtube.com/vi/S2AHimvbovI/0.jpg)](https://www.youtube.com/watch?v=S2AHimvbovI)


MAKE presents: The LED

[![MAKE presents: The LED](https://img.youtube.com/vi/P3PDLsJQcGI/0.jpg)](https://www.youtube.com/watch?v=P3PDLsJQcGI)


Collin's Lab: Soldering

[![Collin's Lab: Soldering](https://img.youtube.com/vi/QKbJxytERvg/0.jpg)](https://www.youtube.com/watch?v=QKbJxytERvg)


Circuit Skills: Electronics Enclosures

[![Circuit Skills: Electronics Enclosures](https://img.youtube.com/vi/jzs2Zo_mc4c/0.jpg)](https://www.youtube.com/watch?v=jzs2Zo_mc4c)

</details>

## Sensors/Actuators/Communication Platforms Commonly Used @ OPEnS Lab
See [Loom Hardware Support](https://github.com/OPEnSLab-OSU/Loom/wiki/Hardware-Support) for more details.
<details>
<summary>Sensors</summary><br>

* Accelerometer, 14-bit (MMA8451): [Buy](https://www.adafruit.com/product/2019), [Learn](https://learn.adafruit.com/adafruit-mma8451-accelerometer-breakout)
  * OPEnS projects utilizing the sensor: [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet), [Slide Sentinel](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Slide-Sentinel)
* [Accelerometer, 3-Axis "nano" (LIS3DH)](https://www.sparkfun.com/products/13963)
* [Accelerometer/Gyroscope, 3-Axis Analog (MPU6050)](https://www.amazon.com/MPU-6050-MPU6050-Accelerometer-Gyroscope-Converter/dp/B008BOPN40/ref=asc_df_B008BOPN40/?tag=hyprod-20&linkCode=df0&hvadid=309773039951&hvpos=1o2&hvnetw=g&hvrand=3728702383655605371&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1024429&hvtargid=pla-366166873147&psc=1)
* [Accelerometer/Magnetometer, 3-Axis  (FXOS8700CQ)](https://www.adafruit.com/product/3463)
* [Accelerometer/Magnetometer/Gyroscope, 3-Axis (FXAS21002)](https://www.adafruit.com/product/3463)
* [CO2 Sensor, K30 (SE-0018)](https://www.co2meter.com/collections/0-1-co2/products/k-30-co2-sensor-module)
  * [OPEnS sensor profile](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/K30-CO2-Sensor-(SE-0018))
  * OPEnS project utilizing the sensor: [eGreenhouse](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eGreenhouse)
* [Distance and Gesture Sensor, ZX (SEN-13162)](https://www.sparkfun.com/products/13162)
* [Flow Meter, Liquid ](https://www.adafruit.com/product/828)
* Flow meter, ultrasonic (TUF-2000M-TS-2): [Buy](https://www.amazon.com/VTSYIQI-TUF-2000M-TS-2-Ultrasonic-Waterproof-DN15-100mm/dp/B07JNR2HGW), [Learn](https://images-na.ssl-images-amazon.com/images/I/91CvZHsNYBL.pdf)
  * OPEnS project utilizing the sensor: [FloDar](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar)
* [GNSS Receiver, Swift Piksi Multi](https://store.swiftnav.com/products/piksi-multi-gnss-module)
  * OPEnS project utilizing the sensor: [Slide Sentinel](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Slide-Sentinel)
* [Humidity & Temperature sensor (SHT31-DIS)](https://www.adafruit.com/product/2857)
  * OPEnS project utilizing the sensor: [eGreenhouse](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eGreenhouse)
* Humidity & Temperature Sensor, Mesh-protected Weather-proof  (SHT-30): [Buy](https://www.adafruit.com/product/4099), [Learn](https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout/downloads)
  *  OPEnS projects utilizing the sensor: [Dendrometer](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer), [RainSavor](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RainSavor), [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet)
* [Magnetic sensor, Linear (AS5311)](https://ams.com/as5311)
  * OPEnS projects utilizing the sensor: [Dendrometer](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Dendrometer)
* [Load Cell Amplifier (HX711)](https://www.sparkfun.com/products/13879)
* Luminosity/Lux/Light Sensor, High Dynamic Range Digital (TSL2591): [Buy](https://www.adafruit.com/product/1980), [Learn](https://learn.adafruit.com/adafruit-tsl2591)
  * OPEnS project utilizing the sensor: [eGreenhouse](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eGreenhouse)
* [Luminosity/Lux/Light Sensor (TSL2561)](https://www.adafruit.com/product/439)
* [NIR Sensor (AS7263)](https://www.sparkfun.com/products/14351)
* [PH Sensor, DFRobot](https://wiki.dfrobot.com/PH_meter_SKU__SEN0161_)
* [Pressure Sensor (0.15 PSI ~ 18.85 PSI) (MS5803-01BA)](https://www.te.com/usa-en/product-MS580301BA01-00.html)
* [Pressure Sensor (4.35 PSI ~ 15.95 PSI) (MS5803-02BA)](https://www.te.com/usa-en/product-MS580302BA01-00.html)
  * OPEnS projects utilizing the sensor: [eDNA sampler](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-Sampler), [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet), [Smart Rock](https://github.com/OPEnSLab-OSU/SmartRock/wiki)
* Pressure Sensor (0 PSI ~ 30 PSI gauged) [Honeywell ABPDANT030PG0D3](https://sps.honeywell.com/us/en/products/sensing-and-iot/sensors/pressure-sensors/board-mount-pressure-sensors/basic-abp-series)
  * [OPEnS sensor profile](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Inline-Pressure-Sensor)
  * OPEnS projects utilizing the sensor: [eDNA sampler](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-Sampler)
* [RFID Reader, Simultaneous - M6E Nano (SEN-14066)](https://www.sparkfun.com/products/14066)
  * OPEnS projects utilizing the sensor: [RFID Soil Moisture](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/RFID-Moisture)
* [Soil Moisture Sensor, Decagon 5TM (5TM)](http://www.ictinternational.com/products/5tm/decagon-5tm-vwc-temp/)
* [Soil Moisture Sensor, Decagon GS3 (GS3)](http://www.ictinternational.com/products/gs3/decagon-gs3-vwc-temp-ec/)
* [Soil Moisture Sensor, METER Group Teros 11](https://www.metergroup.com/environment/products/teros-11/)
  * OPEnS project utilizing the sensor: [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet)
* [Soil Moisture Sensor (SEN-13322)](https://www.sparkfun.com/products/13322)
* [Spectroscopy Sensor, Triad (AS7265x)](https://www.sparkfun.com/products/15050)
  * OPEnS projects utilizing the sensor: [Weed Warden](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/WeedWarden)
* Thermocouple Type-K Glass Braid Insulated Stainless Steel Tip: [Buy](https://www.adafruit.com/product/3245), with MAX31855 amplifier: [Buy](https://www.adafruit.com/product/269), [Learn](https://learn.adafruit.com/thermocouple/)
  * OPEnS project utilizing the sensor: [FloDar](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar)
* [Thermocouple Amplifier, Universal (MAX31856)](https://www.adafruit.com/product/3263)
* [Thermopile Sensor, Contact-less Infrared (TMP007)](https://www.adafruit.com/product/2023)
* Turbidity Sensor, DFRobot : [Buy](https://www.dfrobot.com/product-1394.html), [Learn](https://wiki.dfrobot.com/Turbidity_sensor_SKU__SEN0189)
  * OPEnS projects utilizing the sensor: [FloDar](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/FloDar), [Smart Rock](https://github.com/OPEnSLab-OSU/SmartRock/wiki) 
* [Ultrasonic Sensor Component Module, Industrial Indoor (MB1232)](https://www.maxbotix.com/Ultrasonic_Sensors/MB1232.htm)
* [Visible Sensor (AS7262)](https://www.sparkfun.com/products/14347)
</details>

<details>
<summary>Actuators</summary>

* [8-Channel PWM or Servo FeatherWing (PCA9685)](https://www.adafruit.com/product/2928)
* [DC Motor + Stepper FeatherWing (TB6612FNG)](https://www.adafruit.com/product/2927)
* [Hypnos: RTC, Relay, and microSD logging](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos)
* [Latching Mini Relay FeatherWing (EE2-3TNJUH)](https://www.adafruit.com/product/2923)
* [N-Channel MOSFET + Diode (RFP30N06LE)](https://www.sparkfun.com/products/10213)
* [Power Relay FeatherWing (G5LE)](https://www.adafruit.com/product/3191)
* [PowerTail II (PN 80136)](https://www.adafruit.com/product/268)
</details>

<details>
<summary>Communication</summary><br>

* [SparkFun 4G LTE](https://www.sparkfun.com/products/14997)
* [Feather 32u4](https://www.adafruit.com/product/2771): LoRa, 2G FONA, Bluetooth
* [Feather M0](https://www.adafruit.com/product/2772)
  * [WiFi](https://www.adafruit.com/product/3010)
    * OPEnS project utilizing the platform: [eDNA sampler](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eDNA-Sampler)
  * LoRa: [RFM95 900MHz](https://www.adafruit.com/product/3178)
    * OPEnS project utilizing the platform: [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet)
  * [Bluetooth](https://www.adafruit.com/product/2995)
* [FeatherWing](https://www.adafruit.com/product/2884): Ethernet
  * OPEnS project utilizing the platform: [SitkaNet](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/SitkaNet)
* [FiPy](https://pycom.io/product/fipy/): WiFi, Bluetooth, LoRa, Sigfox and dual LTE-M (CAT M1 and NBIoT)
* [RockBlock MK2](https://www.rock7.com/products-rockblock): Satellite
  * OPEnS project utilizing the platform: [Slide Sentinel](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Slide-Sentinel)
</details>

## PCB Design

### Get Started with Fusion360 PCB Design
<details>
<summary>Show More</summary><br>

* [Get Fusion Educational Version](https://www.autodesk.com/education/edu-software/fusion)
* [Learn Fusion PCB Design](https://www.youtube.com/watch?v=_jgUZeBiusw&list=PLmA_xUT-8UlL80Xm8Gxz98YNum3I9GInr&index=1)
* [Learn Fusion Library and Project Setup!](https://youtu.be/mOeZJleQlGo?si=puf40te3Xja4j49r)
* Be sure to install the Adafruit and Sparkfun libraries using the above video as a guide!
* [ECAD Lessons](https://www.autodesk.com/learn/ondemand/curated/ecad)
</details>

### Old Phased Out Material: Get Started with Eagle CAD
<details>
<summary>Show More</summary><br>

* [Eagle CAD Migration guide to Fusion](https://assets.library.io/migrationGuides/migration-guide-EAGLE.pdf)
* [Get Eagle CAD](https://www.autodesk.com/education/free-software/eagle)
* [Integrate Fusion 360 and Eagle](https://www.autodesk.com/products/eagle/blog/fusion-360-integration-eagle/)
* [Setup](https://learn.sparkfun.com/tutorials/how-to-install-and-setup-eagle/all)
* [Schematic](https://learn.sparkfun.com/tutorials/using-eagle-board-layout/all)
* [Board and Gerber](https://learn.sparkfun.com/tutorials/using-eagle-board-layout)
* [Custom logos](https://learn.sparkfun.com/tutorials/importing-custom-images-into-eagle)
* [Making custom footprints](https://learn.sparkfun.com/tutorials/designing-pcbs-smd-footprints), [Youtube](https://www.youtube.com/watch?v=yvRGmltr_P8&t=399s)
* [Creating PDFs of your Board profile](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Creating-PDFs-of-your-board-file)
* [Footprint and 3D package generator](https://www.element14.com/community/events/5368/l/uncovering-the-mysteries-of-the-autodesk-eagle-library-editor)
* [Best Design Practices](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/PCB-Best-Practices)
* [Modified Feather M0 Footprint](https://github.com/OPEnSLab-OSU/modifiedFeatherM0)
</details>

### Troubleshooting

* [Hiding Air Wires](https://www.element14.com/community/thread/34994/l/how-do-i-hide-the-gnd-air-wires?displayFullThread=true)
</details>

## Reflow Oven 

### Overview
<details>
<summary>Show More</summary><br>

The T-962A re-flow oven is the cheapest way to obtain a re-flow oven for delicate surface mount soldering jobs. By adding solder paste to the pads, manually or stenciling, it can be very easy to place and solder components like surface mount logic chips. The oven is not perfect, so [modifications](https://github.com/UnifiedEngineering/T-962-improvements/wiki) were made to bring it up to functionally. It also includes a tool for stenciling, which spreads the solder paste over it. The oven's use should be considered for projects where soldering by hand is too tedious or nearly impossible. Prior to use, verify via specification sheet that all your components can safely withstand the temperature curve being utilized - see [manual](https://drive.google.com/file/d/1B3LeGBjcZwVVwfei0WDS7P2XHAJg7KJO/view?usp=sharing) for how to display the soldering temperature and duration for each curve. 

An alternative method of reflowing is by using a toaster oven. It is less accurate than the T962 oven, but it is much cheaper. Depending on the size and heat distribution, a toaster oven may be able to reflow multiple boards at the same time. Documentation for using the oven can be found [here](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Reflow-using-Toaster-Oven).
</details>

### Getting started
<details>
<summary>Show More</summary><br>
The re-flow oven can be used for speedy soldering jobs or it can be used to placing delicate components which may require stenciling.

The T962 oven series of ovens are cheaply produced re-flow ovens so they can be bought in the range of hundreds of dollars rather than several thousand. However, the reason they are much cheaper than standard re-flow ovens is that physical, circuitry, and [firmware](https://github.com/UnifiedEngineering/T-962-improvements) updates may be needed dependent upon the specific oven model. More about oven models can be found in from [Unified Engineering](https://github.com/UnifiedEngineering/T-962-improvements/wiki/Hardware-variants) though more variations may exist. 
</details>

### Usage and best practices
<details>
<summary>Show More</summary><br>
A re-flow oven is designed to run for about 7 minutes with its heat up time and cool down time critical to the quality of the jobs they do on the PCB. Due to the fact the oven needed modifications to be used, the following procedure is recommended: 

* Be aware of what is going to be on the board. If plastic or temperature sensitive (e.g. TE MS5803 pressure sensor) components are going to be placed on the board, attach them AFTER using the oven.
* Use lead-free (e.g. Sn42/Bi57/Ag1) low temperature (melting point ~138°C) solder paste (e.g. [MG Chemicals 4902P-15G](https://www.mgchemicals.com/products/solder-and-accessories/solder-paste/lead-free-solder-paste/4902p-sn42bi57ag1-low-temperature-solder-paste) ). Note that solder paste should be refrigerated for longest shelf life.
* [Solder Paste and Stenciling](https://www.sparkfun.com/tutorials/58) is a good guide to get started with stenciling.
* Remember that stenciling may take a few attempts, so if you need to retry simply clean the stencil with rubbing alcohol (as long as this is safe for components). Do not let the rubbing alcohol stay on for too long.
* Pick a curve appropriate to the solder paste melting point temperature and maximum temperature/time for soldering of components. For the OPEnS Lab oven, Curve #5, with a maximum temperature of 160°C, is recommended.
* Place two PCB's on below the PCB being used and place them so they allow maximum airflow below and above the PCB of interest.
* Stay within sight of the oven when using it.
* When it is finished, be very careful when removing the PCB as it may be hot. Try using a tool to remove the PCB.
</details> 

### Safety Considerations
<details>
<summary>Show More</summary><br>
* Be aware of the temperature sensitivity of what is already on the board and what is being soldered onto the board: 1) if there are plastic components soldered on the PCB, then it may not be advisable to use the oven as they may melt and produce fumes; 2) electronic components may have lower heat tolerances than the maximum temperature of the oven for the chosen curve.
* Do not use the oven repeatedly as it will take time to cool down; allow for 2-3 minutes between each use. 
* Be aware the oven does not contain all of the heat, so the surrounding area will be very hot as well so be careful not to touch or put things around the oven in use.
</details>

## 3D Printing, An Overview

You will need to either 1) Create your own 3D model and export to a .stl file (see below) or 2) Find the model you need on [Thingiverse](https://www.thingiverse.com/) or a similar website, download and export to a .stl file. All prints must be scheduled in advance and usage reported via [our website](https://open-sensing.org/opens/lab-access/schedule-lab-time).

See [here](https://business.oregonstate.edu/DAMlab/guides/3d-printing-guide) for another guide.

<details>

<summary>Videos on 3D printing</summary><br>

Introduction to Stereolithography from FormLabs

[![Introduction to Stereolithography from FormLabs](https://img.youtube.com/vi/yW4EbCWaJHE/0.jpg)](https://youtu.be/yW4EbCWaJHE)

What if 3D printing was 100x faster? TED Talk by Joseph DeSimone

[![What if 3D printing was 100x faster? TED Talk by Joseph DeSimone](https://img.youtube.com/vi/ihR9SX7dgRo/0.jpg)](https://youtu.be/ihR9SX7dgRo)

</details>

<details>
<summary>Software</summary><br>

**Autodesk Fusion 360**

Start by making a free student account [here](https://www.autodesk.com/products/fusion-360/students-teachers-educators).
Download the Fusion360 application.
Start with these [YouTube tutorials](https://www.youtube.com/watch?v=5ah_SXfcZus&list=PL40d7srwyc_Ob77ioP5314_klrB4E0W7x) and watch Lessons 1-8 [here](https://f360ap.autodesk.com/courses/getting-started-in-fusion-360) to learn how files work in the program:.
And watch this [3D printing specific tutorial for Fusion360](https://www.youtube.com/watch?v=tCoGArsjyco) to output your design as .stl files.
Pros:
* Industry-standard software platform
* Free educational account
* Nice interface
* Realistic 3D renderings with many different material skins and backgrounds (just for looks really)
Cons:
* Not as easy or intuitive to share and modify parameters of designs with others
* Can be expensive to maintain license when you graduate

**Using a Slicer**

A Slicer is a program that translates a 3D Model into instructions for a printer (sliced into 2D
layers) based on a group of settings. There are several slicers, each with slight variations in their
settings, but we use Lulzbot's edition of Cura for the TAZ printer, Simplify3D for the Fusion3 F400-S, and Prusa's edition of Slic3r for the Prusa i3 MK3S. For each program, you will want to export the file as gcode to the respective printer's SD card.
</details>

<details>
<summary>Design Tips</summary><br>

* **Use overhangs conservatively.** If possible, angle them by 45+ degrees.
* **Keep it as simple as possible.** Limit your use of complicated features such as bridges or patterns.
* Most printers will be unreliable for features smaller than 1mm. **Where possible, thicken walls and increase the size of small features.** If not, think of ways to perform the same
function with a larger feature elsewhere in the design.
* **Make sure at least one outer face is large and flat.** This will be the base of the print that
will adhere to the bed of the printer. An angled face will not work very well.
* The mesh or surface of the 3D model must be **watertight and a solid**. More technically, all faces of the object must construct one or more closed volume entities. When the faces are not fully closed, they produce gaps or holes in the model and those holes and gaps will keep the model from printing correctly.
* Your model does not need to be manually hollowed out.
* If possible, build your model in millimeters, or convert to mm when you get ready to print your file.
* Make sure you delete any 2D elements from your model that were used to create sweeps, lofts or other complex shapes. If these elements remain in your file, they can cause naked edge problems. Remove them as you go and it will be easier to have a clean print. Remember that your model has to be a SOLID watertight object. It cannot contain 2D planes, lines or other elements that can exist in the native modeling format. 2D objects cannot be printed, even if assembled into a "box" or another solid-looking volume. The pieces must be welded together and solid forms created to be printed.
* Before scheduling your first job, come by our lab to do a geometry check. Model designs containing holes and gaps adversely affect the quality of the printed model. Third-party software for this purpose attempts to fix the geometry of problematic files. Many companies that provide 3D printing services have a file upload that you can use to check to see if your file is OK before submitting. Another good tool to use is a product called [NetFabb](https://www.autodesk.com/products/netfabb/overview). They have a free version (netfabb Basic) that you can download, as well as a pay version, that will help you analyze problems with your STL file. They also provide a [cloud service](https://service.netfabb.com/login.php) that can check your files. For help using NetFabb, see a Shapeways [tutorial](https://www.shapeways.com/tutorials/how_to_use_meshlab_and_netfabb). [MeshLab](http://www.meshlab.net/) is another program that you can use to analyze your files.
* If your model is made up of multiple parts, export each part as a separate STL file. The parts can be laid out in the machine in different orientations that will optimize the print for both cost and print time.
* Use your software’s help files and the vendor’s websites to search for information on 3D printing. [Rhino provides a link](https://wiki.mcneel.com/rhino/faqclosedsolids.) to help with 3D rendering.
* There are sites that help with the commands needed to correct many problems with a model: Rhino has a page on [checking/repairing meshes](http://docs.mcneel.com/rhino/5/help/en-us/commands/meshrepair.htm).
* It may be necessary to convert your solid to a mesh. Please see your software for steps on how to accomplish this.
* **Things to be careful of:**
   * degenerate faces - Mesh faces that have 0 area
   * zero-length edges - Edges with no length, created by degenerate faces
   * nonmanifold edges - Faces that have more than one face connected to a single edge
   * naked edges - A surface or polysurface edge that is not connected to another edge
   * duplicate faces - Identical faces in a single mesh
   * faces that could make it better if their directions were flipped? The faces in a mesh object should point in a consistent direction
   * disjoint pieces - Mesh objects that do not connect but are considered a single mesh
</details>

<details>
<summary>Material selection</summary>

* Filament guide from [MatterHackers](https://www.matterhackers.com/3d-printer-filament-compare)
* Filament comparison from [Rigid.ink](https://rigid.ink/pages/filament-comparison-guide)
* Explanation of resin properties from [Liqcreate](https://www.liqcreate.com/supportarticles/explanation-properties-resin-or-3d-printed-part/)
* Resin library from [Formlabs](https://formlabs.com/materials/)
</details>

<details>
<summary>Printing in the OPEnS Lab</summary>

* **Print area and tolerances:** Vary by printer, refer to the specifications on the OPEnS [Equipment Page](http://www.open-sensing.org/resources)
* **Required print file type:** Stereolithography file, with an STL extension (.stl). Most CAD programs can save or export in this format, as can other free 3D modeling software packages, such as Sketchup Make, AutoCAD's 123D, TinkerCAD and Blender.
* **Cost:** The cost for 3D printing in the OPEnS Lab is determined by the amount of filament (including support material), type of filament, and printer used for your model. Billing will be conducted through ONID and will show up as a 3D printing charge on your account. Prices are available on the [Equipment](https://open-sensing.org/opens/about/your-resources) webpage.
* **Access**: See Lab Access page for [OPEnS 3D printing etiquette](https://open-sensing.org/opens/lab-access/access-safety)
* **Starting the print for all printers**:
  * Scan the QR code for logging your print, and fill out the form completely.
  * Check the filament spool (or resin reservoir) currently loaded in the printer. Consider the weight of your part (as given by the slicer program) and know that each spool starts with 1KG of material. If it appears to not have enough plastic or you are unsure, ask a lab technician for assistance.
  * Prepare the print bed per each machine's guidance.
  * Check the printer for loose materials accidentally set on or next to the print bed or any moving part. The print bed should not have plastic adhered to it.
</details>

### FDM Printing

<!--
<details>
<summary>Printing with TAZ LULZBOT</summary><br>

* Cura Lulzbot Edition has a great starter guide located [here](https://www.lulzbot.com/cura-lulzbot-edition-quick-start-guide).
* Open **CURA** software
* Click on the **LOAD MODEL** icon and locate the .stl file you wish to print
* The design should appear immediately after loading (sometimes it might be very very tiny, but it's there and you'll scale it in following steps).
* Chose print quality. Go to **File > Open > Profile > Documents > 3DPrinter > PrintProfiles**.
* In the PrintProfiles folder, you can choose **Fast**, **Standard**, or **High**-quality settings.
* You will likely need to re-orient or scale your object. Do this by using the **ROTATE**, **SCALE**, and/or **MIRROR** icons at the bottom of the screen. Keep in mind some orientations are better than others, consult with the OPEnS technicians your first time, or if you have questions.
* Remove the SD card from the Taz Lulzbot and insert it into the computer

![SD card location for Taz Lulzbot](https://drive.google.com/a/oregonstate.edu/file/d/1fbnOSj3WZ-WkxIf8J4qIrrSxXu4yEstA/view?usp=sharing)

* Export your gcode file to the SD card, safely eject, and re-insert into printer slot.
* Move the print head out of the way. Use either ABS paste or hairspray to evenly coat the print surface. Do not get adhesive on any other part of the printer. If you do, let an OPEnS technician know so they can clean it before the remaining steps.
* On the printer, click on **CONTROL**. Set the nozzle to appropriate temperature according to the material being used.
   * ABS settings: Extruder 240⁰C, Bed 110⁰C, Removal 50⁰C
   * PLA settings: Extruder 205⁰C, Bed 60⁰C, Removal 45⁰C
   * NYLON 645 settings: Extruder 242⁰C, Bed 30⁰C, Removal 60⁰C
* Set bed to appropriate temperature according to the material used.
* Select your file in the interface.
* Click **Print**.
* Monitor your print closely for **at least the first 2 layers** before cleaning up and leaving your space.
</details>
-->

<details>
<summary>Printing with Ender Farm</summary>

* Open **CURA** software on the computer in the farm.
* Click on the **LOAD MODEL** icon and locate the .stl file you wish to print
* The design should appear immediately after loading (sometimes it might be very very tiny, but it's there and you'll scale it in following steps).
* Chose print quality. Go to **File > Open > Profile > Documents > 3DPrinter > PrintProfiles**.
* In the PrintProfiles folder, you can choose **Fast**, **Standard**, or **High**-quality settings.
* You will likely need to re-orient or scale your object. Do this by using the **ROTATE**, **SCALE**, and/or **MIRROR** icons at the bottom of the screen. Keep in mind some orientations are better than others, consult with the OPEnS technicians your first time, or if you have questions.
* Remove the SD card from the Taz Lulzbot and insert it into the computer

![SD card location for Taz Lulzbot](https://drive.google.com/a/oregonstate.edu/file/d/1fbnOSj3WZ-WkxIf8J4qIrrSxXu4yEstA/view?usp=sharing)

* Export your gcode file to the SD card, safely eject, and re-insert into printer slot.
* Move the print head out of the way. Use either ABS paste or hairspray to evenly coat the print surface. Do not get adhesive on any other part of the printer. If you do, let an OPEnS technician know so they can clean it before the remaining steps.
* On the printer, click on **CONTROL**. Set the nozzle to appropriate temperature according to the material being used.
   * ABS settings: Extruder 240⁰C, Bed 110⁰C, Removal 50⁰C
   * PLA settings: Extruder 205⁰C, Bed 60⁰C, Removal 45⁰C
   * NYLON 645 settings: Extruder 242⁰C, Bed 30⁰C, Removal 60⁰C
* Set bed to appropriate temperature according to the material used.
* Select your file in the interface.
* Click **Print**.
* Monitor your print closely for **at least the first 2 layers** before cleaning up and leaving your space.
</details>

<details>
<summary>Printing with Prusa i3 MK3S</summary><br>

* Open **Slic3r** software.
* Click on the **LOAD MODEL** icon and select the .stl file you wish to print.
* You will likely need to re-orient or scale your object. Do this by using the **ROTATE**, **SCALE**, and/or **MIRROR** icons at the bottom of the screen. Keep in mind some orientations are better than others, consult with the OPEnS technicians your first time, or if you have questions.
* Select the Print Settings you would like to use in the drop-down menu on the right side of the screen. **0.15mm QUALITY MK3** is a good general-purpose setting. 
* Select the type of filament you are using. Make sure the right filament is loaded into the printer and it is sufficient for your print.
* Click the **Slice Now** button and save the .gcode file to the SD card for the printer.
* Insert the SD card into the slot in the printer.
* Do not use any adhesives on the Prusa bed.
* Push the knob on the printer when on the main info screen and select the **Print from SD** option. Select the file you wish to print.
* Monitor your print closely for **at least the first 2 layers** before cleaning up and leaving your space.
</details>

<details>
<summary>Printing with Fusion 3 F400-S</summary><br>

* Simplify3D has a great starter guide located [here](https://www.simplify3d.com/support/quick-start-guide/).
* After exporting your gcode to the SD card, safely eject the card from the computer and then place it back into the Fusion3 F400 immediately.

![Fusion2 F400-S SD card location](https://drive.google.com/a/oregonstate.edu/file/d/1fcQPbTaN9OsbeKSe-Nh60aR-BGDInDlr/view?usp=sharing)

* Move the print head out of the way. Use either ABS paste or hairspray to evenly coat the print surface. Do not get adhesive on any other part of the printer. If you do, let an OPEnS technician know so they can clean it before the remaining steps.
* Turn on the printer and wait for it to start up. If the printer was already on before inserting the SD card, press the orange reset button or cycle power and wait for it to reboot.
* Using the printer's control panel, locate your file. Select it and start the print.
* The printer will begin a heatup cycle; this should take several minutes. You are required to stay until the first layer is done printing. If the plastic is not adhering to the bed or if something goes wrong, stop the print and talk to a lab technician.

**Additional Resources**
* [Certified Materials](https://www.fusion3design.com/3d-printer-filament/)
* [Fusion3 F400 manuals](https://www.fusion3design.com/fusion3-f400-manuals-downloads/)
* [Fusion3 3D printing tips](https://www.fusion3design.com/3d-printing-tips/)
</details>

### SLA Printing

<details>

<summary>Printing with Form 2</summary><br>

* [About the formlabs Form 2](https://formlabs.com/3d-printers/form-2/)
* [Form 2 technical specifications](https://formlabs.com/3d-printers/form-3/tech-specs/)
* [Form 2 design specifications](https://formlabs.com/3d-printers/form-2/design-specs/)
* [formlabs basics of 3D printing](https://formlabs.com/resources/basics-of-3d-printing/)
* [formlabs stereolithography](https://formlabs.com/resources/stereolithography-3d-printing/)
* [formlabs tips and tricks](https://formlabs.com/resources/3d-printing-design-post-processing-tips/)
* [formlabs tutorials](https://formlabs.com/resources/)
</details>

<details>
<summary>Printing with Anycubic</summary>

</details>

## Laser Cutter

### Safety
*  [Fact Sheet](https://ehs.oregonstate.edu/sites/ehs.oregonstate.edu/files/pdf/si/lasercuttersi.pdf)

### Design in Fusion 360
*  [Video from AutoDesk](https://knowledge.autodesk.com/support/fusion-360/learn-explore/caas/screencast/Main/Details/d149ab33-b095-4c66-9979-c89885b6c087.html)
*  [sculpteo guide](https://www.sculpteo.com/blog/2017/06/14/use-fusion-360-cad-software-for-laser-cutting/)

### Steps after Finishing the Design
* Acquire the materials you want to cut. See a list of approved materials from [ATXHackerspace](http://atxhackerspace.org/wiki/Laser_Cutter_Materials). Also, purchase a sheet or two of cardboard to cut a test design to prove it will work on your desired material.
* **Materials must have original labels and be approved by OPEnS technicians before use**
* Schedule a cut time on our [OPEnS portal](https://calendly.com/bodor-opens/cut-etch)
* Show up at your scheduled time with labeled materials and your design as a .DXF file
* Eye protection and other safety gear as appropriate shall be worn during laser operation
* Trained OPEnS technicians alone are authorized to operate the laser cutter
* Laser cutter use must be reported through our [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfYNBah4IviPTNrho-H40W7fZgfPUJA7Ppxg0SWcfkSfQSkUQ/viewform?usp=sf_link).

### For OPEnS Staff only

#### [Laser Cutter Training - Internal Use](https://youtu.be/C9s5979no94)

#### [Quick start guide and maintenance](https://docs.google.com/document/d/1LpGP2CI4Uy9dJ9jxGfhXWE6bQ8V5VnlFlmToSEwqrfM/edit?usp=sharing)

#### Maintenance
<details>
<summary>Show More</summary><br>

  * Clean five reflectors and focus lens prior to each use (use Kimwipes and 99% isopropyl alcohol)
  * Clean the cutting chamber to ensure it is free of dust prior to each use
  * Clean water tank and change circulating water weekly. Use purified water.
  * Clean guard rail every 2 weeks.
  * Clean exhaust fan as needed.
</details>

#### Check prior to power on
<details>
<summary>Show More</summary><br>

  * No bubble in water laser tube
  * All electrical wire terminals intact
  * Pull laser head to check smooth movement 
  * Move crossbeam front and back to confirm noise free
</details>

#### Check while on
<details>
<summary>Show More</summary><br>

  * Exhaust fan is not noisy (indicates it is dirty)
  * No excursion in light path (all reflectors are lined up appropriately)
  * Press direction key to test normal movement of laser head
</details>

### Troubleshooting
<details>
<summary>Show More</summary><br>

*  [Obtain Laser Cutter settings](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Obtain-laser-cutter-setting)
*  [Laser cutter is not cutting through material](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Laser-cutter-not-cutting)
*  [Laser cutter head touches the floor and refuses to move](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Laser-cutter-head-stuck)
*  [Mirror alignment](https://www.youtube.com/watch?time_continue=106&v=rYX0zfWFnIM&feature=emb_title)
</details>



## Sensor Potting Guide

Encasing sensors in potting compound helps increase their durability by protecting them from physical damage and water intrusion/corrosion. 

### Materials Required
<details>
<summary>Show More</summary><br>
* Potting Compound- MG Chemical 832HD
* Dispensing Gun- MG Chemical 8DG-50-1-1
* Mixing Nozzle- MG Chemical 8MT-50
* Mold
</details>

### Mold Design
<details>
<summary>Show More</summary><br>
The simplest design for a mold is a single piece with an open top. This minimizes the chance of a leak and is easy to 3D print without supports. Here are a couple of examples. 

Adafruit Capacitive Soil Moisture Sensor

![image](https://user-images.githubusercontent.com/12554159/67529838-3062d980-f672-11e9-9b36-8c2e647315ea.png)
![image](https://user-images.githubusercontent.com/12554159/67529859-3c4e9b80-f672-11e9-8afb-c472dfff57c8.png)
![image](https://user-images.githubusercontent.com/12554159/67530105-f34b1700-f672-11e9-94dd-8f372ee8d47a.png)


MS5803 Pressure Sensor

![image](https://user-images.githubusercontent.com/12554159/67530405-d95e0400-f673-11e9-85f6-645e08f500b8.png)
![image](https://user-images.githubusercontent.com/12554159/67530157-17a6f380-f673-11e9-9957-06978efcabfc.png)
![image](https://user-images.githubusercontent.com/12554159/67530162-1b3a7a80-f673-11e9-8af7-cb83b0aed1d3.png)

The mold design must allow the potting compound to completely cover any exposed electronics without interfering with the sensing elements/areas of the sensor. Part of the wires leading to the sensor should also be covered by the potting compound. This provides some strain relief to the solder pads and ensures the wire won’t break at the connection point to the sensor. The mold must also be watertight so the potting compound doesn’t leak. Super glue can be used on the outside of the molds to seal the mold. 
</details>

### STEMMA Sensor Directions
<details>
<summary>Show More</summary><br>

1. Connect the wires to the STEMMA Sensor, then solder and heatshrink the wires to the male threaded connector.

<img src="https://user-images.githubusercontent.com/12554159/74365695-6e9c1a00-4d83-11ea-89e9-7dd2d3f67afe.jpg" width="300">
<img src="https://user-images.githubusercontent.com/12554159/74365704-7360ce00-4d83-11ea-980d-aa7f308b195b.jpg" width="300">
<img src="https://user-images.githubusercontent.com/12554159/74366157-4fea5300-4d84-11ea-8149-2f174be1af66.jpg" width="300">

2. Push the STEMMA sensor through the slot in the plastic mold until the gold dot is completely visible.

<img src="https://user-images.githubusercontent.com/12554159/74365706-752a9180-4d83-11ea-8346-6b7af0ea2621.jpg" width="350">

Potting Compound, Dispensing Gun, and Mixing Nozzle:

<img src="https://user-images.githubusercontent.com/12554159/74359931-00eaf080-4d79-11ea-8cc4-ed5d4ac5c14e.jpg" width="350">

3. Place the potting compound cartridge into the dispensing gun.

<img src="https://user-images.githubusercontent.com/12554159/74359936-02b4b400-4d79-11ea-8809-b3486520a868.jpg" width="200">
<img src="https://user-images.githubusercontent.com/12554159/74359958-0d6f4900-4d79-11ea-8488-e30bc8af1881.jpg" width="200">

4. Uncap the cartridge. To attach the nozzle, align the notch, push the nozzle onto the cartridge, and turn the grey connector 90 degrees clockwise. 

<img src="https://user-images.githubusercontent.com/12554159/74359961-0f390c80-4d79-11ea-918f-d3d16b6290bd.jpg" width="350">
<img src="https://user-images.githubusercontent.com/12554159/74359965-1102d000-4d79-11ea-9c8e-94bf108b6c51.jpg" width="300">
<img src="https://user-images.githubusercontent.com/12554159/74359970-1233fd00-4d79-11ea-9797-4cbe06da91d3.jpg" width="300">

5. Place the STEMMA sensor in foam to keep it upright during the potting process. 

<img src="https://user-images.githubusercontent.com/12554159/74359974-15c78400-4d79-11ea-8915-46f0938193a1.jpg" width="350">

6. Squeeze the handle of the dispensing gun and fill up the mold until the PCB is completely covered. Leave the sensor undisturbed to 24 hours to cure.
<img src="https://user-images.githubusercontent.com/12554159/74359979-195b0b00-4d79-11ea-89d6-b24bcf4b354d.jpg" width="300">
<img src="https://user-images.githubusercontent.com/12554159/74359987-1b24ce80-4d79-11ea-8d81-3726101f20b4.jpg" width="400">

</details>
