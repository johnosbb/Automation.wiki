# GT-U7-GPS Module

This is a compact GPS module made by open-smart and utilises the GT-U7 GPS receiver. The module also includes a USB serial interface which can be accessed via a micro USB connector or directly via its 0.1” pitch serial TTL header (supplied header pins requires soldering). Out of the box the module will automatically output GPS data in the standard NMEA format making it compatible with many types of hardware and software with no configuration required. The module is also supplied with a detachable antenna which connects to the module via a U.FL pigtail cable allowing the antenna to be located in the optimal position.

## Specification

- Product code: HCMODU0172
- Operating frequency: L1 (1575.42 +/- 10MHz)
- Operating voltage: 3.3 - 5.2V
- Operating current: normal mode is 50mA, power-saving mode is 30mA
- Communication interface: TTL serial port, micro USB interface (can be connected to a computer to debug)
- Serial port baud rate: 9600bps
- Communication format: 8N1
- Interface logic voltage: 3.3V or 5V
- External antenna interface: IPX.
- Module dimensions: 27.5 x 26.5 x 4mm
- Antenna dimensions: 15.3 x 15.3 x 6.8mm

__Note__:  It can take up to 15 minutes for a factory fresh GPS unit to obtain a cold start fix.


To debug issues you can use the following code:

```
#include <SoftwareSerial.h>

SoftwareSerial mySerial(10, 11); //(RX, TX) check correct pin assignments.

void setup() {
  mySerial.begin(9600);
  Serial.begin(9600);
  Serial.println("GPS start");
}

void loop() {
  while (mySerial.available()) {
    Serial.write(mySerial.read());
  }
}
```

## References

- [](https://forum.hobbycomponents.com/viewtopic.php?t=2980)