# Linux Containers - LXD/LXC

*For this project, I will use AMR64 images as I am using on a RaspberryPi 5 with 16Go of RAM.*

## I. Links

- [LXC Setup](https://linuxcontainers.org/lxc/getting-started/)
- [LXC Images](https://images.linuxcontainers.org/)
- [OpenWRT Releases Page](https://archive.openwrt.org/releases/)
- [openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img.gz](https://archive.openwrt.org/releases/25.12.1/targets/armsr/armv8/openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img.gz) *for ARM64*

Make sure to select the **ext4 combined** image.

*As OpenWRT 25.12.1 doesn't have any image compatible with the 'Virtual Machine' type, we will need to build a custom one.*

## II. Difference between linux containers and virtual machines

Containers share the host machine's Linux Kernel, making them extremely lightweight, fast to boot and efficient for running apps like web servers or databases.

Virtual machines however, run a completely isolated kernel using a hypervisor (QEMU in this case), providing better security and the ability to run specialized operating systems like OpenWRT that need their own network stack. 

While containers offer near-native performance, VMs are the better choice for routing and firewall tasks because they act like independent physical hardware.

## III. Creating an OpenWRT image for LXD

```bash
sudo apt-get update -y
sudo apt-get install qemu-utils -y
mkdir openwrt && cd openwrt
wget https://archive.openwrt.org/releases/25.12.1/targets/armsr/armv8/openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img.gz
gunzip openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img.gz
qemu-img  convert -f raw -O qcow2 openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img openwrt25.12.1.qcow2
```
Now in the same repository, create a file `metadata.yaml` with this content :
```yaml
architecture: "aarch64"
creation_date: 1710700000
properties:
  description: "OpenWrt 25.12.1 ARM64 VM"
  os: "openwrt"
  release: "25.12.1"
rootfs_properties:
  type: block
```
You can now import the image on lxd.
```bash
lxc image import metadata.tar.gz openwrt25.12.1.qcow2  --alias openwrt25.12.1

lxc list
```
```bash
+----------------+--------------+--------+---------------------------------------------+--------------+-----------------+-----------+-------------------------------+
|     ALIAS      | FINGERPRINT  | PUBLIC |                 DESCRIPTION                 | ARCHITECTURE |      TYPE       |   SIZE    |          UPLOAD DATE          |
+----------------+--------------+--------+---------------------------------------------+--------------+-----------------+-----------+-------------------------------+
| openwrt25.12.1 | XXXXXXXXXXXX | no     | OpenWrt 25.12.1 ARM64 VM                    | aarch64      | VIRTUAL-MACHINE | 14.31MiB  | Mar 27, 2026 at 10:23pm (UTC) |
+----------------+--------------+--------+---------------------------------------------+--------------+-----------------+-----------+-------------------------------+
```

## III. OpenWRT Virtual Machine setup

### A. Creating the router virtual machine

The command bellow will allow you to start a Virtual Machine called `router` using `openwrt25.21.1` that we created in the previous step. We will give to this VM 1 CPU core and 512MB of RAM (which is enough for this demo). To be able to boot, we need also to disable secure boot.
```bash
lxc launch openwrt25.21.1 router --vm -c limits.cpu=1 -c limits.memory=512MB -c security.secureboot=false
```
Now if you run `lxc list` (or `lxc ls`), you will see your newly created VM running. Don't pay attention to IPV4 and IPV6 values.
```bash
+---------+---------+----------------------+----------------------------------------------+-----------------+-----------+
|  NAME   |  STATE  |         IPV4         |                     IPV6                     |      TYPE       | SNAPSHOTS |
+---------+---------+----------------------+----------------------------------------------+-----------------+-----------+
| router  | RUNNING | 10.XXX.XX.XX (eth0)  | XXXX:XXXX:XXXX:XXX:XXX:XXX:XXXX:XXXX (eth0)  | VIRTUAL-MACHINE | 0         |
+---------+---------+----------------------+----------------------------------------------+-----------------+-----------+
```
### B. WAN Configuration on the router

We will now access to the router's console in order to connect it to the internet.
```bash
lxc console router
```
Now your are in the router VM. If you try to run `ping -c 3 google.com` you will see that it doesn't work. We need to configure the WAN.

First of all, let's check the network configuration by running `uci show network`. You will probably have this input :
```bash
network.loopback=interface
network.loopback.device='lo'
network.loopback.proto='static'
network.loopback.ipaddr='127.0.0.1/8'
network.globals=globals
network.globals.dhcp_default_duid='000474800d62227441688ab2d09f4f83fb4b'
network.globals.ula_prefix='fded:3383:66e6::/48'
network.@device[0]=device
network.@device[0].name='br-lan'
network.@device[0].type='bridge'
network.@device[0].ports='eth0'
network.lan=interface
network.lan.device='br-lan'
network.lan.proto='static'
network.lan.ipaddr='192.168.1.1/24'
network.lan.ip6assign='60'
```

As you can see, we have a conflict... We have in one side `LXC` that is using `eth0` for the WAN, but in `OpenWRT` configuration, `eth0` is used to handle the `LAN`. We need to configure `OpenWRT` to use `eth0` for the WAN then.
```bash
uci delete network.@device[0]
uci commit network
```
We will now configure the `WAN` connection.
```bash
uci set network.wan=interface
uci set network.wan.device='eth0'
uci set network.wan.proto='dhcp'
uci set network.wan.dns='8.8.8.8'
uci commit network
/etc/init.d/network restart
```
You can now check with `ip addr` that the `eth0` connection is UP. Otherwise, use `ip link set eth0 up`. If you don't have any IP address, you can type `udhcpc -i eth0` to contact the remote DHCP server in order to have one IP.

Congratulations, you can now `ping -c 3 google.com` and see that it works !


