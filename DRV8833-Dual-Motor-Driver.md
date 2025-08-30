#  DRV8833 Dual Motor Driver 1A 



## DRV8833 Motor Driver

At the heart of the module is an integrated H-Bridge driver IC from Texas Instruments that is optimized for motor driving applications – The DRV8833.

drv8833 module hardware overview
The DRV8833 features two NMOS H-bridge drivers, enabling it to control two DC brush motors, a bipolar stepper motor, solenoids, and other inductive loads.

It operates in a voltage range from 2.7 V to 10.8 V, and can continuously supply up to 1.2 A per channel. Additionally, it can tolerate peak currents up to 2 A per channel for a few seconds.

The DRV8833 also contains a number of protection features, such as under-voltage lockout, over-current, and over-temperature protection, offering a high level of reliability. Each of these events will disable the H-Bridge MOSFETs. After a fault condition has been removed, the device will resume its operation.

<img width="426" height="268" alt="image" src="https://github.com/user-attachments/assets/172ca9e8-1d30-4b31-92cc-531b6dbbc934" />



__Sparcfun version__

It also includes a low-power sleep mode, which lets you save power, especially when the motors are not in use.

## Connections 

### Motor

Motor A should be connected to OUT1 and OUT2, while Motor B should be connected to OUT3, and OUT4. You can connect any brushed DC motor ranging from 2.7 V to 10.8 V to these pins.

### Control Input Pins

Each motor has two control inputs; IN1 and IN2 are the control inputs for Motor A, while IN3 and IN4 are for Motor B. These control inputs allow you to control both the speed and spinning direction of the motor.

## Direction Control 

The spinning direction of the motor can be controlled by applying logic HIGH (5V) or logic LOW (Ground) to these inputs.The truth table below shows how the inputs affect the driver outputs.


<img width="811" height="199" alt="image" src="https://github.com/user-attachments/assets/466440ba-af88-4b8a-bf8d-599db63dc5a7" />

### Speed Control

If you want to control speed, you can use Pulse Width Modulation (PWM) on the pin that’s usually high. If speed control isn’t needed, just set them to either HIGH or LOW.

This Module has 16 pins:

```
VM: Motor voltage
GND: Ground – three ground connected to each other
AO1: Positive end for motor A
AO2: Negative end for motor A
BO1: Positive end for motor B
BO2: Negative end for motor B
AIN1: Control signal for motor A
AIN2: Control signal for motor A
BIN1: Control signal for motor B
BIN2: Control signal for motor B
STBY: To active Standby mode, it should be HIGH
NC: Not used
```


## References

- [DRV8833 Tutorial](https://electropeak.com/learn/interfacing-drv8833-dual-motor-driver-module-with-arduino/?srsltid=AfmBOorIDL-MR9hFs7B0aEM6XPwyeIgc9Ey8eWhaEksl5SLFefcD7R5a)
- [Tutorial on wiring and use](https://lastminuteengineers.com/drv8833-arduino-tutorial/)
- [Sparcfun version](https://www.instructables.com/Using-the-Sparkfun-Motor-Driver-1A-Dual-TB6612FNG-/)