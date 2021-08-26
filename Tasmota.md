Decouple the default behaviour of the switch from switching its power output.

SwitchMode 15

Decouple Switch<x> from its power output and it will instead send MQTT messages in the following format:
* MQT: tele/tasmota/SENSOR = {"Time":"2021-01-01T00:00:00","Switch1":"OFF"}
* MQT: tele/tasmota/SENSOR = {"Time":"2021-01-01T00:00:01","Switch1":"ON"}

