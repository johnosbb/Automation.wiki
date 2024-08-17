# Luckfox Pico Pro Max Linux RV1106 Rockchip AI Development Board


- [Manufacturers Website](https://www.luckfox.com/Luckfox-Pico-Max)
- [Quick Start Guide](https://wiki.luckfox.com/Luckfox-Pico/Luckfox-Pico-quick-start/)
- [Firmware Link](https://drive.google.com/drive/folders/1sFUWjYpDDisf92q9EwP1Ia7lHgp9PaFS)
- [GitHub Repo for LuckFox AI examples](https://github.com/luckfox-eng29)
- [Youtube Introduction to Pico Max](https://www.youtube.com/watch?v=j312_PoFurs)
- [RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [yolov5 on LuckFox](https://github.com/airockchip/yolov5)
- [Computer Vision on Pico Max](https://www.youtube.com/watch?v=PdgeH8H5iN0)

| Processor | Cortex A7@1.2GHz |
| -- | -- |
|NPU | 0.5TOPS, supports int4, int8 and int16 |
|ISP | Input 5M @30fps (Max) |
|Memory | Pro: 128MB DDR2Max: 256MB DDR2 |
|USB | USB 2.0 Host/Device |
|Camera | MIPI CSI 2-lane |
|GPIO | 26 × GPIO pins |
|Ethernet port | 10/100M Ethernet controller and embedded PHY |
|Default Storage | SPI NAND FLASH (256MB) |

![image](https://github.com/user-attachments/assets/5239631e-7496-4d63-afb6-cb5d83a3d076)

## Serial Connections

Serial connection is via an FTDI connector with the connections shown below


![image](https://github.com/user-attachments/assets/4eaf71a0-38a8-43e6-96a0-64bf2b1e5828)

![image](https://github.com/user-attachments/assets/6e06a74b-499d-40c2-847c-25092123e930)


## Buildroot


### Install dependencies

```
sudo apt-get install -y git ssh make gcc gcc-multilib g++-multilib module-assistant expect g++ gawk texinfo libssl-dev bison flex fakeroot cmake unzip gperf autoconf device-tree-compiler libncurses5-dev pkg-config bc python-is-python3 passwd openssl openssh-server openssh-client vim file cpio rsync
```

### Install the SDK

```
git clone https://github.com/LuckfoxTECH/luckfox-pico.git
```

### Set Environment variables

```
cd {SDK_PATH}/tools/linux/toolchain/arm-rockchip830-linux-uclibcgnueabihf/
source env_install_toolchain.sh
```

### Build Image

```
./build.sh lunch   # Select the reference board configuration
./build.sh         # One-click automatic compilation
```

## Configuring Buildroot

```
./build.sh buildrootconfig
```

## Creating the SD Card


![image](https://github.com/user-attachments/assets/0563d5a8-77f7-4cc2-be8e-98203341ad51)

- We Omit the update.img file
- If the Card is not detected one may have to unplug and re-plug the card reader

