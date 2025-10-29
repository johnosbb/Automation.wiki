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


