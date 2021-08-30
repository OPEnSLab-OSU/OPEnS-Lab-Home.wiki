# Evaporometer | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) | [Github](https://github.com/OPEnSLab-OSU/Evaporometer)

Project Leads: Gurpreet Singh and Emily Pannell
# Overview

The Evaporometer is an environmental sensing system that collects real-time rainfall, humidity, temperature, and evaporation rate data. The system is built using open-source circuitry elements and custom 3D printed casing. The Evaporometer is controlled using Arduino code and functionality provided by the OPEnS LOOM Project Libraries.![](https://user-images.githubusercontent.com/43661519/63888644-40bd4780-c994-11e9-8a5e-24c6dabd4350.png)<!--- {{ :wiki:evaporometer.png?400|}} -->

## Description

The whole system is housed in a custom-made 3D printed case, runs on a 3.7V 2500mAh battery, and transmits over a Long Range (LoRa), low power wireless platform. The evaporometer has been updated with improved weatherproofing using conformal coating for all electronics and a weatherproof coating for the 3D printed case. The evaporometer is only the transmitting part of the system; the other half is the receiving end where all the data is acquired and processed for the google spreadsheet on which the data is displayed. 

The Evaporometer LITE is a variation of the evaporometer, which measures only rain and evaporation rates. It is designed to connect with another hub. For lab and field testing purposes, a feather M0 and a FeatherWing RTC + SD were used to record results. 

![](https://user-images.githubusercontent.com/43661519/63888721-65b1ba80-c994-11e9-9c5d-37468bfaa1b6.png)<!--- {{:evaporometer_lite_cad.png?200|}} -->
# Outcomes

Recent test results to determine the robustness and resilience of the Evaporometer LITE have been collected outside of the OPEnS Lab. 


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

A fourth test of the Evap LITE is currently being conducted to gather more data. 

</details>

# Future
Continued testing to determine the cause of the oscillations in the measured data is required. Our current prediction is that the oscillations are due to a component being dependent on temperature, as the fluctuations are daily and seem to change with the rising and setting of the sun. Recent test 4 points out that the temperature dependency may be happening either at the INA125P or before it. It is essential that the evaporometer can function outside for long periods, and [we aim to fix temperature dependencies as soon as possible.](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Evaporometer-updates) 

## Resource List

*  

### Tutorials

*  [Strain Gauge Measurement - A Tutorial](http://elektron.pol.lublin.pl/elekp/ap_notes/NI_AN078_Strain_Gauge_Meas.pdf)


## Keywords

## References

* 