# Hypnos V3.1 | [Updates](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos-Updates) | [Github](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3841698.svg)](https://doi.org/10.5281/zenodo.3841698) 

Project leads: **Bao Nguyen**   -  nguyenb5@oregonstate.edu  |  **Bryson Goto**   -  gotob@oregonstate.edu
 
<p align="center">
 <img  src="https://user-images.githubusercontent.com/48141945/67116762-fbe4ae80-f195-11e9-9a96-2610e023e2e0.jpg" width="240">   
 <img src="https://user-images.githubusercontent.com/48141945/67116763-fc7d4500-f195-11e9-8e4b-1b0d26c35872.jpg" width="240">
</p>

### *(3/10/2020) Hypnos V2 I2C line power leak fixed - I2C pull is now on 3.3Rail

### Overview
Long term power conservation is very important in remote sensor package deployment. Originally, the Feather M0 had a non-efficient deep sleep code and would require other sleep methods. The first solution was to completely cut the power to the Feather and its peripherals and only power back when back into operation. However, when Adafruit releases new firmware update for Feather M0 with very low sleep current, the power circuit can now be simplified and more add on is possible on the same footprint. The next version of OpenSPower is called Hypnos.

### Description
Hypnos has the ability to completely cut off power for peripherals while keeping the feather awake to run deep sleep code. More than just a powerboard, the Hypnos board comes with high precision real-time clock DS3231 and a microSD card for logging data during operation.

Note: Make sure you are using the Adafruit SAMD Boards version 1.5.7. Using a more recent version will prevent the SD from initializing in startup. 

### Specification
* Ability to fully control 3.3V rail **(0.4A Continuous)**, 5V rail **(0.5A Continuous)** (if USB powered), extra V+ rail **(2.0 A Continuous)**
* RTC DS3231 on I2C protocol - CR1220 coin cell backup power 
* MicroSD card slot (Chip Select GPIO 10)
* Header row for stacking FeatherWing using controlled power
* Optional pull-up resistor for I2C line
### Pinouts
![Hypnos Pinout](https://user-images.githubusercontent.com/48141945/81597849-39e83080-937b-11ea-8c21-32288e75d8c6.png)
[Download Image 3841x2638](https://user-images.githubusercontent.com/48141945/81491672-d8727580-9245-11ea-8523-edc29def0211.png)

[Download Image 2338x1606](https://user-images.githubusercontent.com/48141945/81597845-38b70380-937b-11ea-91e0-177aee1e763c.png)

[Download Image 1024x703](https://user-images.githubusercontent.com/48141945/81597849-39e83080-937b-11ea-8c21-32288e75d8c6.png)
### Hardware
Here is the repo on [GitHub](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos)

```diff
- Must power the 3.3Rail when communicating to the Real-Time Clock (RTC) or I2C devices. 
```

<details>
<summary>How to use this board</summary>

### Important ! 3v3 RAIL ! 

Any I2C device behind [Adafruit I2C Multiplexer](https://www.adafruit.com/product/2717) does not need to be powered. We have tested the system with the Multiplexer turn off without the I2C line hanging.

Remember to power the 3.3Rail before initializing/communicating with uSD card, RTC, and I2C devices.

### Which rail to which?
<p align="center">
<img align="center" src="https://user-images.githubusercontent.com/48141945/67794045-3cb3b180-fa39-11e9-8b1f-e9f646836dad.PNG" width="50%">
</p>

* **Feather Rail:** connect directly to your Feather. Anything connected to this rail will have their power constantly on and only turn off in **Shipment Mode**. Power Control will not work on this rail.

* **Sensor/Power Rail:** connect directly to your sensor board which you wish to turn the power on/off. The 5VUSB pin and 3V pin are controlled within the rail. Digital and Analog pin on this rail connect directly to the Feather. Extra 3V|5V with LEDs are for an external plug for prototyping.

### To control the power rails:

<img align="right" src="https://user-images.githubusercontent.com/48141945/67118735-5ed84480-f19a-11e9-829d-0144a0476ff2.PNG" width="40%">

* **3v3 rail**: Set `pin 5` of the Feather to **LOW** for closed circuit (conduct), otherwise, the pin is pulled HIGH for open circuit (not conduct).

* **5V rail**: Set `pin 6` to **HIGH** for closed circuit (conduct), the PIN is pulled LOW for open circuit

* **+V rail**: This pin share control with the 5V rail. Set `pin 6` to **HIGH** for closed circuit (conduct), the PIN is pulled LOW for open circuit

**SD card:** Chip Select `PIN 10`, **required** 3.3Rail power, normal SPI communication

**RTC DS3231:** INT-errupt `PIN 12`, **required** 3.3Rail power, I2C pull up attached to 3.3Rail

**Note:** If you need a GPIO pin **AND** you are not using one of the 3V or 5V rails, you are able to free the GPIO pin for use by cutting the trace of the rail that is not used. 

### Shipment Mode
Short the `GND` and `EN` will turn off the 3.3V regulator temporarily. The male header + Jumper cap is a great combination. Once the jumper cap is removed, the Feather will boot up normally and resume operation.

</details>


<details>
<summary>Quality Control</summary>

<img align="right" src="https://user-images.githubusercontent.com/48141945/67117026-81685e80-f196-11e9-8e66-ba24c7a7dc99.jpg" width="170px">

After stenciling, placed components need to be at the right location, check with the picture to see if you have placed your components correctly.

After baking, check for solder balls this size, smaller size solder balls can be ignored. Larger solder can fall off and short your circuit. Use a small tweezer to knock the ball off the board.


|                 |          |
|--------------------|---------------|
| <img src="https://user-images.githubusercontent.com/48141945/67117368-61856a80-f197-11e9-913a-52e57bb35387.JPG" width="700"> | Check for solder balls this size, smaller size solder balls can be ignored. Use a small tweezer to knock the ball off the board |
| <img src="https://user-images.githubusercontent.com/48141945/67117371-61856a80-f197-11e9-8b9c-5d6fff91b5cd.JPG" width="700"> | Might be a cracked components or just scratched. Check value with multi-meter. If the value is good -> just a scratch, otherwise replace component |

Video for visual inspection: [Youtube](https://www.youtube.com/watch?v=yAT3aohWaak)
 

Last is to check the microSD card slot. This is a picture of a **passed solder**. If there are multiple small solder balls around the pad, rework with solder gun is required to meet quality control. Just run a solder gun with fine cone tip pass all of the pin a couple time. The lab use lead-free so the melting point is very low so the soldering iron can be set at lower temperature (~250C).

<img src="https://user-images.githubusercontent.com/48141945/67117369-61856a80-f197-11e9-99ec-155c3279f8c4.JPG" width="400"> 

</details>

### Resource List
* [Build Guide](https://www.youtube.com/watch?v=zoqtSttL0x4)
  * Note: We only place component and reflow one side of the board. The back components are hand-soldered after the board comes out.

* [How to calculate max current on PCB](https://github.com/OPEnSLab-OSU/OPEnS-Hypnos/files/4605212/Temperature.Calculation.pdf)

* [Testing / Troubleshooting](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Testing---Troubleshooting-Hypnos)
<details>
<summary> Using Hypnos with Loom for Deep Sleep </summary>

At this point in time, the easiest way to interface the Hypnos with Loom is externally though the Arduino Sketch:
1. In setup, as close to the beginning as makes sense, insert the following.:

```
pinMode(5, OUTPUT);
digitalWrite(5, LOW); // Sets pin 5, the pin with the 3.3V rail, to output and enables the rail
pinMode(6, OUTPUT);
digitalWrite(6, HIGH); // Sets pin 6, the pin with the 5V rail, to output and enables the rail
```

2. To make ensure Loom is aware of the components on board, the following needs to be added to the config json within the 'components' array:

```
{\
'name':'SD',\
'params':'default'\
},\
{\
'name':'DS3231',\
'params':'default'\
}\
```

This sets up the DS3231 RTC for time stamping and interrupts, as well as the SD for reading and writing. **If the SD card fails to initialize consistently, ensure your enabling the power rails as the SD needs them to function.**

3. Within your main loop, place the following code before and after the Loom.sleep() function:

**Before:**
```
digitalWrite(5, HIGH); //< Disabling all pins before going to sleep.
digitalWrite(6, LOW);
pinMode(23, INPUT);
pinMode(24, INPUT);
pinMode(10, INPUT);
```

**After:**
```
digitalWrite(5, LOW); //< Enabling all pins after wake up has completed.
digitalWrite(6, HIGH);
pinMode(10, OUTPUT);
pinMode(23, OUTPUT);
pinMode(24, OUTPUT);
```
</details>

<details>
<summary> Using microSD card without Loom (least power saving)</summary>

In Setup(), SDcard need to be turn on before SD card initialization.
```
pinMode(5, OUTPUT);
digitalWrite(5, LOW); // Sets pin 5 LOW to turn ON the micro SD card
```

Then in the beginning of loop() add. This ensure if shutdown and restart at loop(), the SD card will turn on.
```
digitalWrite(5, LOW); // Sets pin 5 LOW to turn ON the micro SD card
/* Do whatever code with the SD card, sensor .... */
```
Then do whatever you need to do. Before going to sleep, insert:
```
digitalWrite(5, HIGH); // Sets pin 5 HIGH to turn OFF the micro SD card
/* go to sleep code*/
```

</details>