## RFID Moisture Updates

post newest updates at the top and have dividing lines between them:

---

 ### Nov 12, 2019 - Feather M0 Port of Sparkfun RFID code

Author: Matt Guo
 
*  Successful port of Sparkfun RFID constant read to Feather M0

<details>
<summary>Show More</summary>

Description

 A successful port of the Sparkfun RFID constant read Arduino code to the Feather M0 has been made. To make this port successful, SN74AHCT125N logic level shifters were needed. These logic level shifters were used over the sparkfun breakout for their faster slew rates, required for high baud rate for the UART transmission. The SN74AHCT125N is a one-way logic level shifter - it can only go from 3.3V to 5V, or vice versa. The output logic level is dictated by the Vcc voltage. Two of these shifters were used for the design, one to transition from 3.3V to 5V, and the other going from 5V to 3.3V.

Below is the current setup for the RFID Soil Moisture Sensor Hardware:

<img src=https://user-images.githubusercontent.com/39818100/69678831-81902f80-105b-11ea-89e3-63ce13573fdc.png>

 The original Sparkfun RFID constant read code for the Arduino Uno utilizes the softSerial library for Tx and Rx pins on GPIO 2 and 3. When porting over to the Feather M0, this softSerial library is not available, thus alternatives were needed. Adapted from Adafruit's website on 'Adapting Uno Sketches to the M0', PIO_SERCOM's pinPeripheral was initialized on the code to the Feather M0's pins 10 and 11 for Tx and Rx. This allows the creation of a new serial, arbitrarily called as rfidSerial, to be used whenever UART communication is needed in the sketch.

<img src=https://user-images.githubusercontent.com/39818100/69678617-ea2adc80-105a-11ea-9650-4d671e52497c.png>

 Error's occurred whenever the rfidSerial was closed and reinitialized to actively change the baud rate, which was initially handled in the setupNano() function from the Constant Read code. This was avoided by initializing the rfidSerial to a set baud rate of 115200 and leaving the communication handling to 115200.

<img src=https://user-images.githubusercontent.com/39818100/69678697-29f1c400-105b-11ea-82f4-630a0f1e94cb.png>

References:
- [Adapting Sketches to M0](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/adapting-sketches-to-m0)
- [Creating a new Serial](https://learn.adafruit.com/using-atsamd21-sercom-to-add-more-spi-i2c-serial-ports/creating-a-new-serial)
- [SN74AHCT125N Datasheet](https://www.ti.com/lit/ds/symlink/sn74ahct125.pdf)
 
</details>
