
# Overview

This environmental sensor system aims to collect, store, and offer near-real-time visualization of the data. <!--- {{ :wiki:evaporometer.png?400|}} --> It collects relative humidity and temperature, rain and evaporation rates, and has an attachment for collecting albedo data. 

## Description

The whole system is housed in a custom-made 3D printed case, runs on a 3.7V 2500mAh battery, and transmits over a Long Range (LoRa), low power wireless platform. The evaporometer has been updated with improved weatherproofing using conformal coating for all electronics and a weatherproof coating for the 3D printed case. The evaporometer is only the transmitting part of the system; the other half is the receiving end where all the data is acquired and processed for the google spreadsheet on which the data is displayed. 

The Evaporometer LITE is a variation of the Evaporometer which measures only rain and evaporation rates. It is designed to connect with another hub. For lab and field testing purposes, a feather M0 and a FeatherWing RTC + SD were used to record results. 

<!--- {{:evaporometer_lite_cad.png?200|}} -->
# Outcomes

Recent tests results to determine the robustness and resilience of the Evaporometer LITE have been collected outside of the OPEnS Lab. 


## Test 1

#### 5/8-5/10

Evaporometer LITEs #3, #7, #10, and #11 were set up outside the south-facing wall of the OPEnS Lab. The Evap LITES were sitting outside of a south-facing wall, with two trees southwest of the location of set up. Around 300 grams of water was added to evaporometer LITE #3 over the course of 20 minutes. Around 450 grams of water was added to #11 also over the course of 20 minutes, one day into the test. No water was added to evaporometer #10 and #7. The evaporometer LITEs were allowed to sit for two days, from May 8th at 11 am to May 10th, at 2:30 pm.
<!---{{:wiki:evaporometer_3_mass_reading.png?400|}}
{{:wiki:evaporometer_7_mass_readings.png?400|}}
{{:wiki:evaporometer_10_mass_readings.png?400|}}
{{::evaporometer_11_mass_readings.png?400|}} -->
As seen in the graphs, there is significant oscillation appearing in the data even for #10, an empty evaporometer. The oscillation is more visible in #10 because of the smaller scale for the graph.


## Test 2

#### 5/15-6/7

A longer test was conducted in order to determine how the Evaporometer LITEs would hold up under weather. The Evaporometer LITEs in test 2 were sitting west of a wall and had trees providing shade on all sides. No water was artificially added to the evaporometer LITEs. The trends in the data are all from naturally occurring rain and evaporation. Evaporometer LITE #5 and Evaporometer LITE #7 were set up outside the OPEnS Lab on the west-facing side. 

<!--- {{:wiki:evaporometer_5_and_7_mass_readings.png?800|}} -->

### Test 3

#### 7/10-7/15

In addition to recording the raw ADC value, this test was set up to record specific voltages at different points in the circuit so that the trends could be compared. The goal of the test was to narrow down the point(s) at which temperature dependencies were affecting the output. Values were taken over the course of 5 days and processed in excel to produce the following graphs. 

<!--- {{ :5-10_5-15_evap_test_data_all.jpg?800 |}} -->

Looking closer at the INA's value:

<!--- {{ :5-10_5-15_evap_test_data._ina_series_4.jpg |}} -->

A fourth test of the Evap LITE is currently being conducted to gather more data. 

 ===== Future =====
Continued testing to determine the cause of the oscillations is required. Our current prediction is that the oscillations are due to a component being dependent on temperature, as the fluctuations are daily and seem to change with the rising and setting of the sun. Recent test 4 points that the temperature dependency may be happening either at the INA 1115 or before it. For future tests, we hope to collect data from Evaporometer LITEs in direct sunlight vs. shade, as well as in very hot temperatures. We plan on setting an Evaporometer LITE up in a greenhouse to simulate this. It is important that the Evaporometer is able to function outside for long periods of time, and we aim to fix temperature dependencies as soon as possible. 

