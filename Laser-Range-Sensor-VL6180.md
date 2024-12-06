# Laser Range Sensor VL6180 

![image](https://github.com/user-attachments/assets/51ffac67-1095-477b-b7ac-fd1bb53ca3bc)


- The sensor has I2C Comms Only.

With this very small TOF10120 Time-of-Flight sensor you can easily measure a distance using the reflection of light.

## Specifications:

- Voltage (power supply and signal): 3.3-5V DC
- Detection distance: 100-1800mm
- Wavelength: 940nm
- 2 Mounting holes of 2mm
- Dimensions: See images

## Pinout:

![image](https://github.com/user-attachments/assets/05757d6c-0ca4-451e-b2a1-d8cc163d3981)


- 1 VIN: 3.3-5V DC 
- 2 GND: Ground
- 3 SDA: I2C data signal
- 4 SCL: I2C clock signal
- 3 INT: TTL ouput
- 4 SHUT: TTL input
## Details

I2C address: 0x52


## Sample Code

```c
/* This example shows how to use continuous mode to take
range measurements with the VL6180X.
The range readings are in units of mm. */

#include <Wire.h>
#include <SPI.h>
#include <Adafruit_GFX.h>
#include "Adafruit_VL6180X.h"

Adafruit_VL6180X vl = Adafruit_VL6180X();





void setup()
{
  Serial.begin(9600);
    

  delay(1000);
  
  Serial.println("Adafruit VL6180x test!");
  if (! vl.begin()) {
    Serial.println("Failed to find sensor");
    while (1);
  }
  Serial.println("Sensor found!");


}

void loop()
{
  float lux = vl.readLux(VL6180X_ALS_GAIN_5);

  Serial.print("Lux: "); Serial.println(lux);
  
  uint8_t range = vl.readRange();
  uint8_t status = vl.readRangeStatus();

  if (status == VL6180X_ERROR_NONE) {
    Serial.print("Range: "); Serial.println(range);

    Serial.println();
  } else {
    Serial.println("Error obtaining Range: "); 
    return;
  }

  // Some error occurred, print it out!
  
  if  ((status >= VL6180X_ERROR_SYSERR_1) && (status <= VL6180X_ERROR_SYSERR_5)) {
    Serial.println("System error");
  }
  else if (status == VL6180X_ERROR_ECEFAIL) {
    Serial.println("ECE failure");
  }
  else if (status == VL6180X_ERROR_NOCONVERGE) {
    Serial.println("No convergence");
  }
  else if (status == VL6180X_ERROR_RANGEIGNORE) {
    Serial.println("Ignoring range");
  }
  else if (status == VL6180X_ERROR_SNR) {
    Serial.println("Signal/Noise error");
  }
  else if (status == VL6180X_ERROR_RAWUFLOW) {
    Serial.println("Raw reading underflow");
  }
  else if (status == VL6180X_ERROR_RAWOFLOW) {
    Serial.println("Raw reading overflow");
  }
  else if (status == VL6180X_ERROR_RANGEUFLOW) {
    Serial.println("Range reading underflow");
  }
  else if (status == VL6180X_ERROR_RANGEOFLOW) {
    Serial.println("Range reading overflow");
  }
  delay(1000);
}

```
## References

- [Tutorial](https://www.google.com/search?q=laser+ranging+module+arduino&oq=laser+ranging+module+arduino&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIICAEQABgWGB4yCAgCEAAYFhgeMggIAxAAGBYYHjINCAQQABiGAxiABBiKBTINCAUQABiGAxiABBiKBTIKCAYQABiABBiiBDIKCAcQABiABBiiBDIKCAgQABiABBiiBNIBCTg1OTBqMGoxNagCCLACAQ&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:cd8cd30e,vid:NUnLAhKcpl0,st:0)
- [Datas Sheet](https://drive.google.com/file/d/1tz-mXE5Fwqk9G2UCymHUswNpr3IA8So9/view)
- [Example](https://surtrtech.com/2019/03/18/easy-use-of-tof-10120-laser-rangefinder-to-measure-distance-with-arduino-lcd/)
- [Library](https://github.com/maet3608/tof10120_arduino_lib)


