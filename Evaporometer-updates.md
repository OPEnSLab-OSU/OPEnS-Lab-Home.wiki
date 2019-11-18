## Evaporometer Updates
---

 ### November 17th, 2019 - Back to Basics: Beginning Load Cell Reliability Testing on EvapLite

Author: Marissa Kwon

This update is the first in a series of "Back to Basics" updates, because it is time to review the fundamentals of the load cell hardware. The EvapLite is an environmental sensing unit with only load cell measurements and an ambient temperature and humidity sensor. This version of Evaporometer was recently tested and deployed in the summer of 2019, and will be redesigned with hardware and software changes to provide more accurate load cell readings over time.  

<details>
<summary>Show More</summary>

**A New Approach**

The Evaporometer has undergone many a metamorphasis since the first proof of concept model was designed and deployed in the Summer of 2017.  Results after each deployment have brought back to light similar concerns about the reliability of load cell data.  From the perspective of previous lab members, the solution depended upon a new enclosure design - a way to isolate the strain gauge element from the drastic diurnal temperature changes.  This led significant design improvements in enclosure performance, production cost, and aesthetic appeal.  The underlying issue persists, meanwhile the hardware has seldom changed from the original design.

**Description**

This update aims to summarize possible solutions - not causes - related to inaccurate readings from sensors over long periods of time.  This assumes that the sensing equipment are of reliable quality and _added noise_ is to blame for unreliable readings at the level of precision required. 

When additive noise to a signal causes the output to vary too much from the pure signal value these are two main approaches to the problem, from an electrical engineer's point of view:
* When collecting data: isolate the measurement system hardware from sources of noise.  In our case this could be a reference voltage with substantial ripple, or a consequence of not properly grounding the INA125P amplifier.  
* After data is collected: apply a Low Pass or other digital filter to received uC data to give a higher weighted value to samples that statistically represent reasonable data.  Using a simple exponential filter, for example, will give more or less weight to each new sample, minimizing the impact of quickly changing sample values by design. One drawback is this filter will also provide some lag before the input reaches the actual value, but the constant \alpha can be adjusted to fit our application. 

With a known measurement value (i.e. a load cell with no additional weight applied) we can observe how much the input signal changes with respect to time, temperature change, and other possible sources of noise we are trying to identify.  All of this information will be used to perform a series of tests on the redesigned EvapLite hardware and software.   
</details>
