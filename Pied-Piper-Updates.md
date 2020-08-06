## Pied Piper Updates | [Wiki](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Pied-Piper) | [Github](https://github.com/OPEnSLab-OSU/PiedPiper)

### 5/18/2020 - New PCB Designed and Ordered
A new PCB for the Pied Piper has been designed and is in the process of being manufactured. The new board includes breakouts for the individual potentiometers that control the audio conditioner allowing for ease of access with the user. Additionally, a DIP switch has been added to control different modes of the system. Finally, the board has been designed to run off of a single 12 volt power supply to reduce the number of external connections needed. 
![PPPCB2](https://user-images.githubusercontent.com/48225440/82253837-94970480-9906-11ea-853b-42db8f25600d.png)

**Elijah Shumway**

### 5/6/2020 - Initial Testing with Trap and Vibration Exciter
The new vibration exciter and trap were tested, and the exciter can easily propagate signals further than one meter through a substrate. Additionally, the Pied Piper system was able to successfully detect a simulated male mating call from over a meter away and triggered the female mating call for playback.

**Elijah Shumway**

### 4/27/2020 - Trap Modeled and Printed
The trap for the Pied Piper has been modeled and printed and is now ready for use. Construction of the full Pied Piper system is underway and is on its way to be ready for full system testing by the following week.
![TrapSide](https://user-images.githubusercontent.com/48225440/80526371-7cefe000-8947-11ea-9abe-d859c85a8aae.jpg) 
![TrapTop](https://user-images.githubusercontent.com/48225440/80526310-66e21f80-8947-11ea-8650-908f03fdbff4.jpg) 
![TrapBothTop](https://user-images.githubusercontent.com/48225440/80526210-431ed980-8947-11ea-9b6d-3b45231a6660.jpg) 

**Elijah Shumway**


### 4/20/2020 - New Audio Exciter
The previous LRA used for vibration excitement has been traded out for a 30 mm Dayton audio exciter. This audio exciter is much stronger and can propagate the mimic signal much farther through the substrate. Additionally, the trap for the system is in the process of being 3D modeled.

**Elijah Shumway**

### 3/9/2020 - New Contact Mic Housing
A new contact mic housing has been designed to provide a stronger connection between the contact microphone and the substrate. Once printed, this new enclosure will be tested to determine the accuracy of the system.
![micHouse2](https://user-images.githubusercontent.com/48225440/76261486-5d75ea00-6217-11ea-83ef-b83dd1d2c417.png)

**Elijah Shumway**

### 3/6/2020 - System Testing
After successful initial tests with insect detection, further testing was performed to determine the accuracy of the system. In these tests, a linear resonant actuator(LRA) was used to simulate an insect. The LRA was tuned against previous recordings using a laser vibrometer to ensure the LRA was producing the same amplitude and frequency spectrum of the insect in question. After tuning to the correct parameters, the Pied Piper system was attached to the substrate to test its accuracy in recognizing the insect at various distances from the LRA. At each distance the system was tested against 6 repetitions of the insects mating call, and the number of successful detections were counted. After testing, it was determined that the Pied Piper system can detect the male mating call with 86.67% accuracy up to a distance of 25 cm. Further testing is planned to determine accuracy at longer distances and to gain insight into the overall accuracy of the system

**Elijah Shumway**

### 3/3/2020 - Redesigned PCB 
Redesigned the PCB to use an LM386 audio amplifier instead of the MAX9744. This switch cut the size of the PCB approximately in half, and will decrease the power required the run the system in playback mode. An attached gain and volume control will allow the board to be tuned to match the amplitude of the physical insect.

**Elijah Shumway**

### 2/11/2020 - Fixed issues with TPIC6B595 Shift Register
Discovered an issue in the code that caused the shift register to behave strangely. The TPIC6B595 is now able to correctly turn on different inputs to the Audio FX board, allowing for a maximum of 8 different audio files to be played. Additionally, all of the Audio pins are now mapped to their respective inputs from the control board i.e. sending a 1 to the shift register will cause Audio pin 1 to play.

**Elijah Shumway**

### 2/10/2020 - Improved Detection Algorithm
Improved the frequency checking portion of the insect detection algorithm. The code now more effectively measures the ending frequency of the mating call to the initial frequency. This makes the algorithm more accurate and has lowered the amount of false positives generated.

**Elijah Shumway**

### 1/24/2020 - Bug Fixing
Discovered a bug in the code that was causing false positives when running detection. Fixed the bug and adjusted detection parameters to be more effective at only detecting the insect in question

**Elijah Shumway**

 ### 1/16/2020 - Successful Detection Through Substrate
After the implementation of the SSM2166 audio conditioner IC, the sensitivity of the contact mic was greatly increased, allowing for the detection of extremely quiet sources of vibrations. This increased sensitivity allowed the system to be able to accurately detect the insect's mating call created through a vibration motor. Further testing needs to be conducted in order to increase the accuracy and efficiency of the system towards detecting insects, but it has been successful in detecting an insect mating call through a substrate.

**Elijah Shumway**

 ### 11/22/2019 - Contact Mic Enclosure Printed
A component to better connect the contact mic to a substrate has been modeled and printed. This component will allow the user to attach a contact mic securely to various widths of substrates and more effectively measure vibrations across the substrate.

**Elijah Shumway**

 ### 11/15/2019 - Collective Update
The Pied Piper has gone from components on a bread board, to a condensed PCB that houses all of the hardware for the system. An audio input conditioner IC with an integrated amplifier has been installed on the PCB in order to increase the clarity of any incoming vibrations, hopefully allowing the Pied Piper to more effectively recognize insects on a substrate. Additionally, 3D printed parts to house the vibration motor and the contact mics have been modeled and printed. These parts allow for a solid contact between the components and the substrate, allowing for a stronger signal to be detected through the substrate.

 **Elijah Shumway**

 ### 11/12/2019 - Vibration Motor Enclosure Printed
The vibration motor enclosure has been modeled and printed. This piece allows for solid contact between the vibration motor and the substrate, allowing for a stronger signal to be applied to the substrate
![PiedPiper](https://user-images.githubusercontent.com/48225440/68720282-9650cb80-0563-11ea-9788-1de3ecc1af36.jpg)

 **Elijah Shumway**

 ### 11/4/2019 - PCB Designed and Ordered

The custom PCB for housing the Pied Piper microcontrollers and ICs has been designed and ordered. Further testing into improving the system's sensitivity will be conducted on the PCB's arrival 

**Elijah Shumway**

### 10/11/2019 - Detection Algorithm improved

The detection algorithm can now detect the presence of insects in half the time as before, with no loss of accuracy 
 
 **Elijah Shumway**