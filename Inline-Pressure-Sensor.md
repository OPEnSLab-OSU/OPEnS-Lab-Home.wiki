# Honeywell Inline Pressure Sensor

Inline Pressure Sensor for high pressure and alcohols

Authors: **Bao Nguyen**

Affiliations:  Oregon State University and OPEnS Lab

Contact email: nguyenb5@oregonstate.edu

## Background

The first target when choosing a liquid media pressure sensor for the eDNA was being able to handle alcohol in high concentration. The second consideration is the pressure sensor casing (if there is one) would need to be easy to manufacture in the OpenSlab scale. The third consideration is the max pressure that the sensor read is above 15 PSI.

![](https://user-images.githubusercontent.com/43661519/63888189-436b6d00-c993-11e9-9325-ad5fc1d5e44b.png)<!--- {{ :ms5803-02ba.png?300|}} -->

The first pressure sensor was suggested for the eDNA by the lab was the Non-Newtonian developed by Manuel and Luke. Detail about their publication can be found here. The design, use the [MS5803-02BA](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5803-02BA%7FB3%7Fpdf%7FEnglish%7FENG_DS_MS5803-02BA_B3.pdf%7FMS580302BA01-00) SMD sensor that has up to 24 bits ADC which very accurate in eDNA concern. The pressure casing was printed out of resin, which also has a very high resolution for a watertight fit.

The major drawback of this Non-Newtonian pressure sensor module is the casing material itself. All the resin that is sold by Form-Lab, the SLA printer manufacturer, cannot handle alcohol for a long period of time. The structural integrity of the print will degrade, the part will get swollen up and soften. Different printing material was tried with FDM printer using ASA and nylon, but the quality is not enough for the watertight device under pressure. Moreover, the pressure sensor range of 4.35PSI ~ 15.95PSI is absolute. With 1.0 atm = 14.70 psi, the sensor is only useful to read up to 1.25 PSI gauge pressure in the tubing, below the function target for the eDNA (15PSI).

## Method

The alternative for pressure sensor in alcohol is Honeywell ABPDANT030PG0D3. From the specification sheet, the pressure sensor is rated for 0 psi to 30 psi gauge. This sensor comes with a barbed tube made out of polyamide, and adhesive made out of epoxy, silicone gel. Both of these materials are resistance to high concentration to pure ethyl alcohol, and isopropyl alcohol. The first design was to push the barbed tube, through a FET lined PVC pipe, to form an inline pressure sensor. However, this design leaked under pressure at a slow rate. 

| Pressure sensor leak under pressure |
|:-------------:|
| <img src="https://user-images.githubusercontent.com/43661519/63888267-6e55c100-c993-11e9-8343-823cd6b1560b.jpg" width="70%" /> |

In the next design, a 90-degree elbow tube connector from [McMaster-Carr](https://www.mcmaster.com/5117k74) was modified as the sensor mount. This 90-degree connector is made out of Polycarbonate, excellent for pure alcohols. A 3.5mm acetal spacer was added between the connector and the sensor to improve flow. Acetal, also known as Derlin, is excellent for a wide range of chemicals, including pure alcohol. The parts were later glued with epoxy for strength and water seal. 

<img src="https://user-images.githubusercontent.com/43661519/63888350-9a714200-c993-11e9-810d-1399f2a24f08.jpg" width="60%" />

A 0.1 micro Farad surface mount capacitor was solder directly onto the sensor between GND and +3V3 to ensure stability I2C communication. Here is a picture of the sensor mounted on the eDNA. The sensor use 3.3V from the feather M0, and communication via I2C protocol.
Note: There are no pulled up resistors on the sensor. Add at most 10k ohm resistor between SCL, SDA and 3V3 to pull up these two lines if there no other pull up in the system.

<img src="https://user-images.githubusercontent.com/43661519/63888480-dc9a8380-c993-11e9-8e37-2ccd36544cf5.jpg" width="60%" />



## Source code - Design Files

The code utilizes the [Arduino-SSC](https://github.com/OPEnSLab-OSU/eDNA/files/4887624/arduino-ssc.zip), [Mirror Link](https://code.google.com/archive/p/arduino-ssc/downloads) library which was designed for Honeywell TruStability™ SSC series. However, with some parameter modification, this library and its example code can work for Honeywell ABP pressure sensor series also. The code below has been modified to output correct data for only Honeywell ABPDANT030PG0D3 (Address 0x08).


setMinPressure, and setMaxPressure is based on the Min/Max pressure on the datasheet for the ABPDANT030PG0D3. The max working pressure for ABPDANT030PG0D3 is 30 psi. 
If want to see output:
* Unit in psi: 		ssc.setMaxPressure(30.0);
* Unit in kPa: 		ssc.setMaxPressure(206.8);
* Unit in mbar: 		ssc.setMaxPressure(2068.4);

What it would look like in the code if you want to see the unit in **kPa**:

<img src="https://user-images.githubusercontent.com/48141945/65361906-3ddffc00-dbba-11e9-9d06-bdd15542bcb9.png" width="300px" />

## Wiring description
![](https://user-images.githubusercontent.com/48141945/65361861-02453200-dbba-11e9-87d0-be473cd6b9a0.png)

## Parts list

| Part                       | Amount | Link         | Price  |
|----------------------------|--------|--------------|--------|
| Honeywell ABPDANT030PG0D3  | 1      | [Mouser](https://www.mouser.com/ProductDetail/Honeywell/ABPDANT030PG0D3?qs=pAQS8nDEJVoSeFwiYbkoyQ%3D%3D)      | $15.60 |   |
| 90-degree barbed connector | 1      | [McMasterCarr](https://www.mcmaster.com/5117k74)| $1.91  |
| 0.1 uF 0850 capacitor      | 1      | [Mouser](https://www.mouser.com/ProductDetail/Walsin/0805B104J101CT?qs=sGAEpiMZZMs0AnBnWHyRQMn%2FQqKzLWmgKujE6GKwO4s%3D)| $0.10  | 
|                            | Or     | [Digikey](https://www.digikey.com/product-detail/en/samsung-electro-mechanics/CL21F104ZBCNNNC/1276-1007-1-ND/3889093)| $0.10  | 
| Epoxy                      | 1      |              |        | 
