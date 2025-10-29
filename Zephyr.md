# Zephyr


## Tutorials

- [Zephyr on the ESP32](https://www.youtube.com/watch?v=Z_7y_4O7yTw)
- [Zephyr Using NXP MCUXpresso Extension for VSCode](https://www.youtube.com/watch?v=-RHmk5il8iI)
- [Zephyr Device Trees](https://www.youtube.com/watch?v=Rk8p3OyW5A8)
- [Introduction to Zephyr Part 1: Getting Started - Installation and Blink | DigiKey](https://www.youtube.com/watch?v=mTJ_vKlMS_4&list=PLEBQazB0HUyTmK2zdwhaf8bLwuEaDH-52)


## Getting started

Create a virtual environment in your chosen directory

```bash
D:\ESP32Zephyr> python -m venv zephyrproject\.venv
```

```bash
D:\ESP32Zephyr> ls
    Directory: D:\ESP32Zephyr
```

Activate the environment

```bash
PS D:\ESP32Zephyr> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
PS D:\ESP32Zephyr> zephyrproject\.venv\Scripts\Activate.ps1
(.venv) PS D:\ESP32Zephyr>
```

Install 'west'

```bash
pip install west
```

Initialise the Repo and get the zephyr source code

```bash
west init zephyrproject
cd zephyrproject
west update
```

Now go and make some tea!

We now need to export a Zephyr CMake Package to allow us build the boilerplate code.

```bash
west zephyr-export
```

Install additional Python dependencies

```bash
west packages pip --install
```

Time for more tea!


## Install the Zephyr SDK

```bash
cd zephyr
# we should now be in D:\ESP32Zephyr\zephyrproject\zephyr
west sdk install
```

## Build for the ESP32-S3-DevKitC-1


Obtain all esp32 blobs:

```bash
west blobs fetch hal_espressif
```

### Building Blinky

To build Blinky for the ESP32-s3 Devkit C you will need to modify the device tree to add a definition for the onboard led

```bash
	aliases {
		i2c-0 = &i2c0;
		watchdog0 = &wdt0;
		led0 = &onboard_led;
	};

	leds {
		compatible = "gpio-leds"; 
		onboard_led: led_0 {
				gpios = <&gpio0 2 GPIO_ACTIVE_LOW>;
		};
    };
```

```bash
west build -p always -b esp32s3_devkitc/esp32s3/procpu samples\basic\blinky
```


```bash
 west build -p always -b esp32s3_devkitc/esp32s3/procpu .\samples\hello_world
```

