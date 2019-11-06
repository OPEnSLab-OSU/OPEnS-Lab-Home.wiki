### November 6, 2019 - Extra functionality and testing

Since the migration into Loom 2, we have developed a way to use infrared wave lengths in order to more accurately detect plants. Plants reflect green and near-infrared light, both of which our Weed Seeker has the ability to sense; instead of using only color to sense weeds, we will be testing out a combination of color sensing as well as the infrared, simultaneously. 
With Weed Seeker back up and running for the first time since Loom 2 migration, we will be able to test the product in the field, collecting data in order to determine what wavelengths are sensed in terms of various types of soils and vegetation. 

**Colton Shaw**

### October 21, 2019 - Loom 2 migration and second prototype

We are currently in transition from Loom to Loom 2. This means we are reintegrating our TTL Weatherproof Camera and Triad Sensor into this new version. This implementation is an ongoing process.
The second prototype of the WeedWarden is complete, aside from the enclosure which needs to be touched upon. This second WeedWarden will allow us to field test more effectively by doubling our ability to gathering data, allowing us to augment and tailor our software faster. It will also allow us to recreate the scenario in which there would be sensors on either side of a tractor. 

**Colton Shaw**

### September 10, 2019 - TTL Weatherproof Camera not saving a picture to SD

To resolve this issue, I looked at how I split the camera setup and the snapshot function. The issue was that no new pictures were actually being taken, and the pictures would either be repetitive or would not save properly. By splitting up the functions the camera would not reset after each picture and would send the same or corrupted image to be saved. Instead of keeping these split, combining the functions allowed the camera to reset properly in order to take a new picture.

**Brendan Miller**

### September 20, 2019 - Weather Proof Container

We have migrated from our cardboard box to a more professional plastic container that houses all the nonwaterproof components of WeedWarden. On top of the box is the mounted TTL Weatherproof camera, and connected to the sides is a power switch and a 5V power source. Given that the front of the container is clear plastic, the triad sensor will be able to detect color with no issue.

**Brendan Miller**