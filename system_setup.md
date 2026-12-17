## TP1 — System Setup

In this first lab, we set up a minimal Debian system for the DE10-Nano and booted it from a microSD card ([TP1 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp1.md)). U-Boot, the Linux kernel, and the device tree were cross-compiled on the host PC, the Debian `armhf` root filesystem was assembled from prebuilt packages, and the final C test program was compiled directly on the board over the Minicom UART console.

### ARM toolchain

To compile U-Boot and the Linux kernel on an x86_64 PC for the board's ARM processor, we first downloaded and extracted the ARM GNU cross-compilation toolchain into `emb/`.

- **`wget`** ([wget(1)](https://manpages.debian.org/trixie/wget/wget.1.en.html)) downloads files from a URL (HTTP/HTTPS) directly from the command line without interaction. Here we used it to fetch the ARM toolchain archive.
- **`tar -xvf`** ([tar(1)](https://man7.org/linux/man-pages/man1/tar.1.html)) extracts an archive: `-x` extracts the contents, `-v` prints each file as it is unpacked, and `-f` specifies the archive file to read.
- **`CROSS_COMPILE`** ([Linux Kbuild](https://docs.kernel.org/kbuild/kbuild.html#cross-compile)) is an environment variable used by Make to locate the cross-compilation tools. We set it to `.../bin/arm-none-linux-gnueabihf-`. It ends with a hyphen because Make appends each tool name directly to the prefix (`gcc`, `ld`, `objcopy`, etc.) without inserting a separator. Exporting it makes it visible to sub-processes like Make.

### U-Boot and Linux

We built U-Boot from the `v2021.07` tag. Before compiling, we edited `include/config_distro_bootcmd.h` so that `distro_bootcmd` checks the FAT partition for `u-boot.scr` first, falls back to loading `soc_system.rbf` into the FPGA if no script is present, and then runs the normal distro boot sequence scanning for `extlinux.conf`. We compiled `u-boot-with-spl.sfp`, which bundles both the SPL (Secondary Program Loader) and U-Boot. At startup, the SPL initializes the board and loads U-Boot, which then reads `extlinux.conf` to load the Linux kernel (`zImage`) and the device tree (`.dtb`).

During compilation, passing `-j 8` to `make` ([make(1)](https://manpages.debian.org/trixie/make/make.1.en.html)) allows up to 8 build jobs to run in parallel on the host CPU, speeding up the build while Make still respects dependencies before linking.

#### Setting a fixed MAC address

We generated a MAC address with U-Boot's `gen_eth_addr` tool and added it as `ethaddr` in `include/configs/socfpga_common.h`:

```text
3a:4a:1f:87:01:77
```

Setting a fixed `ethaddr` prevents the board from falling back to a changing MAC address across reboots when the platform has no other persistent address. Depending on the network setup, a changing MAC address can cause DHCP reservations or access rules tied to the old address to stop matching, and a duplicate MAC on the same switch can misroute Ethernet frames.

### Kernel configuration

We started from `socfpga_defconfig` and adjusted three options in `make ARCH=arm menuconfig` before building `linux-socfpga`:

- **Disable `CONFIG_LOCALVERSION_AUTO`** (*Automatically append version information to the version string*): omits the detailed automatic VCS revision suffix from the kernel release string (a trailing `+` can still appear when the tree has local changes, as in our `7.0.0+` release, and disabling this option does not by itself guarantee module compatibility).
- **Enable `CONFIG_OVERLAY_FS`** (*Overlay filesystem support*, [OverlayFS docs](https://docs.kernel.org/filesystems/overlayfs.html)): lets Linux merge a read-only lower filesystem with a writable upper layer so modifications are stored separately without altering the base.
- **Enable `CONFIG_CONFIGFS_FS`** (*Userspace-driven configuration filesystem*, [configfs docs](https://docs.kernel.org/filesystems/configfs.html)): exposes a RAM-based pseudo-filesystem where userspace can create and configure kernel objects exposed by subsystems (applying device tree overlays through configfs additionally requires `OF_CONFIGFS` and `OF_OVERLAY`, not `CONFIG_CONFIGFS_FS` alone).

### Debian root filesystem

With the bootloader and kernel ready, we assembled the Debian root filesystem from `armhf` packages.

- **Debian & Trixie**: Debian is a Linux distribution providing user-space utilities, libraries, and the `apt` package manager. `trixie` is the codename for Debian 13.
- **`debootstrap`** ([debootstrap(8)](https://manpages.debian.org/trixie/debootstrap/debootstrap.8.en.html)): installs a minimal Debian system into a target directory. Because we ran it on an x86_64 host for an ARM target, we used `--foreign` so the first stage only downloads and unpacks the packages, and the second stage completes package configuration inside the target environment (via `qemu-arm-static`).
- **`chroot`** ([chroot(1)](https://man7.org/linux/man-pages/man1/chroot.1.html)): changes the apparent root directory (`/`) for a command. Running a shell inside `chroot rootfs` let us configure the board's filesystem (setting `/etc/hostname`, root password, network, SSH, packages) from the PC.
- **`/etc/fstab`** ([fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html)): lists the filesystems to mount automatically at boot, along with their mount points, types, and options. Ours mounts `/dev/mmcblk0p2` as `ext4` on `/` and a `tmpfs` on `/tmp`.
- **Locale** ([locale(7)](https://man7.org/linux/man-pages/man7/locale.7.html)): defines language and regional conventions (character encoding, date/number formatting, sorting, system messages). We enabled `en_US.UTF-8` for US English with UTF-8 encoding.

### SD card image and boot

A **partition** divides a storage device into separate logical regions described in the partition table, so each part of the system (raw bootloader, boot files, root filesystem) has its own space and type.

A **disk image** (`sdcard.img`) is a single file containing the raw byte-for-byte contents of a disk, including its partition table and every partition. Using `losetup`, we attached `sdcard.img` as a loop device on the PC, formatted and populated the three partitions, and finally flashed the complete image onto the microSD card with `dd`.

| Partition | MBR type | Filesystem | Contents |
| --- | --- | --- | --- |
| 1 | `0x0b` (W95 FAT32) | FAT32 | `zImage`, `socfpga_cyclone5_de0_nano_soc.dtb`, `extlinux/extlinux.conf` |
| 2 | `0x83` (Linux) | ext4 | Debian root filesystem |
| 3 | `0xA2` (Altera custom) | Raw (none) | `u-boot-with-spl.sfp` |

On our first boot attempt, Minicom stayed completely blank. We realized the `0xA2` bootloader partition was still empty, so we wrote `u-boot-with-spl.sfp` to partition 3 and re-flashed the SD card. After that, the board booted cleanly into Linux and we logged in as `root`.

### Tests on the board

#### Local Ethernet test

We verified local Ethernet connectivity by pinging another machine connected to the same switch and got 3/3 replies:

```text
root@de10-yz:~# ping 169.254.73.39
PING 169.254.73.39 (169.254.73.39) 56(84) bytes of data.
64 bytes from 169.254.73.39: icmp_seq=1 ttl=64 time=0.224 ms
64 bytes from 169.254.73.39: icmp_seq=2 ttl=64 time=0.192 ms
64 bytes from 169.254.73.39: icmp_seq=3 ttl=64 time=0.166 ms

--- 169.254.73.39 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2071ms
rtt min/avg/max/mdev = 0.166/0.194/0.224/0.023 ms
```

#### C test program

Finally, we compiled and ran a quick "hello world" program directly on the board to verify the user-space toolchain:

```text
root@de10-yz:~# cat hello.c
#include <stdio.h>

int main(void)
{
        printf("hello chat\n");
        return 0;
}
root@de10-yz:~# ./hello
hello chat
```
