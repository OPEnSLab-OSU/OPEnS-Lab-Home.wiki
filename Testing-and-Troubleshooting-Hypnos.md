# Testing the Hypnos board
## Overview
The main parts of the Hypnos that needs to be tested is the SD, RTC, and power rails. To do so, the following materials are necessary:
* Feather M0
   * Optional: Soldering [spring-loaded pins](https://www.digikey.com/product-detail/en/mill-max-manufacturing-corp/816-22-006-10-001101/ED10678-ND/6149708?utm_adgroup=Rectangular%20Connectors%20-%20Spring%20Loaded&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_Connectors%2C%20Interconnects&utm_term=&utm_content=Rectangular%20Connectors%20-%20Spring%20Loaded&gclid=Cj0KCQjwka_1BRCPARIsAMlUmEpH8doDI5iClKlEIYsNEGnC6xI77CGTTBeR6uIBZHixcChrrbOmWrUaAqCEEALw_wcB) to the Feather would make testing multiple boards easier. 
* Micro SD card
* USB cable
* Multimeter
* [Loom Hypnos example code](https://github.com/OPEnSLab-OSU/Loom/tree/master/examples/Lab%20Examples/Hypnos_SD)
* [uSD holder rework article](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/uSD-rework)

## Testing the Hypnos
1. Plug in USB cable to Feather M0
2. Upload Loom Hypnos example code to Feather
3. Insert uSD card and 3V coin cell battery into Hypnos
4. Attach Feather and Hypnos together through pins

<p align="left">
 <img  src="https://i.postimg.cc/LX2XXkTQ/hypnos-usb.png" width="420">   
</p>

5. Wait for Loom code to upload
6. After uploading, verify the SD and RTC initialize and reading data at 9600 baud

    a. The setup should say that the SD and RTC initialize were successful and the modules should list below. **Note**, if it is your first time uploading the code and checking the serial monitor after plugging it in, the text should read "RTC was not initialized". This will be important later. 

<p align="left">
 <img  src="https://i.postimg.cc/pVsjdM9g/initialize1.png" width="240">   
</p>

   b. For the loop function, the data should be listed and updated as long as the Feather / Hypnos are connected. Here is what the RTC and SD should look like in the serial monitor:

<p align="left"> 
 <img src="https://i.postimg.cc/q7fgfHCT/hypnos-sd.png" width="240">
</p>

7. Check that the 3VRail and 5VRail LEDs are on
8. Use a multimeter to check the voltages of the rails

    a. Should be 3.3V and 5V respectively

9. Disconnect and reconnect the USB cable making sure the coin cell battery is still connected. This is testing if the coin cell battery gives power to the RTC

10. Press the reset button and check the Serial monitor again

    a. The text that said "RTC was not initialized" should not appear anymore. If that's the case, the coin cell battery is powering the RTC.

<p align="left"> 
 <img src="https://i.postimg.cc/sfmYZZLH/initialize.png" width="240">
</p>

11. ***For 12V boards:

    a. Connect a power source to the +in pin and GND (make sure the power source is at least 3V)

    b. Use a multimeter to measure the voltage between the out+ and GND pins, ensuring the 5V solder bridge is connected and is turned on in the code

    c. The measurement should be the voltage of the power source

## Troubleshooting
* If the RTC does not initialize:
   * Make sure the 3V solder bridge is connected
   * Ensure all of the components are soldered to make a good connection
   * In the code, verify that the 3VRail is turned on
      * Also check that the DS3231 is initialized correctly at pin 12
   * Use a multimeter to check the continuity of the nodes
* If the SD does not initialize:
   * Inspect the pins in the SD card holder
      * Ensure none of the pins are connected to each other
      * Make sure the SD card holder connections are secured to the Hypnos board. IF doesn't work, check [uSD rework](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/uSD-rework)
   * In the code, check the config file to see if the SD is initialized with the correct parameters
      * For the Hypnos, the SD pin is 10
* If the LEDs are not powered:
   * Use a multimeter to check the connection
      * Use the diode function and touch the pads on the board with the red probe on the inner side and the black probe on the outer side
      * The LEDs should be dimly lit. If not, resolder the connection
   * Check to see if the rail is powered in the code. The following code should be used in the setup function to turn the rails on:
```
pinMode(5, OUTPUT);
digitalWrite(5, LOW);  // Sets pin 5, the pin with the 3.3V rail, to output and enables the rail
pinMode(6, OUTPUT);
digitalWrite(6, HIGH); // Sets pin 6, the pin with the 5V rail, to output and enables the rail
```
* The 12V Rail is not outputting the correct voltage
   * Make sure 12V related components are connected
   * Ensure the wires connecting the 12V pin and the power source is secure
