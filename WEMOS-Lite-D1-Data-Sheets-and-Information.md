https://wiki.wemos.cc/products:d1:d1_mini_lite
/***
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Pin</b></th>
    <th class="tg-yw4l"><b>Function</b></th>
    <th class="tg-yw4l"><b>ESP-8266 Pin</b></th>
    <th class="tg-yw4l"><b>aRest Reference</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">D4	IO	</td>
    <td class="tg-yw4l">10k Pull-up, BUILTIN_LED</td>
    <td class="tg-yw4l">GPIO2</td>
    <td class="tg-yw4l">{{ArduinoIPAddress}}/digital/2/1</td>

  </tr>
  <tr>
    <td class="tg-yw4l">D0	IO	</td>
    <td class="tg-yw4l">No pull-up resistor, but pull-down instead,Should be connected to RST to wake up</td>
    <td class="tg-yw4l">GPIO16</td>
    <td class="tg-yw4l">{{ArduinoIPAddress}}/digital/16/1</td>

  </tr>
 


</table>

Programming the Wemos with a FTDI Programmer (see [here](http://modtronix.com/pgm-ftdi-basic.html))
* 1 ----> GND
* 2 ----> CTS
* 3 ----> 5V/3.3V
* 4 ----> TXO
* 5 ----> RXI
* 6 ----> DTR 

***

A driver is available [here](https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/all).

***

## Programming Mode
* Power the module (3.3 Volts)
* Connect the RESET pin to the GND
* Connect the GPIO-0 pin to the GND
* Disconnect the Reset pin from the GND
* Disconnect the GPIO-0 pin from the GND
* Upload your sketch