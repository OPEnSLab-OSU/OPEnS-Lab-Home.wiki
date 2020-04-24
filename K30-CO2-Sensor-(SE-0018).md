## Table of Contents
- [Overview](#Overview)
- [Pinouts](#Pinouts)
- [Assembly](#Assembly)
  - [Wiring](#Wiring)
  - [Loom Coding with Arduino](#Loom-Coding-with-Arduino)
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

<img src = "https://cdn-learn.adafruit.com/assets/assets/000/028/781/large1024/adafruit_products_pinouts.jpg?1448649424" alt = "Layout of MO board"></a>

The above image is the layout of the MO feather board. The following list must be connected to the K30 sensor in order to power and use the K30 CO2 sensor. The wiring can be using jumper wires or other ways, but it must be connected to each other. 

- **MO** --> **Sensor**
- **USB** --> **G+**
- **GND** --> **G0**
- **D12** --> **TxD**
- **D11** --> **RxD**

Note: D12 and D11 are labeled as 12 and 11 in the image above. 

### Loom Coding with Arduino
***



## Which Project Use This Sensor
***
- **eGreenHouse** for the sensor package 
  - Check out their [GitHub wiki page](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/eGreenhouse)

## Reference
***
- [Purchase/Information site](https://www.co2meter.com/collections/0-1-co2/products/k-30-co2-sensor-module)
- [Datasheet](http://co2meters.com/Documentation/Datasheets/DS_SE_0118_CM_0024_Revised9%20(1).pdf)
- [Arduino UART Interface to K30 Sensor](http://co2meters.com/Documentation/Other/AN_SE_0018_AN_126_Revised8.pdf)
- [Adafruit MO board information](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/)
