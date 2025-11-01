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

To build Blinky for the ESP32-s3 Devkit C you will need to modify the device tree to add an overlay for the device tree that defines the onboard led

Create a file: esp32s3_devkitc_procpu.overlay in the boards directory. D:\ESP32Zephyr\zephyrproject\zephyr\boards with the content below. Zephyr will automatically apply the overlay that matches the qualified board name.

```bash
/ {
    aliases {
        i2c-0 = &i2c0;
        watchdog0 = &wdt0;
        led0 = &onboard_led;
    };

    leds {
        compatible = "gpio-leds";

        onboard_led: led_0 {
            gpios = <&gpio0 2 GPIO_ACTIVE_LOW>;
            label = "Onboard LED";
        };
    };
};

```


A few quick rules of thumb when creating overlays:

* Use / { ... } when you add or modify things that live under the root (e.g. aliases, chosen, new top-level nodes like leds).
* Use &some_label { ... } when you want to modify an existing labeled node (e.g. &gpio0, &i2c0).
* We can have both in the same overlay (as we did): / { aliases { ... }; leds { ... }; }; plus references like gpios = <&gpio0 2 ...>;.
* Without the / { ... } wrapper, the overlay wouldn’t know where to place aliases (and it would fail to parse or end up in the wrong scope).

We can then build

```bash
west build -p always -b esp32s3_devkitc/esp32s3/procpu samples\basic\blinky
```

Or for a simpler example:


```bash
 west build -p always -b esp32s3_devkitc/esp32s3/procpu .\samples\hello_world
```

But, continuing with blinky for now, lets flash our new image.

### Flashing Blinky

Connect the esp32 to your development machine using a USB cable and then confirm the associated Com port in Device Manager.

<img width="379" height="57" alt="image" src="https://github.com/user-attachments/assets/63eba046-9aa2-4fc7-8d49-01a91f3c8d03" />


To flash the newly built image we can use. ```west flash```. It will search for connected devices and automatically copy the image to the board.


```bash
(.venv) PS D:\ESP32Zephyr\zephyrproject\zephyr>
-- west flash: rebuilding
ninja: no work to do.
-- west flash: using runner esp32
-- runners.esp32: reset after flashing requested
-- runners.esp32: Flashing esp32 chip on None (921600bps)
esptool v5.1.0
Connected to ESP32-S3 on COM11:
Chip type:          ESP32-S3 (QFN56) (revision v0.2)
Features:           Wi-Fi, BT 5 (LE), Dual Core + LP Core, 240MHz, Embedded PSRAM 8MB (AP_3v3)
Crystal frequency:  40MHz
MAC:                d8:3b:da:a4:c5:7c

Stub flasher running.
Changing baud rate to 921600...
Changed.

Configuring flash size...
Flash will be erased from 0x00000000 to 0x00021fff...
Wrote 147456 bytes at 0x00000000 in 1.9 seconds (616.7 kbit/s).
Hash of data verified.

Hard resetting via RTS pin...
```


### Building our own Application

The easiest way to get started with the example-application repository within an existing Zephyr workspace is to build a Workspace Application.

```bash
 git clone https://github.com/zephyrproject-rtos/example-application esp32s3_demo
```

Add an application-local zephyr/module.yml under esp32s3_demo to register this repository as a module during the build, so Kconfig sees BLINK and CMake pulls in drivers and includes.

• What happened

  - The error means CONFIG_BLINK=y in esp32s3_demo/prj.conf:7 refers to symbol BLINK that Kconfig didn’t know about yet.
    That symbol is defined in this repo’s module Kconfig (drivers/blink/Kconfig, pulled in by the repo root Kconfig),
    but it wasn’t being included in your build.

  Why it occurred

  - You’re building the workspace application from esp32s3_demo, but Zephyr didn’t register the repository root as a
    module for this build. Without the module, Kconfig can’t see BLINK and CMake won’t add the driver sources or include
    paths.

  Fix applied

  - Added esp32s3_demo/zephyr/module.yml that points to the repository-level Kconfig and CMakeLists.txt:
      - esp32s3_demo/zephyr/module.yml:1
      - This makes the application act as a Zephyr module during the build, so BLINK (and other module options) are
        defined and drivers are compiled.

Build the application

```bash
D:\ESP32Zephyr\zephyrproject\applications> west build -b esp32s3_devkitc/esp32s3/procpu esp32s3_demo
```