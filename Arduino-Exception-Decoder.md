# Arduino Exception Decoder

## Done
* Order ESP32 based device
* Create a random phrase generator in Node Red
* Investigate Dopler sensor stability with the new board
* Investigate us of an LC bridge and faraday cage to stabilise Dopler sensor - Does not address any of the reliability issues
* Fit AM based PIR to front door
* Capture image from the camera on the activation of a sensor - Done
  * Based on Raspian with Camera attached - Done
  * Nodejs based REST server acts as an interface - Done
  * On receipt of REST command, camera captures a still and places the image in a capture folder - Done
  * Node-Red retrieves the module - In progress
* Investigate False Triggering on Front Sensor - Resolved
* Isolate Dopler sensor through a long run of wire - makes no difference, device is sensitive to ESP transmission.
* Investigate node upload to MongoDB
* Investigate RTSP based capture
* Backup PI
* Investigate using existing wiring for sensor in kitchen, utility.
* Get weather-proof case and install near the outdoor socket

## To DO
* Create a board for managing BB equipment power savings
* Investigate serial 433MHz modules [Manual](https://hobbycomponents.com/downloads/smartrfy/SmartRFy_USB_Module_Manual.pdf) - started
* Investigate Dopler sensor over 433KHz
* Replace faulty wemos at HB
* Install additional sensor for internal lighting







[Arduino Exception Decoder](https://github.com/janLo/EspArduinoExceptionDecoder)
