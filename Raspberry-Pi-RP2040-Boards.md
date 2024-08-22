# Raspberry Pi RP2040 Boards


__Note__: When you initialll plug in the Pico board there may be no serial Port available in device manager or in the dropdown menu of the Arduino IDE. The RP2040 does not actually use a serial port to upload, so it is not unusual if it does not appear. You will see a serial port appear after uploading your first sketch.

## Dependencies

- In the Ardiouno IDE- select  preferences->settings->additional board manager URLs
- Add the following ```https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json```

![image](https://github.com/user-attachments/assets/f85c83e6-87f6-4c3a-85f4-a26cefd3ba40)

- In the Boards Manager, search for RP2040. Scroll down to the Raspberry Pi Pico/RP2040 by Earle F Philhower, III entry. Click Install to install it.
- Under boards select "Raspberry Pi Pico"

![image](https://github.com/user-attachments/assets/8c84bc5e-99d6-4001-999f-4d6b6eedffe3)

The serial port option will appear after you download your first sketch to the board:

![image](https://github.com/user-attachments/assets/151f6e36-86be-4934-83ef-06e9eabb7e62)
