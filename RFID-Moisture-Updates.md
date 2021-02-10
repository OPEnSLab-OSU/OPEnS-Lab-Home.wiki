## RFID Moisture Updates

post newest updates at the top and have dividing lines between them:

### February 10, 2021- Heat sink added to the enclosure 

A heat sink was added to the front of the box where the RFID reader is attached since the reader can get hot when in use.

<details>
<summary>Show More</summary> 
<img src=https://github.com/OPEnSLab-OSU/RFID-VWC/blob/master/Documentation/heatsink%20added.jpg>

</details>

---
 
### June 5, 2020 - Irrigation Spray Test with Aluminum Foil
Author: Matt Guo
  * The addition of a metal mesh on the RFID tag, facing the antenna, was explored using the irrigation spray system, with results showing that no metal yielded best results

<details>
<summary>Show More</summary>
Description

As mentioned in the previous updates, one of the future improvement ideas was the incorporate some metal on one side of the RFID tag to try to clean up the reading. The idea was that the metal would interfere with the signal reading provided by the RFID tag until the antenna was at a certain proximity away from the tag. If this were the case, then the antenna would then read the information from the tag at a much more acceptable distance away, thus combating the premature turn on of the irrigation spray.

Aluminum foil was used to test this theory for its cheap and quick ease of use. Three different designs were done on the RFID tags:
<img src=https://user-images.githubusercontent.com/39818100/83978777-90835480-a8be-11ea-880e-855da21148be.png>

Design A places a small piece of tin foil across the center of the tag, where the capacitor and the majority of the RFID tag traces are located. Three different tags were used for this specific design, one with one layer of foil, another with two layers, and the third with three layers.

Design B covers the entire face of the RFID tag with tin foil. Much like Design A, three different RFID tags with different amount of layers for this particular design was used.

Design C spreads the tin foil in small pieces throughout the face of the tag. The hope for this was that due to some exposed areas, the signal should still be able to penetrate to the tag and preventing a complete loss of connection. At an essence, Design C should preserve the best signal of the three designs considered, then comes Design A, and Design B should impede signal strength the most.

Unfortunately, after trials at Peoria Gardens, even Design C, which should have preserved the signal the best, brought too much metal interference to reliably turn on the irrigation system. Even the slightest amounts of foil on the face of the tags blocked the signal too much for the tags to be read, even with the irrigation boom being directly over the potted plants.

Different Implementation:

After the unsuccessful tin foil experiment, I tweaked the read power of the antenna, setting it to smaller dBm. This can be done via software during the setup process of the sketch.
<img src=https://user-images.githubusercontent.com/39818100/83978788-9bd68000-a8be-11ea-90c9-7108b9e78a97.png>

The adjustment of the read power from the antenna does not provide a linear relationship to the distance read on the RFID tag. Originally it was set to 25.00dBm. I found that at 18.00dBm, the antenna would not read the RFID tag in the plants, even if the irrigation boom was directly over said plant. 20.00dBm provided the most consistent lower power read, though did not entirely solve the premature turn on by the irrigation system. Further experimentation is needed.

<img src=https://user-images.githubusercontent.com/39818100/83979166-2f10b500-a8c1-11ea-8995-473e4c0a42ae.png>

It should be noted that the moisture level of the soil impedes with the RFID signal. Lowering the power of the antenna could cut off communication with the RFID tag at very wet soil values.

</details>

---

### May 29, 2020 - Initial Irrigation Spray Test
Author: Matt Guo
  * A successful initial test was done for the irrigation spray of the irrigation boom, controlled via the Adafruit M0.

<details>
<summary>Show More</summary>
Description

With a successful install for the Adafruit Relay on the irrigation controller done (see previous update), a testing script was used turn on and off the irrigation spray while simultaneously identifying the RFID tags. The RFID antenna would read the EPC of the tag at a specific RSSI signal strength, then proceed to read the RFID moisture value sensed by the soil, and then turn on the irrigation spray by toggling the GPIO A0 of the microcontroller. Using the Adafruit Relay, which is connected to the spray toggle switch of the irrigation controller, this effectively controls the spray autonomously.

A video is shown of this performance, found on the link below:
* [Test Video](https://drive.google.com/open?id=1p1xAWXGRw_uTWH78QJ-nqFYM6XYP3PMk)

Future Improvements

Despite the success of reading the RFID tag and autonomously controlling the irrigation spray, a few tweaks are needed in the design. As can be seen in the video of the test, the irrigation system prematurely turns on prior to the boom reaching the identified plant. This is due to the large range that the antenna has to reading these specific tasks. To minimize water loss, potential hardware solutions such as adding a metal lining to one side of the tag, facing towards the antenna, can be done to provide a cleaner read. Adjusting the power level of the antenna could also be explored.

</details>

---

### May 15, 2020 - Integration of Irrigation Spray Control with RFID Hardware
Author: Matt Guo
  * An Irrigation Spray Controller was borrowed from Peoria Gardens to electrically manipulate the irrigation spray on the boom, integrated with the RFID hardware.

<details>
<summary>Show More</summary>
Description

Peoria Gardens uses a slightly outdated, custom-made Irrigation Spray Controller that allows for full control of the irrigation boom, including boom speed and spray control. For the next part of this RFID project, the Adafruit Relay, controlled by the Feather M0, needs to be electrically hooked up to the Irrigation Spray Controller for full autonomous control of the spray system when sensing RFID tags. Specifically, the three way switch on the Irrigation Spray Controller needs to be electrically controlled by a GPIO on the Feather M0.

<img src=https://user-images.githubusercontent.com/39818100/83686957-f65e9c00-a59f-11ea-8605-322841f1574c.png>

These two tri-state switches control the Irrigation Boom Spray of the entire system. The left switch, when flipped up, controls the forward-path switch for the right side irrigation boom, while the right switch controls the forward-path switch for the left side irrigation boom. Both switches, when flipped down, controls both the forward-path and backward-path spray from the irrigation boom. After some talks with Nico Ardans, electrically manipulating the forward-path switch is the more general standard to use.

<img src=https://user-images.githubusercontent.com/39818100/83687304-6ec55d00-a5a0-11ea-9776-134b4fb02b7e.png>
<img src=https://user-images.githubusercontent.com/39818100/83687377-8270c380-a5a0-11ea-802b-ba80bb098575.png>

The two tri-state switches that control the irrigation spray are the MTE106E Tri-State Switches from ALCO, which are now a discontinued product. When in the neutral position, the three metal joins on the switch are all disconnected, thus producing an open circuit. When flipped up, the middle and bottom leads are shorted together. When flipped down, the middle and top leads are shorted together. Due to this, it should be massively cautioned that the top and bottom leads never be shorted together in any state.

The simple solution that was used to electrically control the irrigation spray is to directly solder two leads of a wire, connected on the other end by the Adafruit Relay, to the bottom and middle leads of the left switch (this is because our test RFID hardware is mounted on the right side of the irrigation boom). This puts the electrical control and the mechanical switch control in parallel. It is worth noting, however, that with this method, partial user controlability is maintained for flipping the switch up - if the Adafruit Relay is on the open position, they could be manually shorted by the switch to turn on the irrigation system. However, the user MUST caution themselves, and cannot flip the switch in the down position to avoid shorting the top and bottom leads together. A more refined electrical solution must be done in the future.


</details>

---

### May 1, 2020 - Successful Implementation of New RFID Antenna Redesign
Author: Matt Guo
  * After a second week of tuning the mechanical aspects of the RFID Antenna design, the RFID mount has been successfully implemented, with the redesigned mounting design for stronger support.

<details>
<summary>Show More</summary>
Description

Due to the unsuccessful initial attempt to implement the RFID Antenna redesign, a slight tweak has been done to the hardware for a better support on the metal irrigation rail. Rather than having the initial contact point of the metal on the irrigation rail to the 3D printed ABS, rubber stickers have been put in between the contact point to provide for better friction.

<img src=https://user-images.githubusercontent.com/39818100/82108957-8323e180-96e7-11ea-9729-f718297dbf54.png>

With this, the frictional force provided by the contact point between the rubber and the metal rail would outweigh the weight of the RFID Antenna, giving a more robust implementation.

<img src=https://user-images.githubusercontent.com/39818100/82108989-c1b99c00-96e7-11ea-9fa4-2a7196f00520.png>

The hardware for data collection of the RFID moisture values have been completed, and will undergo two weeks of moisture value collection that can then be mapped to the subjective Peoria gardens moisture value scale. To do this, eight different RFID tags were embedded in the pansy crops, evenly spaced out. When the irrigation control sweeps through the crops, the RFID antenna will collect the EPC of the tags, along with the moisture readings and RSSI.

<img src=https://user-images.githubusercontent.com/39818100/82109066-38569980-96e8-11ea-9f73-484636987dc1.png>


</details>

---

### April 24, 2020 - First Attempt to Implement New RFID Antenna Redesign
Author: Matt Guo
  * A Redesign in the RFID mount has been completed and attempted to implement on the Irrigation boom. Another Redesign is needed for the mechanical system.

<details>
<summary>Show More</summary>
Description

A redesign in the irrigation boom to RFID antenna hardware was done to provide greater support to the structure. By adding more width to the overall 3D printed piece, the mechanical structure should be able to support the weight of the antenna with the added pressure from the plastic sheet.

The tolerance of the 3D printed piece had been adjusted prior to the redesign to relieve the tension off of the screws. This adjustment in the tolerance was too much, and left no clamping force into the irrigation boom. A new piece is needed for implementation.

<img src= https://user-images.githubusercontent.com/39818100/80892726-2d7c1d80-8c81-11ea-8ce4-7612f0ee4687.png>

<img src= https://user-images.githubusercontent.com/39818100/80892732-3967df80-8c81-11ea-81e8-3afc9fe898aa.png>

What's Next:
- The tolerance on the piece to mount onto the 1 inch rail needs to be investigated.
- The addition of a rubber or pliable material to limit the contact of metal to plastic connection may be needed for additional friction.

</details>

---

### April 17, 2020 - Peoria Gardens RFID Mount Checkup
Author: Matt Guo
  * Went to Peoria Gardens to check on the RFID Antenna mount, found a flaw in the design, and will work on a mechanical fix.

<details>
<summary>Show More</summary>
Description

In early April, we received an email from Nico Aidans at Peoria Gardens that stated the antenna mount on the irrigation boom needed tweaking. It seemed that the RFID Antenna mount is prone to getting caught on the plastic sheet mechanically controlled on the irrigation boom. This plastic sheet is often used to shunt the growth of certain plants, which can get caught by the RFID Antenna mount.

The stress of dragging the plastic sheet caused the RFID Antenna to snap from the irrigation boom, showing us the weakest point of the irrigation mount. The images below show the weakest point of the irrigation setup:
<img src=https://user-images.githubusercontent.com/39818100/80892537-cc077f00-8c7f-11ea-9018-073c80b63909.png>

<img src=https://user-images.githubusercontent.com/39818100/80892540-d590e700-8c7f-11ea-9fd7-9f20477a9d0a.png>

<img src=https://user-images.githubusercontent.com/39818100/80892547-dde92200-8c7f-11ea-9bed-ef0bea6187c5.png>

What's Next:
- A redesign in the antenna to irrigation rail piece is currently being redesigned by adding the support structure larger.

</details>

---

### Mar 09, 2020 - Initial State Machine RFID Irrigation Code
Author: Matt Guo
  * Created RevA on State Machine implementation on RFID irrigation code, awaiting proper threshold macros from calibrated data.

<details>
<summary>Show More</summary>
Description

The RFID irrigation State Machine code is implemented in black box format on the calibration procedure of the RFID tags for added mobility in the timeline of the project, ensuring that the irrigation State Machine code is not halted by any progress on the RFID calibration. Essentially, the implementation of the irrigation State Machine should be such that it only accepted two calibration points from the RFID calibration procedure: a low threshold number and a high threshold number. Everything else can be abstracted out.
<img src=https://user-images.githubusercontent.com/39818100/76253182-6a8add00-6207-11ea-94e1-b7983a01a72b.png>

These macros for the low threshold and high threshold contains the proper controls for the implemented state machine, and are the only input unknown interfaces for this code, at of this current date.

The template of the code still contains foundations of constant read implementation for the Feather M0, which was also taken from the Sparkfun RFID Constant Read example from the library. The biggest changes, of course, is the added implementation of the State Machine and the tag objects embedded to the program.

The data on each tag is abstracted and grouped into tag structs, defined globally in the program:
<img src=https://user-images.githubusercontent.com/39818100/76253422-ebe26f80-6207-11ea-88bf-2568d1db4a4e.png>

These contain the last moisture value retrieved, RSSI, threshold, current state, etc. The motivation behind doing this way is that each tag done can have a separate State Machine for added robustness on the overall implementation; rather than constantly having to infer that each tag will share the same state, they can all be separated into different states for a more precise irrigation system, with the cost of added computation and complexity.

The tag objects are stored in a global tag object array of a known size, which is set in the macro at the beginning of the program. The true size of this will be determined at implementation launch, once we are sure of the quantity of needed tags.
<img src=https://user-images.githubusercontent.com/39818100/76253664-53002400-6208-11ea-9e9b-00c1760ff205.png>

An initial sweep of the program is needed to read all of the tags and store them in the array. The EPC information, previous moisture value, RSSI, etc are all stored in this array of tag objects. Once the system identifies a new tag based off of a new EPC, then it will store that new tag object into the array.
<img src=https://user-images.githubusercontent.com/39818100/76253932-d15cc600-6208-11ea-9bf6-6b4e8fa69910.png>
<img src=https://user-images.githubusercontent.com/39818100/76253976-e6395980-6208-11ea-89d1-20b30e16c68f.png>

If the system finds a tag that so happens to already reside in the global array of tag objects, it will update the parameters of that object and then proceed to implement the State Machine of that identified tag.
<img src=https://user-images.githubusercontent.com/39818100/76254089-154fcb00-6209-11ea-9a75-5e537f1905ef.png>

The State Machine contains three important states: a threshold comparison state, a wet cycle state, and a dry cycle state. At the comparison state, the identified tags stored threshold rating (max or min) is checked. If the tag contains a low threshold rating, then that means that specific plant is on the wet cycle, and the state is changed to the wet cycle state. If the tag contains a high threshold rating, then that means that specific plant is on the dry cycle, and the state is changed to the dry cycle state. At the wet cycle, the plant is continuously watered until the moisture value is at or below that threshold rating. Once this happens, then the tag will revert to a high threshold rating so that the next pass can be a dry state. For the dry cycle, the RFID will monitor the current moisture of the tag to see if it has hit the dry threshold. If the current moisture value has not quite reached that dry threshold, then it means that the plant is still considered to be a bit wet, thus will keep drying that plant. Once the plant is sufficiently dry, i.e. the current moisture value is as high or higher than the high threshold value, then the state will be triggered to a wet cycle. This creates the needed oscillation for the plants that Peoria Gardens wants.
<img src=https://user-images.githubusercontent.com/39818100/76254658-17665980-620a-11ea-8a1b-5ec6ccbd297a.png>
<img src=https://user-images.githubusercontent.com/39818100/76254723-31a03780-620a-11ea-933b-0787ee291dbc.png>
<img src=https://user-images.githubusercontent.com/39818100/76254767-4250ad80-620a-11ea-81eb-c93e5d1b3840.png>

What's Next:
- An overall Fertigate state is needed for this implementation, which can be done by pulling the second EPC hex data for each individual tag to see if they are a part of the fertigate pass or not. This state cannot be individualized for each tag object, but must be for the overarching system.
- The current implementation for the relay watering is to turn on for a specified amount of time before needing to turn off for the next reading loop. Ideally, this would be continuous until it reaches a tag or a moisture value that designates a turn off. This should be implemented next.


</details>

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