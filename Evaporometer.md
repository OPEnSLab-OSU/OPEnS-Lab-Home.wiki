# Evaporometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) | [Github](https://github.com/OPEnSLab-OSU/Evaporometer)

Project Leads: Gurpreet Singh and Emily Pannell
# Overview

The Evaporometer is an environmental sensing system that aims to create an open-source, load cell based system for collecting rainfall and evaporation data. ![](https://user-images.githubusercontent.com/43661519/63888644-40bd4780-c994-11e9-8a5e-24c6dabd4350.png)<!--- {{ :wiki:evaporometer.png?400|}} -->

## Description

The Evaporometer system is housed in a custom 3D printed case and runs on 3.7V 2500mAh battery. Data collected by the system is logged onto a SD card via 
a Hypnos circuit board. All electronic circuitry is housed in the bottom part of the container and is protected from the outside elements by a weatherproofed 3D printed case. The evaporometer circuit uses a load cell to measure the weight of water in the upper collecting container which then connects to a series of filters and an amplifier in order increase the accuracy of the data collected. This data is then converted from analog to digital via an ADC circuit which transfers the data to a Feather M0 wifi and the Hypnos board for data logging. Eventually, LoRa radio connectivity will be put back into to the system to allow for remote transfer from the sensing station to a receiving collector hub.

The Evaporometer LITE is a variation of the Evaporometer, which measures only rain and evaporation rates. It is designed to connect with another hub. For lab and field testing purposes, a feather M0 and a FeatherWing RTC + SD were used to record results. 

![](https://user-images.githubusercontent.com/43661519/63888721-65b1ba80-c994-11e9-9c5d-37468bfaa1b6.png)<!--- {{:evaporometer_lite_cad.png?200|}} -->

## Expected Operating Conditions

## Target Specs Table (in progress)

## Timeline

## Additional Logistics

## Current Work

# Outcomes (2019 Version)

Test results to determine the robustness and resilience of the Evaporometer LITE have been collected outside of the OPEnS Lab. 


<details>
<summary>Test 1</summary><br>

#### 5/8-5/10

Evaporometer LITEs #3, #7, #10, and #11 were set up outside the south-facing wall of the OPEnS Lab. The Evap LITES were sitting outside of a south-facing wall, with two trees southwest of the location of set up. Around 300 grams of water were added to evaporometer LITE #3 for 20 minutes. Around 450 grams of water was added to #11 also for 20 minutes, one day into the test. No water was added to evaporometer #10 and #7. The evaporometer LITEs were allowed to sit for two days, from May 8th at 11 am to May 10th, at 2:30 pm.
![](https://user-images.githubusercontent.com/43661519/63888875-aa3d5600-c994-11e9-92e2-d531641f615a.png)
![](https://user-images.githubusercontent.com/43661519/63888947-d35de680-c994-11e9-9e6e-d78fc0bcae28.png)
![](https://user-images.githubusercontent.com/43661519/63888989-eb356a80-c994-11e9-8a4f-0b3be5032965.png)
![](https://user-images.githubusercontent.com/43661519/63889040-0902cf80-c995-11e9-9231-8ae34a2d43b9.png)
<!---{{:wiki:evaporometer_3_mass_reading.png?400|}}
{{:wiki:evaporometer_7_mass_readings.png?400|}}
{{:wiki:evaporometer_10_mass_readings.png?400|}}
{{::evaporometer_11_mass_readings.png?400|}} -->
As seen in the graphs, there is significant oscillation appearing in the data even for #10, an empty evaporometer. The oscillation is more visible in #10 because of the smaller scale for the graph.

</details>

<details>
<summary>Test 2</summary><br>

#### 5/15-6/7

A more extended test was conducted in order to determine how the Evaporometer LITEs would hold up under the weather conditions. The Evaporometer LITEs in trial two were sitting west of a wall and had trees providing shade on all sides. No water was artificially added to the evaporometer LITEs. The trends in the data are all from naturally occurring rain and evaporation. Evaporometer LITE #5 and Evaporometer LITE #7 were set up outside the OPEnS Lab on the west-facing side. 

![](https://user-images.githubusercontent.com/43661519/63889083-22a41700-c995-11e9-84a3-ad49fa1459b9.png)<!--- {{:wiki:evaporometer_5_and_7_mass_readings.png?800|}} -->

</details>

<details>
<summary>Test 3</summary><br>

#### 7/10-7/15

In addition to recording the raw ADC value, this test was set up to record specific voltages at different points in the circuit so that the trends could be compared. The goal of the test was to narrow down the point(s) at which temperature dependencies were affecting the output. Values were taken over the course of 5 days and processed in excel to produce the following graphs. 

![](https://user-images.githubusercontent.com/43661519/63889137-436c6c80-c995-11e9-92c5-4fa4cf2225a4.jpg)<!--- {{ :5-10_5-15_evap_test_data_all.jpg?800 |}} -->

Looking closer at the INA's value:

![](https://user-images.githubusercontent.com/43661519/63889214-626afe80-c995-11e9-9fc3-2e86f5ae9099.jpg)<!--- {{ :5-10_5-15_evap_test_data._ina_series_4.jpg |}} -->


</details>

# Future
OPEnS is currently working on updating the Evaporometer circuitry and program in order to correct issues related to noise, load cell quality, and other such environmental factors. In the future, the goal is to reinstate LoRa transmission of data and to achieve accuracy goals while maintaining the low-cost nature of the project.

## Resource List

*  

### Tutorials

*  [Strain Gauge Measurement - A Tutorial](http://elektron.pol.lublin.pl/elekp/ap_notes/NI_AN078_Strain_Gauge_Meas.pdf)


## Keywords

## References

* 