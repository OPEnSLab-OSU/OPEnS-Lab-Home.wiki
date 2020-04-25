## Table of Contents
- [Overview](#Overview)
- [Pinouts](#Pinouts)
- [Assembly](#Assembly)
  - [Wiring](#Wiring)
  - [Loom Coding with Arduino](#Loom-Coding-with-Arduino)
  - [Without Loom Coding with Arduino](#Without-Loom-Coding-with-Arduino)
- [Which Project Use This Sensor](#Which-Project-Use-This-Sensor)
- [Reference](#Reference)

## Overview
***
<img src = "https://cdn.shopify.com/s/files/1/0019/5952/products/K-30-CO2-Sensor_354x.jpg?v=1530214985" alt = "K30">

The K30 1% CO2 sensor is intended to be built into different host devices that require CO2 monitoring indoors. This sensor is perfect for residential, commercial industrial HVAC or IAQ applications, simple to install that it is pre-calibrated to be ready-to-use, flexible analog and digital outputs, maintenance-free in normal applications, and low cost with significantly low power uses. 

## Pinouts
***

<a href="https://imgbb.com/"><img src="https://i.ibb.co/whJD7m6/K30.png" alt="K30" border="0"></a>

The K30 sensor can be used as several different types of sensors, but in Loom, we use this sensor as UART with Serial Sensor. Because of that, we use four pinouts: G0, G+, TxD, and RxD. The four dotted in black are the pin location in the K30 sensor. 

- **Power Pins**:
  - **G+ and G0**: these are the power pins. Their absolute maximum ratings are 5.5 to 14V, stabilized to within 10%. However, the preferred operating range is between 5V to 9V. Note that these pins are unprotected against reverse connections. 

- **UART Logic Pins**:
  - **TxD**: This pin transmits the data of the CO2 measurements. This pin must be connected to RxD on the other side that the board can receive the data values. You can find this pin commonly in the UART sensor with the Serial Sensor setup.

  - **RxD**: This pin receives the data from the board. This pin must be connected to TxD on the other side that the board can send data input or request to start to measure. You can find this pin commonly in the UART sensor with the Serial Sensor setup.

## Assembly
***
I will be updated once I have the equipment. 

### Wiring
***
For wiring, we will be connecting to the MO Feather board from Adafruit. If you use a different board, please take look at the Arduino UART Interface to K30 Sensor in the [reference section](#Reference).

<img src = "https://cdn-shop.adafruit.com/970x728/3178-07.jpg" alt = "M0 Feather Board with LoRa Radio"></a>

The image above is the MO Feather board from Adafruit. You can find more information about the MO board in the [reference sections](#Reference).

The above image is the layout of the MO feather board. The following list must be connected to the K30 sensor in order to power and use the K30 CO2 sensor. The wiring can be using jumper wires or other ways, but it must be connected to each other. 

- **MO** --> **Sensor**
- **USB** --> **G+**
- **GND** --> **G0**
- **D12** --> **TxD**
- **D11** --> **RxD**

**Note**: D12 and D11 are labeled as 12 and 11 in the image above. 

Once you wire them correctly, you will get the following lights on the K30 sensor. 

![K30 Lighting up ](https://media.giphy.com/media/QWdXIj3UFaL3wPQrzP/giphy.gif)

### Loom Coding with Arduino
***
We use Arduino IDE and OPEnS individually developed language, Loom, for programming other sensors. Before we go in-depth the code for the K30 CO2 sensor, we need to install Arduino and Loom. 

1. Install Arduino IDE in our Loom team [GitHub Wiki Page](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup#install-the-arduino-ide)
2. Install Loom in our Loom team [GitHub Wiki Page](https://github.com/OPEnSLab-OSU/Loom/wiki/Loom-Installation)
  
Once those steps are done, then we are able to move on to the next step. 

<a href="https://ibb.co/gWdcs97"><img src="https://i.ibb.co/xgYrVLs/K30.png" alt="K30" border="0"></a>

As you see the image above, you find the example code from there, by going to files, Examples, Loom, Sensors, and K30 or copy the codes below. The first code will be the K30.ino and the second code is the config.h file for the K30.ino file. These two files must be in the same folder that the name must be K30.

```
// K30.ino file
#include <Loom.h>

#include "wiring_private.h"

//Include Configuration
const char* json_config =
#include "config.h"
;

// Set enabled modules
LoomFactory<
  Enable::Internet::Disabled,                                   
  Enable::Sensors::Enabled,                                     
  Enable::Radios::Enabled,                                      
  Enable::Actuators::Disabled,                                  
  Enable::Max::Disabled                                         
> ModuleFactory{};

LoomManager Loom{ &ModuleFactory };

// Create Serial SERCOM for K30 Sensor: RX pin 12, TX pin 11
Uart Serial2 = Uart(&sercom1, 12, 11, SERCOM_RX_PAD_3, UART_TX_PAD_0);


void setup() {
  
  Serial2.begin(9600);
  
  Loom.begin_serial(true);
  Loom.parse_config(json_config);
  Loom.print_config();

  //Assign pins 10 & 11 SERCOM functionality
  pinPeripheral(11, PIO_SERCOM);
  pinPeripheral(12, PIO_SERCOM);
  
  Loom.K30().set_serial(&Serial2);

  LPrintln("\n ** Setup Complete ** ");
}

void loop() {  
  
  Loom.measure(); // Sample attached sensors
  Loom.package(); // Format data for display and SD
  Loom.display_data(); // display printed JSON formatted data on serial monitor
  Loom.pause();
}

void SERCOM1_Handler()
{
  Serial2.IrqHandler();
}

```
```
//config.h
"{\
  'general':{'name':'Device', 'instance':1,'interval':5000},\
  'components':[\
    {'name':'K30','params':'default'}\
  ]\
}"
```
<a href="https://ibb.co/5c0gzMt"><img src="https://i.ibb.co/NYvdkVQ/K30.png" alt="K30" border="0"></a>

Once you have the code in the Arduino IDE, then connect the Micro USB cable to the board and the computer. Then go to tool and Port to make sure that you connected to the right MO board. 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/GcgNxrk/K30.png" alt="K30" border="0"></a>
<a href="https://ibb.co/31GM8v3"><img src="https://i.ibb.co/v1gQrhF/K30.png" alt="K30" border="0"></a>

After the board is connected to the right port, then click upload and wait until it deploys the code into the program. 
Once you get a message from the IDE like **CPU Reset** in red, it is complete without any error.  

<a href="https://imgbb.com/"><img src="https://i.ibb.co/VJ1x6pv/K30.png" alt="K30" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/WcLJvRg/K30.png" alt="K30" border="0" witdh = 100 height = 100></a>

Then go to the Serial Monitor. There are two ways to go into the Serial Monitor by going to Tools, Serial Monitor, or click the top right corner where there is a magnifying glass shape. 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Pwy9SKP/K30.png" alt="K30" border="0"></a>
<a href="https://imgbb.com/"><img src="https://i.ibb.co/zhqNp7k/K30.png" alt="K30" border="0"></a>

If you get this box with measurements without any error message, then you have done it successfully!  

If there is an error, please send an issue request in the [Loom Team GitHub Issue Page](https://github.com/OPEnSLab-OSU/Loom/issues/new/choose).

**Note**: There is a 6 minute warm-up time in order to get accurate measurements. 

### Without Loom Coding with Arduino
***
Most of the information will be based on the Arduino UART Interface to K30 Sensor in the [reference](#Reference) section.




## Which Project Use This Sensor
***
- **eGreenHouse** for the sensor package 
  - Check out their [GitHub wiki page](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eGreenhouse)

## Reference
***
- [Purchase and Information for the K30 Sensor](https://www.co2meter.com/collections/0-1-co2/products/k-30-co2-sensor-module)
- [Datasheet](http://co2meters.com/Documentation/Datasheets/DS_SE_0118_CM_0024_Revised9%20(1).pdf)
- [Arduino UART Interface to K30 Sensor](http://co2meters.com/Documentation/Other/AN_SE_0018_AN_126_Revised8.pdf)
- [Adafruit MO board information](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/)
