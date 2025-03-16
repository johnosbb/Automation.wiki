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