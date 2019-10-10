# Hypnos V2 | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos-Updates) | [Github](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos)

Project leads: **Bao Nguyen**

<img src="https://user-images.githubusercontent.com/48141945/66612144-b14faa80-eb75-11e9-85df-bd5b130a5f56.PNG" width="170">    
<img src="https://user-images.githubusercontent.com/48141945/66612143-b14faa80-eb75-11e9-81b0-203452248036.PNG" width="168">

### Overview
Long term power conservation is very important in remote sensor package deployment. Originally, the Feather M0 had a non-efficient deep sleep code and would require other sleep methods. The first solution was to completely cut the power to the Feather and its peripherals and only power back when back into operation. However, when Adafruit releases new firmware update for Feather M0 with very low sleep current, the power circuit can now be simplified and more add on is possible on the same footprint. The next version of OpenSPower is called Hypnos.

### Description
Hypnos has the ability to completely cut off power for peripherals while keeping the feather awake to run deep sleep code. More than just a powerboard, the Hypnos board comes with high precision real-time clock DS3231 and a microSD card for logging data during operation.

### Specification
* Ability to fully control 3.3V rail and 5V rail (if powered from USB)
* Feature RTC DS3231 on I2C protocol
* MicroSD card slot
* Header row for stacking FeatherWing with same power control
* Optional pull-up resistor for I2C line

### Updates from V1
* 2 LEDs with current limiting resistors
* RTC is now powered from 3V3 instead of Vbat (using power from Vbat turns on Feather Battery Charger LED)
* Pull up resistor for SD chip select just like adalogger
* Rounded PCB corner
* Move the reset button to the middle of the board - mechanically more stable
* Add solder jumper for RTC-INT, normally connected
* Use all logic MOSFET instead of one BJT for higher voltage signal control

### Hardware
Here is the repo on [GitHub](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos)

<details>
<summary>How to use this board</summary>
To control the power rails:

<img align="right" src="https://user-images.githubusercontent.com/48141945/64663690-7b49ca00-d401-11e9-9214-7089663eca2c.png" width="40%">

* **3v3 rail**: Set pin 5 of the Feather to **LOW** for close circuit (conduct), otherwise, the pin is pulled HIGH for open circuit (not conduct).

* **5V rail**: Set pin 6 to **HIGH** for close circuit (conduct), the PIN is pulled LOW for open circuit

SD card has Chip Select hooked up to `PIN 10`, normal SPI communication.

RTC DS3231 chip works on I2C protocol with interrupt hooked up to `PIN 12`
</details>

### Resource List
* Soldering Guide
<details>
<summary> Using Hypno with Loom for Deep Sleep </summary>

Adding Hypno to your loom project is quite simple, and can be done in 3 easy steps:
1. At the beginning of setup, insert the following code:
`
pinMode(5, OUTPUT);
pinMode(6, OUTPUT);
`
2. Add the following to the components array in your config.json:
`
{\
'name':'SD',\
'params':'default'\
},\
`
and
`
{\
'name':'DS3231',\
'params':'default'\
}\
`
This tells loom that you have an SD card and a DS3231 connected, then automates the process of setting them up.
3. Prior to running any power down or sleep functionality, insert: `digitalWrite(5, HIGH);
  digitalWrite(6, LOW);` and immediately after powering or waking up, insert: `digitalWrite(5, LOW);
  digitalWrite(6, HIGH);`

</details>

