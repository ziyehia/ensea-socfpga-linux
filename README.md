# Lab report of linux-socfpga

In this lab, we set up a Debian system that could boot on the DE10-Nano from a microSD card. We prepared the system on a PC, then used Minicom to log in to the board over the serial port.

## 1- System Setup

### ARM toolchain

We started by setting up the ARM cross-compiler. It let us build U-Boot and Linux on the PC for the board’s ARM processor.

- `wget` downloads files from URLs over protocols such as HTTP and HTTPS. The manual calls it “The non-interactive network downloader” because a download can run without further input. In the TP, the URL points to the ARM toolchain archive. [wget(1)](https://manpages.debian.org/trixie/wget/wget.1.en.html)
- In `tar -xvf`, `-x` extracts the files, `-v` prints each file name as it is processed, and `-f` takes the archive name as its next argument. Here the archive contains the toolchain we unpack in `emb/`. [tar(1)](https://man7.org/linux/man-pages/man1/tar.1.html)
- `CROSS_COMPILE` is an environment variable that tells Make where to find the ARM tools and how their names start. In this lab, its value ends in `/bin/arm-none-linux-gnueabihf-`. To find the compiler, Make appends `gcc` directly, giving `…/bin/arm-none-linux-gnueabihf-gcc`. It appends `ld` the same way to find the linker. The final hyphen is there because it is part of each executable's name and Make appends the tool name without adding a separator. We export the variable so Make can read it from the shell that starts the build. [Linux Kbuild documentation](https://docs.kernel.org/kbuild/kbuild.html#cross-compile)

### U-Boot and Linux

We built `u-boot-with-spl.sfp`, which contains SPL and U-Boot. SPL loads U-Boot, which reads `extlinux.conf` to find the kernel and the device tree. The device tree describes the board hardware to Linux. [TP1 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp1.md)

The `-j 8` option lets Make run up to eight build jobs at once. Independent source files can compile in parallel, while Make waits for the required object files before linking. [make(1)](https://manpages.debian.org/trixie/make/make.1.en.html)

As part of the U-Boot setup, we gave the board a fixed MAC address so it would use the same Ethernet address each time it booted.

Our MAC address : 3a:4a:1f:87:01:77

We set this address as `ethaddr` in U-Boot. A MAC address that changes at every boot can make the board appear as a different device to a DHCP server. A reservation or access rule tied to the old address may then stop matching. If two devices share a MAC on the same switch, frames can be forwarded to the wrong port.

### Kernel configuration

We started from `socfpga_defconfig` and changed three settings in `menuconfig` before building the kernel.

- **Automatic version suffix (`CONFIG_LOCALVERSION_AUTO`).** This option adds source revision information, such as a Git commit suffix, to the kernel release string. We disabled it to omit that automatic revision suffix. [Linux kernel Kconfig](https://github.com/torvalds/linux/blob/master/init/Kconfig)
- **Overlay filesystem support (`CONFIG_OVERLAY_FS`).** OverlayFS presents a lower layer and an upper layer as one filesystem. For example, a read-only base can stay in the lower layer while new files and changes go into a writable upper layer. [Linux OverlayFS documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- **Userspace-driven configuration filesystem (`CONFIG_CONFIGFS_FS`).** Configfs lets userspace configure kernel objects exposed by a subsystem. Creating a directory creates an object, and writing to the files in it sets its attributes. [Linux configfs documentation](https://docs.kernel.org/filesystems/configfs.html)

### Debian root filesystem

Once the kernel was built, we still needed a root filesystem with the tools and services we would use on the board.

Debian is a Linux distribution that provides user-space programs, libraries, and a package manager. Trixie is the codename for Debian 13. We used its `armhf` packages for the board’s root filesystem. [Debian release information](https://www.debian.org/releases/trixie/)

- `debootstrap` builds a basic Debian installation in a directory. With `--foreign`, the first stage downloads and unpacks the target packages. The second stage runs inside the target root filesystem and finishes installing and configuring them. [debootstrap(8)](https://manpages.debian.org/trixie/debootstrap/debootstrap.8.en.html)
- `chroot` runs a command “with root directory set to NEWROOT.” We used it to open a shell where `/` pointed to the board’s root filesystem. Editing `/etc/hostname` from that shell changed the board’s copy on the PC. [chroot(1)](https://man7.org/linux/man-pages/man1/chroot.1.html)
- `/etc/fstab` records what to mount, where to mount it, the filesystem type, and the mount options. In this lab, it lists the ext4 partition `/dev/mmcblk0p2` at `/` and a temporary `tmpfs` at `/tmp`. [fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html)
- “A locale is a set of language and cultural rules.” It controls things like messages, date and number formats, and sorting. The locale requested in the TP, `en_US.UTF-8`, uses US English conventions and UTF-8 encoding. [locale(7)](https://man7.org/linux/man-pages/man7/locale.7.html)

## SD Card and Boot

With the bootloader, kernel, and root filesystem ready, we put them into a single disk image and wrote it to the microSD card.

A partition is a range of sectors treated as a separate logical disk. The partition table records where each partition starts and ends and what type it is. This lets us keep the bootloader, kernel files, and root filesystem in separate areas. [fdisk(8)](https://man7.org/linux/man-pages/man8/fdisk.8.html)

A disk image stores the raw bytes of a disk in a file, including its partition table and the data inside the partitions. We used a loop device to work on the image as a disk on the PC. Writing the entire image to the microSD card puts the same partition layout and data on the card. [losetup(8)](https://man7.org/linux/man-pages/man8/losetup.8.html) [TP1 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp1.md#writing-to-sd-card)

| Partition | Contents |
| --- | --- |
| 1 (FAT32) | Linux kernel, device tree, and `extlinux.conf` |
| 2 (ext4) | Debian root filesystem |
| 3 (type `0xA2`) | U-Boot and SPL |

At first, we got a blank screen in Minicom. The bootloader partition (`0xA2`) was empty, so we added `u-boot-with-spl.sfp` and flashed the image again. The board then booted and we logged in as `root`.

## Tests on the card

Once we could log in through Minicom, we used that shell to check the Ethernet connection and run a small C program.

### Ping test

We pinged another machine on the same switch and got three replies.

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

### C test

We wrote a simple "hello world" program and ran it on the board, as a first simple test.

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
