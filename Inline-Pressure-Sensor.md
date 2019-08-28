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

![](https://user-images.githubusercontent.com/43661519/63888267-6e55c100-c993-11e9-8343-823cd6b1560b.jpg)
![](https://user-images.githubusercontent.com/43661519/63888350-9a714200-c993-11e9-810d-1399f2a24f08.jpg)
![](https://user-images.githubusercontent.com/43661519/63888402-b4128980-c993-11e9-8d5f-ef2418edba3c.jpg)
![](https://user-images.githubusercontent.com/43661519/63888480-dc9a8380-c993-11e9-8e37-2ccd36544cf5.jpg)
<!--- {{ :20190508_093113.jpg?nolink&400 |}}
{{ :20190508_093604.jpg?nolink&400 |}}
{{ :20190508_093611.jpg?nolink&400 |}}
{{ ::20190508_114843zoom.jpg?nolink&400 |}} -->
