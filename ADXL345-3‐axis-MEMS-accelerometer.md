# ADXL345 3-axis MEMS accelerometer

## Introduction

The [ADXL345](https://www.sparkfun.com/products/9836) is a small, thin, low power, 3-axis MEMS accelerometer with high resolution (13-bit) measurement at up to +/-16 g. Digital output data is formatted as 16-bit two's complement and is accessible through either an SPI (3- or 4-wire) or I2C digital interface.

The single and double tap sensing detects when a single, or two simultaneous, acceleration events occur. Activity and inactivity sensing detect the presence or lack of motion. Free-fall sensing compares the acceleration on all axes with the threshold value to know if the device is falling. All thresholds levels that trigger the activity, free-fall, and single tap/double tap events are user-set levels. These functions can also be mapped to one of two interrupt output pins. An integrated, patent pending 32-level first in, first out (FIFO) buffer can be used to store data to minimize host processor intervention.

<img width="560" height="408" alt="image" src="https://github.com/user-attachments/assets/5dc19fd6-77f3-452a-a195-5d34ec01caf8" />

| Mnemonic          | Description                                                                                 |
|-------------------|---------------------------------------------------------------------------------------------|
| GND               | This pin must be connected to ground                                                        |
| VCC               | Supply Voltage                                                                              |
| CS                | Chip Select                                                                                 |
| INT1              | Interrupt 1 Output                                                                          |
| INT2              | Interrupt 2 Output                                                                          |
| SDO               | Serial Data Output (SPI 4-Wire) / I2C Address Select                                        |
| SDA / SDI / SDIO  | Serial Data I2C / Serial Data Input (SPI 4-Wire) / Serial Data Input and Output (SPI 3-Wire) |
| SCL / SCLK        | Serial Communications Clock                                                                  |


## Connecting 3 Wire SPI

In SPI mode, the CS pin is controlled by the bus master. For SPI, either 3- or 4- wire configuration is possible.

__Note:__ When using 3-wire SPI, it is recommended that the SDO pin be pulled up to VDD I/O or pulled down to GND via a 10 kΩ resistor. Please refer to page 15 of the [ADXL345 Datasheet](https://www.sparkfun.com/datasheets/Sensors/Accelerometer/ADXL345.pdf) for additional information.

The following is a table describing which pins on the Arduino should be connected to the pins on the accelerometer for SPI 4-wire communication.

| Arduino Pin | ADXL345 Pin |
|-------------|--------------|
| GND         | GND          |
| 3V3         | VCC          |
| 10          | CS           |
| 12          | SDO          |
| 11          | SDA          |
| 13          | SCL          |


## Features

- Supply Voltage: 2.0 - 3.6 VDC
- Ultra Low Power: As low as 23 uA in measurement mode, 0.1uA in standby mode at 2.5V
- SPI or I2C Communication
- Single Tap / Double Tap Detection
- Activity / Inactivity Sensing
- Free-Fall Detection


## References

- [Sparkfun Reference for Hookup](https://learn.sparkfun.com/tutorials/adxl345-hookup-guide/all#:~:text=The%20ADXL345%20is%20a%20small,I2C%20digital%20interface.)