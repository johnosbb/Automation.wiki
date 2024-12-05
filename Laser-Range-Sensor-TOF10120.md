# Laser Range Sensor TOF10120

![image](https://github.com/user-attachments/assets/51ffac67-1095-477b-b7ac-fd1bb53ca3bc)



- The sensor has a serial IO and I2C.

With this very small TOF10120 Time-of-Flight sensor you can easily measure a distance using the reflection of light.

## Specifications:

- Voltage (power supply and signal): 3.3-5V DC
- Detection distance: 100-1800mm
- Wavelength: 940nm
- 2 Mounting holes of 2mm
- Dimensions: See images

## Pinout:

- 1 GND: Ground
- 2 VDD: 3.3-5V DC
- 3 RXD: TTL input
- 4 TXD: TTL output
- 5 SDA: I2C data signal
- 6 SCL: I2C clock signal

## Details

I2C address: 0x52


## Sample Code

```c
/* This code is to use with ToF10120 and LCD i²c to measure distance in (mm) and shows it on the LCD screen
* Modified and adapted from a code found on a Chinese website
* Refer to www.SurtrTech.com for more details
*/

#include <Wire.h>
#include <LiquidCrystal_I2C.h>


#define I2C_ADDR 0x27 //I2C address, you should use the code to scan the address first (0x27) here
#define BACKLIGHT_PIN 3 // Declaring LCD Pins
#define En_pin 2
#define Rw_pin 1
#define Rs_pin 0
#define D4_pin 4
#define D5_pin 5
#define D6_pin 6
#define D7_pin 7

unsigned char ok_flag;
unsigned char fail_flag;

unsigned short lenth_val = 0;
unsigned char i2c_rx_buf[16];
unsigned char dirsend_flag=0;

LiquidCrystal_I2C lcd(I2C_ADDR,En_pin,Rw_pin,Rs_pin,D4_pin,D5_pin,D6_pin,D7_pin);

void setup() {
Wire.begin();
Serial.begin(9600,SERIAL_8N1);
printf_begin();
lcd.begin (16,2);
lcd.setBacklightPin(BACKLIGHT_PIN,POSITIVE);
lcd.setBacklight(HIGH); //Lighting backlight
lcd.home ();

}

void loop() {


int x=ReadDistance();
Serial.println(x);
lcd.clear();
lcd.print(x);
lcd.setCursor(0,5);
lcd.print("mm");
delay(500);

}

int serial_putc( char c, struct __file * )
{
Serial.write( c );
return c;
}

void printf_begin(void)
{
fdevopen( &serial_putc, 0 );
}




void SensorRead(unsigned char addr,unsigned char* datbuf,unsigned char cnt)
{
unsigned short result=0;
// step 1: instruct sensor to read echoes
Wire.beginTransmission(82); // transmit to device #82 (0x52)
// the address specified in the datasheet is 164 (0xa4)
// but i2c adressing uses the high 7 bits so it's 82
Wire.write(byte(addr)); // sets distance data address (addr)
Wire.endTransmission(); // stop transmitting
// step 2: wait for readings to happen
delay(1); // datasheet suggests at least 30uS
// step 3: request reading from sensor
Wire.requestFrom(82, cnt); // request cnt bytes from slave device #82 (0x52)
// step 5: receive reading from sensor
if (cnt <= Wire.available()) { // if two bytes were received
*datbuf++ = Wire.read(); // receive high byte (overwrites previous reading)
*datbuf++ = Wire.read(); // receive low byte as lower 8 bits
}
}

int ReadDistance(){
SensorRead(0x00,i2c_rx_buf,2);
lenth_val=i2c_rx_buf[0];
lenth_val=lenth_val<<8;
lenth_val|=i2c_rx_buf[1];
delay(300);
return lenth_val;
}


```
## References

- [Tutorial](https://www.google.com/search?q=laser+ranging+module+arduino&oq=laser+ranging+module+arduino&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIICAEQABgWGB4yCAgCEAAYFhgeMggIAxAAGBYYHjINCAQQABiGAxiABBiKBTINCAUQABiGAxiABBiKBTIKCAYQABiABBiiBDIKCAcQABiABBiiBDIKCAgQABiABBiiBNIBCTg1OTBqMGoxNagCCLACAQ&sourceid=chrome&ie=UTF-8#fpstate=ive&vld=cid:cd8cd30e,vid:NUnLAhKcpl0,st:0)
- [Datas Sheet](https://drive.google.com/file/d/1tz-mXE5Fwqk9G2UCymHUswNpr3IA8So9/view)
- [Example](https://surtrtech.com/2019/03/18/easy-use-of-tof-10120-laser-rangefinder-to-measure-distance-with-arduino-lcd/)


