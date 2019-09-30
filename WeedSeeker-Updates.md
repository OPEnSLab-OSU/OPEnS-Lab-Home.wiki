### September 10, 2019
#### TTL Weatherproof Camera not saving a picture to SD

To resolve this issue, I looked at how I split the camera setup and the snapshot function. The issue was that the no new pictures were actually being taken, and the pictures would either be repetitive or would not save properly. By splitting up the functions the camera would not reset after each picture and would send the same or corrupted image to be saved. Instead of keeping these split, combining the functions allowed the camera to reset properly in order to take a new picture.

**Brendan Miller**
