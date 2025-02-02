# IR Receivers

## References

- [IRRemote Library](https://docs.arduino.cc/libraries/irremote/)
- [IRremote Tutorial](https://www.youtube.com/watch?v=6JDmT31zSJk)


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