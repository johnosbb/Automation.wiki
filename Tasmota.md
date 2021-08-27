## Before configuring
It appears that everytime you configure the module it reverts to a default behaviour overwriting your rules.

## SwitchModes

SwitchMode 15

Decouple Switch<x> from its power output and it will instead send MQTT messages in the following format:
* MQT: tele/tasmota/SENSOR = {"Time":"2021-01-01T00:00:00","Switch1":"OFF"}
* MQT: tele/tasmota/SENSOR = {"Time":"2021-01-01T00:00:01","Switch1":"ON"}

## Setting a static IP address

* IPAddress1 192.168.1.185
* IPAddress2 192.168.1.254
* IPAddress3 255.255.255.0
* IPAddress4 8.8.8.8

## Getting the device status

* status 0

## Get the state of the rules

* Backlog Rule1; Rule2; Rule3


