## Sap Flow Meter Updates

---
### February 2, 2021 - 

Author: Ryan Bohl
 
*  The first draft of the Hardwarex paper has been submitted! 
*  There was a build party on 1/26/2021 for assembling one more probe setup and documenting the process.
   Videos of the assembly can be viewed in the OPEnS drive in the Sapflow meter project folder. There is a folder here titled "build videos."
   It was difficult to get footage in focus. Therefore, several photos were taken. These can be found in:
   2021 uploaded files --> upload --> Hardwarex documentation --> 1/26/2021 build
*  The individual PCBs have been fully assembled, but there have been difficulties in connecting them together. 
   The link to the 20 awg wires within the BOM should probably be changed. It is very difficult to feed these wires through the small through holes. This 
   is the last major step in the hardware assembly. Testing this hardware should be easy, as most pieces from the past functioning setup can be used.

Additionally,

*  I am leaving the project within a week. I have revised the wiki to more closely reflect the current state of the project. 
*  I will work to create another functioning unit to store in the lab cabinet where it can be accessed by Jackson.
*  Other Materials (Non PCBs) will be stored in OPEnS shed
*  I will commit the current revision of the arduino code into github where it can be linked to the hardwarex paper through Zenodo
*  Further Research and Development on the project is put on hold.

I will still be able to be reached through the hardwarex revision process. 



---

### January 12, 2021 - 

Author: Ryan Bohl
 
*  New probes have been rebuilt. Removing watchdog timers and increasing precision have improved testing results
*  Project is ending current RD phase. There is a current focus on the Hardwarex publication.

Deployed 1 probe into 1 tree:

- Modified sleep times to reduce current draw and increase battery life
- New flex probes were manufactured with increased thermal paste
- Removed LoRa functionality in previous deployment. We hope to test LoRa again with more RD time

---

 ### May 12, 2020 - Field Testing Unsuccessful

Author: Marshal Horn
 
*  Field testing uncovered many hardware issues.
*  Hardware and firmware changed significantly since lab testing.


Deployed 9 probes into 9 cherry trees. Ran into several issues:

- Current consumption was much higher than previous tests, due to differential I2C drivers
- Thermal resistance of probes was greatly deteriorated due to poor contact inside the stainless needles
- Possible hardware issues related to RTC time
- LoRa range was only 500m with 1/4 wavelength whip antennas

---



