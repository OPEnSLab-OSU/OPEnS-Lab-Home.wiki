## Sap Flow Meter Updates



---

 ### May 12, 2020 - Field Testing Unsuccessful

Author: Marshal Horn
 
*  Field testing uncovered many hardware issues.
*  Hardware and firmware changed significantly since lab testing.

<details>
<summary>show more</summary>
Deployed 9 probes into 9 cherry trees. Ran into several issues:

- Current consumption was much higher than previous tests, due to differential I2C drivers
- Thermal resistance of probes was greatly deteriorated due to poor contact inside the stainless needles
- Possible hardware issues related to RTC time
- LoRa range was only 500m with 1/4 wavelength whip antennas

---

 ### January 12, 2021 - 

Author: Ryan Bohl
 
*  New probes have been rebuilt. Removing watchdog timers and increasing precision have improved testing results
*  Project is ending current RD phase. There is a current focus on the Hardwarex publication.

<details>
<summary>show more</summary>
Deployed 9 probes into 9 cherry trees. Ran into several issues:

- Modified sleep times to reduce current draw and increase battery life
- New flex probes were manufactured with a lot of thermal paste
- Removed LoRa functionality in previous deployment. We hope to test LoRa again with more RD time

---

