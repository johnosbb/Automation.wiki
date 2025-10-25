## Introduction

WAVE ROVER Flexible And Expandable 4WD Mobile Robot Chassis, Full Metal Body, Multiple Hosts Support, With Onboard ESP32 Module

<img width="418" height="301" alt="image" src="https://github.com/user-attachments/assets/10267415-bebc-4c38-baa3-bd0f523c3535" />


## Basic Use

The basic use instructions can be found [here](https://www.waveshare.com/wiki/WAVE_ROVER#WAVE_ROVER_Basic_Use)


## General Driver Board

- Based on the ESP32-WROOM-32 module, supports wireless communication such as WIFI, Bluetooth and ESP-NOW
- Onboard motor control interfaces for 2x DC motor with encoder or 4x DC motor (2 groups) without encoder
- Onboard serial bus servos control interfaces for controlling up to 253 ST3215 serial bus servos and obtaining servos feedback
- Onboard 9-axis IMU to obtain attitude and heading information at any time
- Supports 7~13V power input, and can be powered directly by 2S or 3S lithium battery module
- Automatic download circuit for easy uploading programs
- Support for input voltage/current monitoring
- Onboard TF card slot
- Onboard Laser Lidar interface and integrated UART to USB function
- I2C interface for connecting peripherals such as OLED, IMU, and other I2C devices
- Adaptive Multi-functional extended header for additional functions, such as controlling servos or relays
- Onboard 40PIN GPIO header for connecting and powering the host computer (Raspberry Pi/Jetson Nano, etc), communicating via serial port or I2C
- Provides open-source demos and detailed tutorials for beginners, easy to get started

<img width="808" height="634" alt="image" src="https://github.com/user-attachments/assets/7556d645-be83-4ce8-9096-f28eabc0bfd1" />

[Schematic for Driver Board](https://files.waveshare.com/upload/3/37/General_Driver_for_Robots.pdf)

<img width="1248" height="1172" alt="image" src="https://github.com/user-attachments/assets/984d61a6-a011-4936-895e-630faa6ec6fe" />


## ESP wroom 32eu Pinout

<img width="1441" height="762" alt="image" src="https://github.com/user-attachments/assets/9cb3e843-05c6-4283-8e6d-10203108e0f8" />

## Restoring the Factory Image

<img width="2546" height="674" alt="image" src="https://github.com/user-attachments/assets/cce035e4-8a8e-4e35-95bf-d5a5f4aee8d9" />

## Uploading a New Image

<img width="434" height="406" alt="image" src="https://github.com/user-attachments/assets/fb77422e-956b-41dc-933c-857caeed47b7" />

- Press and hold the button titled "Boot" (shown as 6 in the diagram above) while applying power.
- The board should enter download mode.

## Configuration

### Web API ipaddress: 192.168.1.40

## References
- [Waveshare Rover Wiki](https://www.waveshare.com/wiki/WAVE_ROVER)
- [WaveShare Website](https://www.waveshare.com/wave-rover.htm)
- [General Driver Board For Robots](https://www.waveshare.com/General-Driver-for-Robots.htm)
- [General Driver Board for Robots Wiki](https://www.waveshare.com/wiki/General_Driver_for_Robots)
- [Wave Rover Serial](https://github.com/msanterre/wave_rover_serial)


