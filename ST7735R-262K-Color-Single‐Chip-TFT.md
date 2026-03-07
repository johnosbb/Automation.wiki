## Overview

The ST7735R is a small, low-cost SPI display controller commonly found in color LCD modules. It supports resolutions up to 160x128 and provides features like programmable gamma curves and hardware inversion.

- 1.8-inch color screen,support 65K color display,display rich colors
- 128X160 resolution, clear display
- Using the SPI serial bus, it only takes a few IOs to illuminate the display
- With SD card slot for convenient function expansion
- Military-grade process standards, long-term stable work
- Provide underlying driver technical support

## Device Images

<img width="318" height="264" alt="image" src="https://github.com/user-attachments/assets/82eaa554-b604-409e-8a10-9fe92f7ba36e" />

<img width="390" height="337" alt="image" src="https://github.com/user-attachments/assets/8fb44fb3-6de1-4548-bf7e-180bbf4fe31d" />


## Specification



<img width="454" height="483" alt="image" src="https://github.com/user-attachments/assets/864981f8-5860-46e6-bf8c-63091eac3acb" />

| Name | Parameter |
|------|-----------|
| Display Color | 16BIT RGB 65K color |
| SKU | MSP1804 |
| Screen Size | 1.8 (inch) |
| Type | TFT |
| Driver IC | ST7735S |
| Resolution | 128×160 (Pixel) |
| Module Interface | 4-wire SPI interface |
| Backlight | 2 White LED |
| Active Area (AA area) | 28.03 × 35.04 (mm) |
| Module PCB Size | 44.96 × 53.47 (mm) |
| Operating Temperature | -10℃ ~ 70℃ |
| Storage Temperature | -20℃ ~ 70℃ |
| VCC power voltage | 3.3V ~ 5V |
| Logic IO port voltage | 3.3V (TTL) |
| Power Consumption | About 90 mA |
| Rough Weight (Package containing) | 25 g |


| Number | Pin Label | Description |
|------:|-----------|-------------|
| 1 | RST | LCD reset signal, low level reset |
| 2 | CS | LCD chip select signal, low level enable |
| 3 | D/C | LCD register / data selection signal, high level: register, low level: data |
| 4 | DIN | LCD SPI bus write data signal |
| 5 | CLK | LCD SPI bus clock signal |
| 6 | VCC | LCD Power positive (3.3V~5V) |
| 7 | BL | Backlight control, high level lighting, if not controlled, connect 3.3V always bright |
| 8 | GND | LCD Power ground |

## References

- [data sheet](https://cdn-shop.adafruit.com/datasheets/ST7735R_V0.2.pdf)
- [Adafruit](https://github.com/adafruit/Adafruit_CircuitPython_ST7735R)
- [On Aliexpress](https://www.aliexpress.com/item/1005008878242971.html?spm=a2g0o.order_list.order_list_main.10.2c771802esc5ID)
