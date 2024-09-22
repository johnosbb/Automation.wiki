# Build Environment for STM32MP1

## Introduction

The STM32MP1 series is a family of microprocessors developed by STMicroelectronics, designed to provide high-performance processing along with real-time control. The STM32MP1 series combines both Cortex-A7 application processors and a Cortex-M4 microcontroller, making it ideal for applications that require both complex operating systems (like Linux) and real-time, low-power embedded processing.

### Key Features of the STM32MP1 Series
#### Dual-Core Architecture
##### Cortex-A7 (Single/Dual Core):
- These cores are designed for running high-level operating systems like Linux or Android.
- Suitable for complex application processing tasks such as user interfaces, multimedia, networking, etc.

##### Cortex-M4
- This is an embedded microcontroller core that handles real-time tasks.
- Typically runs an RTOS (Real-Time Operating System) or bare-metal applications for managing real-time control in industrial, IoT, or automotive systems.
- Can operate independently of the Cortex-A7 cores for tasks that require low power and deterministic performance.

#### Heterogeneous Processing
- The STM32MP1 allows both cores to work simultaneously but independently, enabling powerful combinations of Linux-based applications on the Cortex-A7 and real-time control on the Cortex-M4 core.

#### Operating System Support:
##### Cortex-A7
- The main operating system for the Cortex-A7 core is Linux. STMicroelectronics provides OpenSTLinux, a Yocto Project-based distribution optimized for the STM32MP1. It supports drivers, bootloaders, middleware, and user-space applications.
##### Cortex-M4
- This core typically runs FreeRTOS or other embedded RTOS platforms for real-time tasks. It's also capable of running bare-metal applications without an OS.

#### Power Management
- The STM32MP1 series includes advanced power management features, allowing the system to optimize power consumption by enabling or disabling specific cores or peripherals depending on the workload. For instance, the Cortex-M4 core can operate independently in low-power modes while the Cortex-A7 cores are powered down.

#### Rich Peripherals
- STM32MP1 comes with a broad set of peripherals commonly found in microcontrollers:
   - USB, UART, SPI, I2C, CAN, SDMMC, Ethernet, ADC/DAC, etc.
- GPU (Graphics Processing Unit): Some STM32MP1 models include a 3D GPU (Vivante) that can handle graphics acceleration for user interfaces.
- LCD and Camera Interfaces: Designed for devices that require display and imaging capabilities.

#### Security
- STM32MP1 features security mechanisms including:
- TrustZone for secure execution on the Cortex-A7.
- Cryptographic hardware accelerators.
- Secure boot and secure firmware updates.

#### Flexible Memory Options
- The STM32MP1 supports external DDR (up to DDR3L/LPDDR2/LPDDR3), as well as QSPI Flash, eMMC, and NAND/NOR Flash, giving developers flexibility in terms of memory configuration.

#### STM32MP1 Use Cases
- The STM32MP1 series is suitable for applications that combine high-performance processing with real-time control and low-power consumption, such as:
- Industrial automation and control systems like IoT gateways, edge computing devices, Smart home devices, Human-machine interfaces (HMI) and touch-screen applications.

## Buildroot Setup

```
git clone -b st/2024.02.3 https://github.com/bootlin/buildroot.git
```

```
git clone -b st/2024.02.3 https://github.com/bootlin/buildroot-external-st.git
```

```
cd buildroot
make BR2_EXTERNAL=../buildroot-external-st st_stm32mp157d_dk1_defconfig
```

If you are in a Conda environment do a ```conda deactivate``` to unset any environment variables

You can now run ```make``` or ```make menuconfig``` in the buildroot ( not the buildroot-external-st ) directory.

## Serial Access

use ST-Link CN11 for serial link for terminal

![image](https://github.com/user-attachments/assets/e2950a7d-56c6-43e8-9a31-cede124b4258)

![image](https://github.com/user-attachments/assets/54ca9714-23a8-47d6-84f6-38fa1d6090cb)


![image](https://github.com/user-attachments/assets/c0229bde-cc47-49b7-b868-260542a40562)

login: root and no password on default build

## References

- [User Manual for STM32MP157D-DK1](https://www.st.com/resource/en/user_manual/dm00652742-.pdf)