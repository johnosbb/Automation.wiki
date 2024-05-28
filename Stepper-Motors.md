# ULN2003 Stepper Driver Board Pinout

![image](https://github.com/johnosbb/Automation/assets/12407183/d6d04b41-2e33-478f-9a02-8076308ab62c)

- IN1 – IN4 are motor control input pins. Connect them to the Arduino’s digital output pins.
- GND is the ground pin.
- VCC pin powers the motor. Because the motor consumes a significant amount of power, it is preferable to use an external 5V power supply rather than from the Arduino.

![image](https://github.com/johnosbb/Automation/assets/12407183/56576c26-d87f-4d71-9f00-516779946f8e)

![image](https://github.com/johnosbb/Automation/assets/12407183/eb7fae15-051f-4f06-9115-17f9ca740bf2)


```c

//Includes the Arduino Stepper Library
#include <Stepper.h>

// Defines the number of steps per rotation
const int stepsPerRevolution = 2038;

// Creates an instance of stepper class
// Pins entered in sequence IN1-IN3-IN2-IN4 for proper step sequence
Stepper myStepper = Stepper(stepsPerRevolution, 8, 10, 9, 11);

void setup() {
    // Nothing to do (Stepper Library sets pins as outputs)
}

void loop() {
	// Rotate CW slowly at 5 RPM
	myStepper.setSpeed(5);
	myStepper.step(stepsPerRevolution);
	delay(1000);
	
	// Rotate CCW quickly at 10 RPM
	myStepper.setSpeed(10);
	myStepper.step(-stepsPerRevolution);
	delay(1000);
}


```


__Note__: step() is a blocking function. This means that the Arduino will wait until the motor stops running before proceeding to the next line in your sketch. For example, on a 100-step motor, if you set the speed to 1 RPM and call step(100), this function will take a full minute to finish.


## Interfacing with the NodeMCU

![image](https://github.com/johnosbb/Automation/assets/12407183/50728fa1-00c0-440e-927b-c881a9b01474)



## References and Sources

- [Control 28BYJ-48 Stepper Motor with ULN2003 Driver & Arduino](https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/?utm_content=cmp-true)
- [Wire Stepper Motor to the ESP8266 Node MCU Board](https://randomnerdtutorials.com/esp8266-nodemcu-stepper-motor-28byj-48-uln2003/)