# Buildroot Configuration

## Configuring for a specific Pi Model

```
make raspberrypi3_defconfig
```

Create an overlay directory

```
cd buildroot_pi
mkdir overlay
mkdir -p overlay/etc/network
```

Configuring for static configuration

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
