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
qemu-img  convert -f raw -O qcow2 openwrt-25.12.1-armsr-armv8-generic-ext4-combined-efi.img.gz openwrt25.12.1.qcow2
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
| openwrt25.12.1 | xxxxxxxxxxxx | no     | OpenWrt 25.12.1 ARM64 VM                    | aarch64      | VIRTUAL-MACHINE | 14.31MiB  | Mar 27, 2026 at 10:23pm (UTC) |
+----------------+--------------+--------+---------------------------------------------+--------------+-----------------+-----------+-------------------------------+
```
