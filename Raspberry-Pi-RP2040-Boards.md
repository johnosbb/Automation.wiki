# Raspberry Pi RP2040 Boards


__Note__: When you initialll plug in the Pico board there may be no serial Port available in device manager or in the dropdown menu of the Arduino IDE. The RP2040 does not actually use a serial port to upload, so it is not unusual if it does not appear. You will see a serial port appear after uploading your first sketch.

## Specifications

The RP2040 is a dual-core ARM Cortex-M0+ microcontroller, and while it offers plenty of features like multiple I/O options, PWM, and support for SPI, I2C, and UART, it does not include Wi-Fi or Bluetooth connectivity.

### Analog to Digital Conversion

The ADC (Analog-to-Digital Converter) ports on RP2040-based boards, such as the Raspberry Pi Pico, have an input voltage range of 0V to 3.3V. This means that the ADC can measure voltages from 0 volts (corresponding to a digital value of 0) up to 3.3 volts (corresponding to the maximum digital value, which is 4095 for the 12-bit ADC).

## Layout

Purple Edition

![image](https://github.com/user-attachments/assets/bd38ee70-75ac-4f3c-91ad-e6ac306e23a6)

![image](https://github.com/user-attachments/assets/822aa331-6678-4444-bfc3-36c59022cce6)

![image](https://github.com/user-attachments/assets/9cbc523a-10ec-4af4-9b49-b59a6140d5a2)

Offical RP2040

![image](https://github.com/user-attachments/assets/4c7d7c0f-4367-486c-9b3b-e547d166a00a)



## Dependencies

- In the Ardiouno IDE- select  preferences->settings->additional board manager URLs
- Add the following ```https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json```

![image](https://github.com/user-attachments/assets/f85c83e6-87f6-4c3a-85f4-a26cefd3ba40)

__Note__: For Tensorflow Lite projects one should use the mbed version:

![image](https://github.com/user-attachments/assets/bba44e18-2936-4ded-8b18-8a6637970439)





- In the Boards Manager, search for RP2040. Scroll down to the Raspberry Pi Pico/RP2040 by Earle F Philhower, III entry. Click Install to install it.
- Under boards select "Raspberry Pi Pico"

![image](https://github.com/user-attachments/assets/8c84bc5e-99d6-4001-999f-4d6b6eedffe3)

__Note__: For Tensorflow Lite projects select the mbed version:

![image](https://github.com/user-attachments/assets/b21ab141-b7b0-4c51-8492-d478e65196e7)

Download your first sketch:

```C
/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://www.arduino.cc/en/Main/Products

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(1000);                      // wait for a second
}
```
The serial port option will appear after you download your first sketch to the board:

![image](https://github.com/user-attachments/assets/0ca10328-b504-4889-bcc7-41e502c409f8)

It will also be available in the Arduino IDE

![image](https://github.com/user-attachments/assets/151f6e36-86be-4934-83ef-06e9eabb7e62)


## Putting the Board in Boot Loader Mode

To get the board in bootloader mode hold down the BOOTSEL button while plugging the board into USB


## References

- [Data sheet for Pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pd)