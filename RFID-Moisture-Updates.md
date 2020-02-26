## RFID Moisture Updates

post newest updates at the top and have dividing lines between them:

---

### Feb 25, 2020 - Successful Second RFID Deployment Attempt at Peoria Gardens 
Author: Matt Guo
  * Max and I successfully deployed the RFID hardware to the irrigation boom at Peoria Gardens after some slight mechanical changes to the antenna mount.

<details>
<summary>Show More</summary>
Description

The second attempt at the deployment of the RFID setup went successfully at Peoria Gardens, one week after the initial attempt. We noticed during the first attempt that the antenna was mounted too far away from the RFID tags embedded in the soils of the Pansy crops that we were collecting data from. Due to this, the antenna had a difficult time picking up the signals of the RFID tags. Thus, for the second attempt, a new mechanical design was created to bring the antenna closer to the Pansy soil. The setup looked like this:
<img src=https://user-images.githubusercontent.com/39818100/75389324-31637c00-589b-11ea-9b31-045e49705590.png>

<img src=https://user-images.githubusercontent.com/39818100/75389415-4fc97780-589b-11ea-9f80-91750c02b1b6.png>

The tags were embedded so that they faced parallel with the face of the antenna for maximum and more reliable readability for the RFID hardware. We noticed through testing that if the tags were parallel to the face of the antenna, we would get a stronger RSSI signal.
<img src=https://user-images.githubusercontent.com/39818100/75389532-84d5ca00-589b-11ea-93e9-0f57b5a1ac22.png>

The pelican case with the onboard electronics is situated in the same place as the initial deployment, on the side rail of the irrigation boom. The orientation of the pelican case was done in a way so that a debug light is pointed up for quick check on whether the tags are being read.
<img src=https://user-images.githubusercontent.com/39818100/75389570-961ed680-589b-11ea-86b4-18b164960720.png>

On the slowest speed of the irrigation boom, the tags were being read when swept through the crops. This setup will be in Peoria for the next couple of weeks as we collect RFID moisture data from the plants.


</details>

---

### Feb 18, 2020 - Attempted Initial RFID Reader Deployment to Peoria Gardens 
Author: Matt Guo
  * Max and I attempted to deploy the RFID Reader to Peoria Gardens to log RFID tag data, but was unsuccessful. Second deployment attempt scheduled for Feb 25 2020.

<details>
<summary>Show More</summary>
Description

The first attempt to deploy the RFID Reader to Peoria Gardens was unsuccessful. The irrigation boom was too far away for the RFID antenna to read the RFID tags appropriately. The mounting of the control box and the RFID tags are as follows:

The control box:
<img src=https://user-images.githubusercontent.com/39818100/75075052-d6541280-54b1-11ea-9147-3a17666a67bb.png>

The control box contains the onboard electronics, such as the Feather M0, Hypnos Board, the RFID SparkFun Reader, and the interface board. It includes a light in the form of a NeoPixel for debugging purposes.

The antenna:
<img src=https://user-images.githubusercontent.com/39818100/75075161-11564600-54b2-11ea-9ee8-6ed1d123f6db.png>

The problems with this first attempted deployment was the antenna distance from the RFID tags, which were planted in the Pansy crops. Due to the vertical orientation of the RFID tags in such crops, depicted below, the angle of attack of the beam reading for the RFID antenna was not optimized.

The RFID tags:
<img src=https://user-images.githubusercontent.com/39818100/75075284-511d2d80-54b2-11ea-8bc3-18f51039a9ec.png>

<img src=https://user-images.githubusercontent.com/39818100/75075302-61350d00-54b2-11ea-97bb-dea022bced21.png>

Potential Solutions:
- Figure out a new mounting situation for the RFID antenna that does not interfere with the irrigation boom water spray to bring it closer to the RFID tags.
- Through software, make the readings more sensitive for the antenna.

Redeployment is scheduled for Feb 25, 2020.

</details>

---

### Jan 28, 2020 - RFID Module Read and Write with Loom Libraries
Author: Matt Guo
  * Loom Libraries for SD and RTC have been added to the RFID Read

<details>
<summary>Show More</summary>
Description

The RFID Module supports the OPEnS Hypnos Boards for SD logging and RTC functionality for the constant tag reading functionality. Using the SparkFun RFID Module Library and support, the RFID Reader can now fully display the RSSI, Moisture Value, Frequency of communication, and the customizable EPC of the tag. Below is a picture on the serial monitor showing these values.

<img src=https://user-images.githubusercontent.com/39818100/73309223-b1cc8980-41d6-11ea-9855-d6e1dd098294.png>

The RFID Moisture Feather functionality has now also expanded to writing customizable EPCs for individual tags, using the Feather_Write_EPC Feather M0 sketch. These customizable EPCs can be written directly on the sketch here:

<img src=https://user-images.githubusercontent.com/39818100/73309429-0ec83f80-41d7-11ea-9e20-01a7d2a5641c.png>

With the Serial Monitor prompts showing as follows:

<img src=https://user-images.githubusercontent.com/39818100/73309408-0243e700-41d7-11ea-9563-42a566d04ff3.png>

These combine for great flexibility on how the EPCs can be identified by the reader, and with the Loom module integration to the Constant Read sketch, can be used to log moisture data onto a local SD card, associating the moisture value to the specific, individual tags.

<img src=https://user-images.githubusercontent.com/39818100/73309843-f278d280-41d7-11ea-8714-a4d65aa019b1.png>

The data is saved onto a .csv file on the SD card, pulling and saving data from the RTC for time and date, EPC header, Moisture value, Frequency that was used for communication, and the RSSI of the signal. Below is a figure of the logged data.

<img src=https://user-images.githubusercontent.com/39818100/73309937-1a683600-41d8-11ea-9e51-ea47a1187ce4.png>

Future Revisions:
- Putting the entire EPC string and saving that into the .csv file instead of simply the header.

</details>

---

### Dec 5, 2019 - Unified PCB for RFID Module and Feather M0
Author: Matt Guo
  * Created a working unified PCB for the RFID Module and Feather M0

<details>
<summary>Show More</summary>
Description

A unified PCB that interfaces the RFID Module to the Feather M0 has been designed, soldered, and tested. This PCB contains necessary routing from the TX and RX lines (Pins 11 and 10 on the Feather M0) to the soft-serial port on the SparkFun Simultaneous RFID Reader (Pins 2 and 3 on the RFID Module). Two SN74AHCT125N Logic Level shifters are used on this board, one that level shifts from 3.3V to 5V for the RFID Module, and the other from 5V to 3.3V for the Feather M0. Below is a figure of the board file for the interface PCB.

<img src=https://user-images.githubusercontent.com/39818100/70280435-42ee2980-176d-11ea-9f31-ef482e725307.png>

The top layer of the board lies the 5V plane from the USB pin of the Feather M0. This is what is used to power the 5V level shifter and the RFID Module. The bottom of the board contains the common ground plane. The "Analog In" ports of the RFID Module hookup, which is based off of the same topology as an Arduino UNO, is connected to GPIO A0 - A5 of the Feather M0, should additional GPIO be needed for this design.

The interface board sandwiches the Feather M0 and the RFID Module, with the RFID Module on the bottom and the Feather M0 on the top for ease of access. This is best illustrated in the pictures below.

<img src=https://user-images.githubusercontent.com/39818100/70280720-f22b0080-176d-11ea-9209-cb4d07f83a17.png>
<img src=https://user-images.githubusercontent.com/39818100/70280768-14248300-176e-11ea-9df7-96b86d155d40.png>

The red bottom board is the RFID Module, and two board on top of the interface board is the Feather M0 and the Adafruit Relay Switch used to control the irrigation system.

This board was also tested using the Arduino IDE and the revised Feather M0 skeleton code detailed in the previous update log. The 3.3V TX line from the Feather M0 is logic level shifted up to 5V for the RX line of the RFID Module, and the 5V TX of the RFID Module is then logic level shifted down to 3.3V for the Feather M0. The figure below illustrates proper initialization communication between the two.

<img src=https://user-images.githubusercontent.com/39818100/70280306-fe628e00-176c-11ea-8b6e-fb929a156c47.png>



Future Revisions
- A long header connection is mandatory between the Interface Board and the RFID Module. While not a future PCB revision, additional units to be soldered should take this into account.
- A silkscreen message for the Capacitor value size, which should be 0.1uF 0805, could be written on the top layer of the board for ease of soldering.
- Better Thermal relief connections of the GND pins of the SN74AHCT125N should be added for ease of soldering.
- Indicator LEDs from the 3.3V and 5V power rails of this board could be added to show proper interfacing of the Interface Board.

Resources

* [Design Files](https://github.com/mattguo5/RFID-VWC/tree/master/Hardware/RevB)

</details>

---

### Nov 21, 2019 - Deployment of Soil Moisture Dataloggers at Peoria Gardens 
Author: Matt Guo & Max Chu
  * Adafruit Soil Moisture Sensors deployed at Peoria Gardens

<details>
<summary>Show More</summary>
Description

The Soil Moisture Dataloggers passed the OPEnS lab QA test, deeming it worthy to be deployed at Peoria Gardens. Three Dataloggers were deployed, with 5 Adafruit Capacitive Soil Moisture Sensors attached to each of the Dataloggers, bringing a total of 15 different sensors testing the moisture level of different soils. Each of the Dataloggers uses one Feather M0 with a multiplexer running on Loom and an OPEnS Hypnos Board to log the moisture value and the timestamp of the measurement. A 6 cell battery is used to power these Dataloggers, capable of a runtime of 10 days per single charge.

Below is the setup of a Datalogger:
<img src=https://user-images.githubusercontent.com/39818100/69679799-e5b3f300-105d-11ea-984d-1dbe5b74cdbf.png>

The PORT number, start time, plant, and box numbers are listed below.

BOX 1 - Measuring Japanese Holly (start time: 2:14pm 11/21/2019)
- Furthest Sensor:     PORT7
- 2nd Furthest Sensor: PORT5
- 3rd Furthest Sensor: PORT4
- 4th Furthest Sensor: PORT2
- Closest Sensor:      PORT0

<img src=https://user-images.githubusercontent.com/39818100/69679973-6e329380-105e-11ea-9894-3ed6015b0f4d.png>

BOX2 - Measuring Pansy Fizzle Sizzle Mix (start time: 2:04pm 11/21/2019)
- Furthest Sensor:     PORT0
- 2nd Furthest Sensor: PORT1
- 3rd Furthest Sensor: PORT4
- 4th Furthest Sensor: PORT6
- Closest Sensor:      PORT7

<img src=https://user-images.githubusercontent.com/39818100/69680135-d2edee00-105e-11ea-9d2c-4a1248e179fd.png>


BOX3 - Measuring Primula (start time: 2:24pm 11/21/2019)
- Furthest Sensor:     PORT0
- 2nd Furthest Sensor: PORT1
- 3rd Furthest Sensor: PORT4
- 4th Furthest Sensor: PORT6
- Closest Sensor:      PORT7

<img src=https://user-images.githubusercontent.com/39818100/69680202-0b8dc780-105f-11ea-8938-37b6f38d7c84.png>

</details>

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