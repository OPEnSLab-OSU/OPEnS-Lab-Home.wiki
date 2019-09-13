## Hypnos updates

### September 11, 2019 - Hypnos V1 is stable
Author: Bao Nguyen
  * Hypnos V1 proves that it is fully functional

<details>
<summary>Show More</summary>
Hypnos is sent out to 3 different projects for long term testing and also design feedback.

The project that use Hypnos V1 for testing are:
* Sitkanet
* Loom
* SmartRock

Once Hypnos V1 is tested for long term deployment, Hypnos V2 will be ordered + test for extra functionality.

</details>

### September 10, 2019 - SD card fail to initialize
Author: Bao Nguyen
  * SD card fails to initialize, power rail was not turn on before accessing the card

<details>
<summary>Show More</summary>

When testing the first Hypnos PCB, we was able to get the power control as well as RTC DS3231 to work. However, for the SD card, we couldn't get the same behavior as Adafruit Adalogger. The sample sketch that we ran is called Datalogger in File -> Examples -> SD -> Datalogger.

<img src="https://user-images.githubusercontent.com/48141945/64659770-4a15cd80-d3f2-11e9-98d7-a38b3c414fc0.png" width="90%" /> 

<img src="https://user-images.githubusercontent.com/48141945/64659934-10919200-d3f3-11e9-9a46-58c70a4eaa4c.png" width="90%" /> 

The Serial Monitor keeps saying the SD card fails to initialize. The SD card is powered when pin 5 is set to LOW, however, `digitalWrite(5, LOW);` is in the `loop()`. When the `setup()` is run, the code check for the SD card, but the card is not yet powered so the program stuck in a `while(1)` loop. By moving `digitalWrite(5, LOW)` to `setup()`, the SD card work as expected.

</details>
