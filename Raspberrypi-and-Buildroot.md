# Buildroot Configuration

## Configuring for a specific Pi Model

```
make raspberrypi3_defconfig
```
## Customizing the Configuration


Create an overlay directory

```
cd buildroot_pi
mkdir overlay
mkdir -p overlay/etc/network
```
Configure the overlay location in menuconfig. Under __System Configuration__ select the option for overlay.


![image](https://github.com/user-attachments/assets/4d67e18f-10a7-4055-a557-42cacfcd5366)

![image](https://github.com/user-attachments/assets/2447baed-d87e-4005-8e91-563578bd5f0e)


## Configuring for a Static IP Address

place an interfaces file in ```overlay/etc/network```

```
auto eth0
iface eth0 inet static
    address 192.168.1.178
    netmask 255.255.255.0
    gateway 192.168.1.254
    hostname $(hostname)
```

## Flashing the Buildroot Image

```
IMAGE=sdcard.img
SDCARD_LOCATION=/dev/sde
IMAGE_PATH=/mnt/500GB/buildroot_pi/buildroot_2025/output/images/
#rm -rf $IMAGE_PATH/*.img
echo "Writing image $IMAGE ..."
sudo dd if=$IMAGE_PATH/$IMAGE of=$SDCARD_LOCATION bs=4M status=progress
echo "Syncing changes ..."
sync

```

## Turning on Packages

Buildroot can be a little unpredictable about wether newly added packages are included in the rootfs, so after turning on a package we may need to force its inclusion in the rootfs, for example, to enable ssh access I had to do.

```
make dropbear-reinstall
make openssh-reinstall
make
```

## Saving your Configuration

Buildroot will save our configuration in the path set by BR2_DEFCONFIG. So when we do a make savedefconfig that file will be updated.

```BR2_DEFCONFIG="/mnt/500GB/buildroot_pi/buildroot_2025/configs/raspberrypi3_defconfig"```

Our kernel configuration is based on

```
BR2_LINUX_KERNEL_USE_DEFCONFIG=y
BR2_LINUX_KERNEL_DEFCONFIG="bcm2709"
```
These reference a kernel configuration found in 

```
./output/build/linux-headers-custom/arch/arm/configs/bcm2709_defconfig
./output/build/linux-custom/arch/arm/configs/bcm2709_defconfig
```

We can save a modified config with

```
make linux-update-defconfig
```

make linux-update-defconfig can be configured to save the linux configuration to a specified path by setting BR2_LINUX_KERNEL_USE_CUSTOM_CONFIG. It simplifies the config file by removing default values. However, this only works with kernels starting from 2.6.33. 



## References

- [Buildroot Manual](https://buildroot.org/downloads/manual/manual.html)
- [Kernel Module Example](https://github.com/Efinix-Inc/br2-efinix/blob/main/kernel_modules/helloworld/helloworld.mk)