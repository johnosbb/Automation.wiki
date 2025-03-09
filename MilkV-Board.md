# MilkV Board Information

![image](https://github.com/user-attachments/assets/fc09bc1e-8d96-427d-82e0-5a039b73fd35)

## Introduction of SG2000
SG2000 is a high-performance, low-power chip designed for various product fields such as edge intelligent surveillance IP cameras, local facial recognition attendance machines, and smart home devices. It integrates H.264/H.265 video compression and decoding and ISP capabilities. It supports various image enhancement and correction algorithms like HDR wide dynamic range, 3D noise reduction, defogging, and lens distortion correction, providing customers with professional-grade video image quality.

The chip also integrates an in-house TPU, delivering approximately 0.5TOPS of computing power under INT8 operations. The specially designed TPU scheduling engine efficiently provides high-bandwidth data flow for tensor processing unit cores. It also offers users a powerful deep learning model compiler and software SDK development kit. Mainstream deep learning frameworks such as Caffe, Pytorch, ONNX, MXNet, and TensorFlow (Lite) can be easily ported to this platform.﻿

![image](https://github.com/user-attachments/assets/e7c8005a-0145-4f43-adcb-0b1835ddb3fa)

![image](https://github.com/user-attachments/assets/591006fc-6db1-487d-a598-5354af23a74b)


## Milk-V-Duo S 512MB SG2000 RISC V Linux Board

SG2000 (Duo S)
- 1GHz and 700MHz RISC-V C906 processors
- Optional T-Head C906@1GHz or Cortex-A53@1GHz
- Integrated 0.5TOPS@INT8 TPU for smart detection.
- SIP DRAM 512MB
- Supports H.264/H.265 video encoding, up to 5M@30fps.
- Compatible with high-definition CMOS sensors.
- Support Multiple storage devices via SPI-NOR, SPI-NAND, eMMC5.0, 2 x SDIO3.0 interfaces
- Comprehensive ISP features for image optimization.
- Partial OpenCV library support with CV hardware acceleration.
- 16-bit audio codec with built-in mic input and output functions.
- 2L MIPI DSI 5M@30fps
- 4L or 2L+2L MIPI CSI 5M@30fps
- Flexible network configurations with 1 Ethernet PHY.
- LFBGA


-[Getting Started](https://milkv.io/docs/duo/getting-started/)

## MilkV References

- [Milk-V Duo S 512MB SG2000 RISC V Linux Board Top-Version-Milk-V-Duo Option WiFi / EMMC-8G / POE](https://spotpear.com/shop/Milk-V-Duo-S-512MB-SG2000-RISC-V.html)
- Milk-V-Duo-S-512M-WIFI-eMMC: Top version, With eMMC-8G, With WIFI Model MV003-W1E8P1
- [Milk-V-Duo-S-User-Guide-Total](https://spotpear.com/wiki/Milk-V-Duo-S-User-Guide-Total.html)

## Buildroot

__Note:__ The V1 version of SDK does not support the ARM core of Duo256M and DuoS. If you need to use the ARM core, please use the V2 version of SDK. The V2 version SDK adds support for Duo256M and DuoS ARM cores, and the compilation method is basically the same as the V1 version SDK.

- [Buildroot Image](https://github.com/milkv-duo/duo-buildroot-sdk/releases)
- [Buildroot Image V2 SDK](https://github.com/milkv-duo/duo-buildroot-sdk-v2)

### Building the SDCard Image


__Note__: Before building, deactivate any conda environments.

```
conda deactivate
```

```
./build.sh milkv-duos-glibc-arm64-sd &> build.log
```

The image can be found in

```
/mnt/500GB/MilkVDuoS/duo-buildroot-sdk-v2/out
```
