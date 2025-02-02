## Layout

![image](https://github.com/user-attachments/assets/4e317717-f2de-4c5a-b2a8-506ab168a3fe)


## References

- [ESP32-WROOM-32 Pinout](https://lastminuteengineers.com/esp32-wroom-32-pinout-reference/)


## Simple Code Example

```C
#include <Arduino.h>
#include <IRremote.h>

#define IR_RECEIVE_PIN 36

IRrecv IRReceiver(R_RECEIVE_PIN);
decode_results results;

void setup()
{
   Serial.begin(9600);
   receiver.enableIRIn();


}

void loop() {
   if(receiver.decode(&results)) {
      Serial.println(results.value, HEX);
      receiver.resume();
   }

}

```