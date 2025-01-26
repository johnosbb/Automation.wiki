# Robot Smart Car Kits

## Arduino Interfacing

![image](https://github.com/user-attachments/assets/75035221-ecad-4a2e-8ab2-605d98e1b420)


## Layout and Wiring

![image](https://github.com/user-attachments/assets/bbe6bae8-5c6a-412a-a45d-bbdbf8988ae8)

## PWM Guide

- [ESP32 Tutorial](https://lastminuteengineers.com/esp32-pwm-tutorial/)
- [Motor Control Pulse Width Modulator (MCPWM)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/mcpwm.html)
- [ESP32 with DC Motor and L298N Motor Driver – Control Speed and Direction](https://randomnerdtutorials.com/esp32-dc-motor-l298n-motor-driver-control-speed-direction/)
## Encoder References

- [How to use encoders (Optical, Hall Effect, Quadrature)](https://www.youtube.com/watch?v=dMBrR4gDi3s)
- [Control DC Motor With Encoder Optical Sensor Module FC-03](instructables.com/Control-DC-Motor-With-Encoder-Optical-Sensor-Modul/)
- [Control DC Motor With Encoder Optical Sensor Module FC-03](https://www.youtube.com/watch?v=eJsbutB53mM)

## Reference

- [How To Assemble 4WD Robot Smart Car Chassis Kits](https://www.youtube.com/watch?v=7ADyJrIgcpE)
- [Assemble a 4WD Robot Smart Car Chassis Kit](https://www.youtube.com/watch?v=dJszq4B5T5M)
- [Robot Car Starter Kit Lesson 1: Install UNO R3 Board and Motors on Chassis](https://www.youtube.com/watch?v=9ETsbyjzD98)
- [How to use the L298N Motor Driver with Arduino](https://www.youtube.com/watch?v=E2sTbpFsvXI)
- [How to control a DC motor with L298N driver and Arduino Uno](https://www.youtube.com/watch?v=Ey4xoG970Go)



## Parts
- [Dual Shaft Geared Motor Gearmotor DC 3-12V](https://www.aliexpress.com/item/1005006548341943.html?spm=a2g0o.productlist.main.25.38a874bdPRKKJ5&algo_pvid=4be60997-2dff-430b-abf2-38341b36ac2f&algo_exp_id=4be60997-2dff-430b-abf2-38341b36ac2f-12&pdp_npi=4%40dis%21EUR%212.21%212.21%21%21%2116.37%2116.37%21%402141115b17364542887566674e54ea%2112000037711110370%21sea%21IE%21179699615%21X&curPageLogUid=TSjdwPhOUcq7&utparam-url=scene%3Asearch%7Cquery_from%3A)
- [L298N Stepper Motor Driver Controller Board Dual H Bridge Module](https://www.aliexpress.com/item/1005006481952956.html?spm=a2g0o.productlist.main.1.46612000KHEaeh&algo_pvid=fb226d01-0219-4a37-bd78-6674bd27a831&algo_exp_id=fb226d01-0219-4a37-bd78-6674bd27a831-0&pdp_npi=4%40dis%21EUR%214.87%212.43%21%21%2136.06%2118.03%21%40212a6e2917364544141257208e88a2%2112000037366938627%21sea%21IE%21179699615%21X&curPageLogUid=D8eAODBxioJ9&utparam-url=scene%3Asearch%7Cquery_from%3A)
- [Speed Encoder 20 Lattice TT Motor Wheel ](https://www.aliexpress.com/item/1005005075006024.html?spm=a2g0o.productlist.main.101.26796c29AL2xoz&algo_pvid=e36803bc-fed3-43f6-985c-2fb93b4d537d&algo_exp_id=e36803bc-fed3-43f6-985c-2fb93b4d537d-50&pdp_npi=4%40dis%21EUR%210.36%210.25%21%21%210.36%210.25%21%40210156fc17364553530686163edf90%2112000031537798614%21sea%21IE%21179699615%21X&curPageLogUid=rCUXNnvhaLBm&utparam-url=scene%3Asearch%7Cquery_from%3A)
- [HC-020K Double Speed Measuring Sensor Module with Photoelectric Encoders Kit](https://www.aliexpress.com/item/1005006864062701.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.11.1255NFVKNFVKrS&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40196.366991.0&scm_id=1007.40196.366991.0&scm-url=1007.40196.366991.0&pvid=3be1505f-af49-425c-9a8a-b20e350e4859&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.40196.366991.0,pvid:3be1505f-af49-425c-9a8a-b20e350e4859,tpp_buckets:668%232846%238108%231977&pdp_npi=4%40dis%21EUR%215.16%211.70%21%21%2138.17%2112.57%21%40210384b917364553941624482e54a8%2112000038553753847%21rec%21IE%21179699615%21X&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A)


## Using an ESP32 to control a Smart Car

- We will have four motors. Each motor will require three pins. Two to control direction and one to control the speed.

## Forward Turn Right

- Left Front Motor: Forward at normal speed.
- Left Rear Motor: Forward at normal speed.
- Right Front Motor: Forward at reduced speed.
- Right Rear Motor: Forward at reduced speed.

## Forward Turn Left

- Left Front Motor: Forward at reduced speed.
- Left Rear Motor: Forward at reduced speed.
- Right Front Motor: Forward at normal speed.
- Right Rear Motor: Forward at normal speed.

## Rotate Right (The car rotates in place clockwise.)

- Left Front Motor: Forward at normal speed.
- Left Rear Motor: Forward at normal speed.
- Right Front Motor: Reverse at normal speed.
- Right Rear Motor: Reverse at normal speed.

## Rotate Left (The car rotates in place counterclockwise.)

- Left Front Motor: Reverse at normal speed.
- Left Rear Motor: Reverse at normal speed.
- Right Front Motor: Forward at normal speed.
- Right Rear Motor: Forward at normal speed.
