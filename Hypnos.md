# Hypnos V2 | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos-Updates) | [Github](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos)

Project leads: **Bao Nguyen**

<img src="https://user-images.githubusercontent.com/48141945/67116762-fbe4ae80-f195-11e9-9a96-2610e023e2e0.jpg" width="230">    
<img src="https://user-images.githubusercontent.com/48141945/67116763-fc7d4500-f195-11e9-8e4b-1b0d26c35872.jpg" width="230">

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

**Which rail to which?**

<img align="center" src="https://user-images.githubusercontent.com/48141945/67794045-3cb3b180-fa39-11e9-8b1f-e9f646836dad.PNG" width="50%">

* **Feather Rail:** connect directly to your Feather. Anything connected to this rail will have their power constantly on and only turn off in **Shipment Mode**. Power Control will not work on this rail.

* **Sensor/Power Rail:** connect directly to your sensor board which you wish to turn power on/off. The 5V and 3V outputs are controlled. Digital and Analog pin on this rail connect directly to the Feather.

**To control the power rails:**

<img align="right" src="https://user-images.githubusercontent.com/48141945/67118735-5ed84480-f19a-11e9-829d-0144a0476ff2.PNG" width="40%">

* **3v3 rail**: Set pin 5 of the Feather to **LOW** for close circuit (conduct), otherwise, the pin is pulled HIGH for open circuit (not conduct).

* **5V rail**: Set pin 6 to **HIGH** for close circuit (conduct), the PIN is pulled LOW for open circuit

**SD card:** Chip Select `PIN 10`, **required** 3.3Rail power, normal SPI communication.

**RTC DS3231:** INT-errupt `PIN 12`, **does not required** 3.3Rail power, normal I2C communication.

**Shipment Mode**
Short the GND and EN will turn off the 3.3V regulator temporary. Male header + Jumper cap is a great combination. Once jumper cap is removed, the Feather will boot up normally and resume operation.

</details>


<details>
<summary>Quality Control</summary>

<img align="right" src="https://user-images.githubusercontent.com/48141945/67117026-81685e80-f196-11e9-8e66-ba24c7a7dc99.jpg" width="170px">

After stenciling, placed component need to be at the right location, check with picture to see if you have placed your components correctly.

After baking, check for solder balls this size, smaller size solder balls can be ignored. Larger solder can fall off and short your circuit. Use a small tweezers to knock the ball off the board.


|                 |          |
|--------------------|---------------|
| <img src="https://user-images.githubusercontent.com/48141945/67117368-61856a80-f197-11e9-913a-52e57bb35387.JPG" width="700"> | Check for solder balls this size, smaller size solder balls can be ignored. Use a small tweezers to knock the ball off the board |
| <img src="https://user-images.githubusercontent.com/48141945/67117371-61856a80-f197-11e9-8b9c-5d6fff91b5cd.JPG" width="700"> | Might be a cracked components or just scratched. Check value with multi-meter. If the value is good -> just a scratch, otherwise replace component |

 

Last is to check the microSD card slot. This is a picture of a **passed solder**. If there are multiple small solder balls around the pad, rework with solder gun is required to meet quality control. Just run a solder gun with fine cone tip pass all of the pin a couple time. The lab use lead-free so the melting point is very low so the soldering iron can be set at lower temperature (~250C).

<img src="https://user-images.githubusercontent.com/48141945/67117369-61856a80-f197-11e9-99ec-155c3279f8c4.JPG" width="400"> 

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

