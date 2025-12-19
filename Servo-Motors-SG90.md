# SG90 Motor

<img width="784" height="403" alt="image" src="https://github.com/user-attachments/assets/d0c6f415-2480-4d67-a58c-f9dcbe2ff6df" />


Servo motors generally have three pins/wires, this includes the VCC, GND, and the Signal pin. The Signal pin is the one used to feed the control signal from the microcontroller to the servo, to get the servo rotate to a particular angle.


![image](https://github.com/user-attachments/assets/c35d0638-aacc-4cfb-a584-e4b9a51b735e)

## Operation and Wiring

- Power & Ground: The red wire is usually +5V, and the brown/black wire is ground. 
- Signal: The yellow/orange wire receives a pulse every 20ms.
- Position Control: The duration (width) of the pulse determines the angle (e.g., 1.5ms is often center, shorter for counter-clockwise, longer for clockwise). 

### Wiring

- VCC(Red wire) - 5V
- SIG(yellow/orange) - D8
- GND(Black/Brown) - GND

 Servo directions are sent from the microcontroller to the servo motor as PWM pulses.

<img width="783" height="540" alt="image" src="https://github.com/user-attachments/assets/2d2eed7e-40c5-4eec-b398-401dfbf71f15" />


## Example Code

```c
#include <Servo.h>

Servo servo;
int angle = 10;

void setup() {
  servo.attach(8); // Use servo.attach(pin, min, max, channel); to explicitly set the PWM channel. min & max – Pulse width range in microseconds (default: 1000 to 2000).
  servo.write(angle);
}


void loop() 
{ 
 // scan from 0 to 180 degrees
  for(angle = 10; angle < 180; angle++)  
  {                                  
    servo.write(angle);               
    delay(15);                   
  } 
  // now scan back from 180 to 0 degrees
  for(angle = 180; angle > 10; angle--)    
  {                                
    servo.write(angle);           
    delay(15);       
  } 
}

```