# Feather M0:
## Be sure the software you intend to use has been uploaded to the Feather.
1. Open the Arduino IDE
2. Connect the Feather to computer via USB
3. Go to Tools on the top left
4. Select "Board" and set it to “Loomified Feather M0.” If this option doesn’t appear you need to make sure you’ve installed Loom and the Loom boards correctly. <https://github.com/OPEnSLab-OSU/Loom-V4/blob/main/README.md>
<img src="https://raw.githubusercontent.com/OPEnSLab-OSU/OPEnS-Lab-Home/master/Deployment%20Images/IDE01.png" alt="alt text" title="image Title"/>
5. Find "Port" and select the board's port. On Windows this will most likely be called COM.
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/IDE02.png" alt="alt text" title="image Title"/>

6. Upload the code into the board via the arrow that's under the menu bar.
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/IDE03.png" alt="alt text" title="image Title"/>

7. Code is now uploaded.
8. Reselect the port because it'll reset
9. Display the serial monitor by clicking the magnifying button in the top right. If your code prints any text it should show up here.

<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/IDE04.png" alt="alt text" title="image Title"/>

## Making Sure the Software Works
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/CodeExample03.png" alt="alt text" title="image Title"/>
<em>Line in code initializing sensors</em>

<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/SerialMonitorExample02.png" alt="alt text" title="image Title"/>
<em>Serial monitor output confirming initialization</em>

When your code calls **manager.initialize()** this should initialize your sensors. The above message should appear in your serial monitor. If the message does not appear check your connections.

**NOTE:** This message does not necessarily mean your sensors will work perfectly.

# Connections:
## Secure all connection to increase field reliability.
- Anywhere where you are clamping down on wires make sure that the jacket is pulled back far enough so that the clamp is on the wire, not the jacket.
<!-- Wire image -->
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/JacketClamp.png" alt="alt text" title="image Title"/>
<em>The leftmost wire has enough exposed to make a secure connection, but the rightmost wire does not.</em>

- Having bare wires soldered to through-holes can be risky. If the exposed wires shift in the field you could short two heads. Instead consider soldering a female JST to the through hole.
<!-- JST -->
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/JST.png" alt="alt text" title="image Title"/>
<em>Female JST</em>

- Use hot glue to secure wires into male JSTs. Sometimes people pull on the wires instead of the JST housing resulting in a broken connection.

<img src="https://raw.githubusercontent.com/OPEnSLab-OSU/OPEnS-Lab-Home/master/Deployment%20Images/JSTw%3AHotGlue.jpg" alt="alt text" title="image title"/>

<em>JSt w/ hot glue</em>

# If Using Hypnos:
## Real Time Clock
If your project uses Hypnos’ real time clock (RTC):
After you’ve set the RTC via the serial monitor, power off the feather, and plug it back in. The RTC should’ve kept the time. If you are prompted to set the time again you may have a dead battery. Try replacing the coin cell on the back of the Hypnos.
## Initialization
Are you initializing the Hypnos object with the correct version? The version of each Hypnos board is printed on the bottom of the board. The version of Hypnos you are using should be reflected in the constructor line for the Hypnos object. See below.
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/CodeExample02.png" alt="alt text" title="image Title"/>
<em>Figure 1: Creating a Hypnos Object</em>
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/CodeExample01.png" alt="alt text" title="image Title"/>
<em>Figure 2: Initializing the Hypnos</em>
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/SerialMonitorExample01.png" alt="alt text" title="image Title"/>
<em>Figure 3: Serial monitor output confirming initialization of Hypnos</em>

If your code calls **hypnos.enable()** you should see messages in the serial monitor from the “SD manager” and “Hypnos” confirming initialization of the SD Card and the
If you don’t see these messages:
- make sure the code calls **hypnos.enable()** before **manager.initialize()** like in Figure 2. Is the SD Card working? Sometimes they break.
- Check your connection to the Hypnos. Is the Hypnos receiving power from the feather (see below)?

## Powering The Hypnos
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/Hypnos%20PinOut.png" alt="alt text" title="image Title"/>
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/FeatherPinOut.png" alt="alt text" title="image Title"/>
The Hypnos pin on the left side of the board with “3v3 +3vR” should connect to the pin on the left side of the arduino with “3v3”


This can be acomplished by stacking the Hypnos on top of the Feather.
In order to do this you must first make sure there are female header rails soldered onto the Feather.
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/FeatherWithRails.png" alt="alt text" title="image Title"/>

Next you can stack the Hypnos on the Feather like this:

<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/FeatherHypnosStac.png" alt="alt text" title="image Title"/>

Alternatively, placing both components on a board like this should connect them.
<img src="https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/blob/master/Deployment%20Images/HypnosWithFeather.png" alt="alt text" title="image Title"/>

- Is the SD Card inserted into the Hypnos?
- Is there a coin cell in the Hypnos?
- Is the version of Hypnos you are using reflected in the code? (see Figure 3).
