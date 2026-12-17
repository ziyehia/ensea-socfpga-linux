# TP3 — Custom FPGA IP

The DE10-Nano combines an ARM processor subsystem (HPS) with programmable FPGA logic. Before adding a custom peripheral, we prepared Linux to use the bridges between the HPS and the FPGA. The lightweight HPS-to-FPGA bridge is the path we will use to reach the control registers of the custom IP from Linux. [TP3 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp3.md#activer-les-bridges-fpga)

## Building the first FPGA bitstream

We built the `blink` design for the Cyclone V 5CSEBA6U23I7 and converted the Quartus programming file to `blink.rbf`. The VHDL rotates a single lit LED through all eight outputs. With the 50 MHz clock, it advances about every 0.2 seconds. Pressing KEY0 resets the pattern to LED0. The bootloader looks for the bitstream as `soc_system.rbf` on the microSD boot partition.

## Enabling the FPGA bridges

The four bridge nodes are originally defined under `/soc` in `arch/arm/boot/dts/intel/socfpga/socfpga.dtsi`. The board file, `socfpga_cyclone5_de0_nano_soc.dts`, includes `socfpga_cyclone5.dtsi`, which in turn includes `socfpga.dtsi`.

| Label | Node in `socfpga.dtsi` | Connection |
| --- | --- | --- |
| `fpga_bridge0` | `fpga_bridge@ff400000` | Lightweight HPS to FPGA |
| `fpga_bridge1` | `fpga_bridge@ff500000` | HPS to FPGA |
| `fpga_bridge2` | `fpga-bridge@ff600000` | FPGA to HPS |
| `fpga_bridge3` | `fpga-bridge@ffc25080` | FPGA to SDRAM |

We saved the original board DTS as `socfpga_cyclone5_de0_nano_soc_orig.dts`. At the end of the board DTS, we referenced each existing node by its label and set `status = "okay"` and `bridge-enable = <1>`. The first property makes the node available to Linux. The second asks its driver to enable the bridge when it initializes. The registers, clocks, and resets still come from the shared definitions. [Linux FPGA bridge documentation](https://docs.kernel.org/driver-api/fpga/fpga-bridge.html)

### Build and verification

On the host PC, we built the DTB with `make ARCH=arm dtbs` using the ARM cross-compiler. We decompiled the resulting DTB and checked that all four bridge nodes contain `status = "okay"` and `bridge-enable = <1>`.

We transferred the DTB to the board over SSH, mounted the microSD boot partition (`/dev/mmcblk0p1`) and saved its previous DTB as `socfpga_cyclone5_de0_nano_soc_orig.dtb`. We checked that `extlinux.conf` pointed to `../socfpga_cyclone5_de0_nano_soc.dtb`, installed the new file at that location and verified its SHA-256 hash against the host copy. We then unmounted the partition and rebooted the board.

### Results on the board

After the reboot, we read the state files under `/sys/class/fpga_bridge/` and matched each state with its bridge name.

```text
br0 (lwhps2fpga): enabled
br1 (hps2fpga): enabled
br2 (fpga2hps): enabled
br3 (fpga2sdram): enabled
```

The kernel log also reported that it enabled each bridge during startup. This confirmed that Linux had applied the board-specific settings in the new DTB.

## Testing the custom LED bitstream

We replaced the reference design's LED PIO with our `custom_leds` Avalon-MM peripheral. A write to register zero stores the low eight bits, and a read returns those bits with zeros in the upper 24 bits. The top-level Verilog routes bits 0 through 6 to FPGA LED1 through LED7 and drives LED0 separately.

We compiled the Quartus project, converted the `.sof` to an `.rbf`, and installed it as `soc_system.rbf` on the microSD boot partition. After reboot, FPGA LED0 blinked.

The blink comes from the `always` block near the end of `DE10_NANO_SoC_GHRD.v`, starting at line 253. The counter runs on `fpga_clk_50`. When it reaches `24,999,999`, it resets to zero and inverts `led_level`. That is 25 million cycles per change of state, or 0.5 seconds at 50 MHz, so a full blink cycle takes 1 second. At line 267, `assign LED[0] = led_level;` connects that signal to LED0.

## Testing the custom IP from Linux

Once the bitstream was running, we tested whether a program on the HPS could write to the custom LED IP. On the PC, we set `QUARTUS_ROOTDIR` to our Quartus Prime Lite installation and used its `sopc-create-header-files` tool. In `DE10_NANO_SoC_GHRD/`, we ran the following commands.

```bash
sopc-create-header-files soc_system.sopcinfo --single hps_0.h --module hps_0
cp hps_0.h ../hps_fpga/hps_0.h
```

The generated header gives `CUSTOM_LEDS_0_BASE` as `0x0` and `CUSTOM_LEDS_0_SPAN` as 8 bytes. The IP sits at offset zero in the lightweight HPS-to-FPGA window, so its physical base address is `0xFF200000`. The program uses `mmap()` to access that register through `/dev/mem`. Writing `0xFF` sets the output bits and writing `0x00` clears them. On the Rev. E reference design, the lower seven bits drive LED1 through LED7.

We cross-compiled `blink_leds.c` for ARM and copied the executable to `/root/blink_leds` over USB serial. On the board, we ran `/root/blink_leds 3` and read the register while the program was running.

```text
Blinking LEDs 3 times...
Done!
Initial register: 0x00
Register transition: 0x00 -> 0xff
Register transition: 0xff -> 0x00
Register transition: 0x00 -> 0xff
Register transition: 0xff -> 0x00
Register transition: 0x00 -> 0xff
Register transition: 0xff -> 0x00
Final register: 0x00, transitions: 6
```

The three cycles and the final zero confirmed that the HPS could write to the LED register through the lightweight bridge.

## Describing the custom IP in the device tree

We added the device-tree vendor, compatible string and group to `custom_leds_hw.tcl`, then regenerated the Platform Designer HDL with Quartus Prime Lite 24.1. The updated `soc_system.sopcinfo` contains `nca,custom-leds` for the `custom_leds_0` instance.

We generated the Qsys software headers in `qsys_headers/`. They place the custom IP at `0xff200000`, with an 8-byte register window. The same file reports these other lightweight bridge peripherals:

| Peripheral | Base address | Span |
| --- | ---: | ---: |
| `CUSTOM_LEDS_0` | `0xff200000` | 8 bytes |
| `SYSID_QSYS` | `0xff201000` | 8 bytes |
| `JTAG_UART` | `0xff202000` | 8 bytes |
| `DIPSW_PIO` | `0xff204000` | 16 bytes |
| `BUTTON_PIO` | `0xff205000` | 16 bytes |
| `ILC` | `0xff230000` | 256 bytes |

We installed SoC EDS Standard Edition 20.1 and ran the lab's `sopc2dts` command from its Embedded Command Shell. The generated `soc_system.dts` describes `custom_leds_0` with `compatible = "nca,custom_leds-1.0", "nca,custom-leds"`, `reg = <0x00000001 0x00000000 0x00000008>` and `clocks = <&clk_0>`. That intermediate tree encodes the address in two cells. For the Linux board tree, we used the ARM physical address from `qsys_headers/soc_system.h` and added the node to `socfpga_cyclone5_de0_nano_soc.dts`, where the board's SoC bus uses one address cell and one size cell.

```dts
custom_leds_0: leds@ff200000 {
	compatible = "nca,custom-leds";
	reg = <0xff200000 0x8>;
};
```

We rebuilt the kernel device trees with `make ARCH=arm CROSS_COMPILE=... dtbs`. Decompiling the resulting DTB confirmed this node at `0xff200000` and showed that all four FPGA bridges remained enabled. The compiled file is `emb/linux-socfpga/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_de0_nano_soc.dtb`.

We copied the DTB to the board and verified its SHA-256 checksum against the host copy. On the microSD boot partition, we checked the path in `extlinux.conf`, backed up the previous DTB and verified the checksum of the replacement before rebooting. After reboot, we found the node at `/sys/firmware/devicetree/base/soc/leds@ff200000`. Its `compatible` property was `nca,custom-leds`, and its `reg` property contained the address `0xff200000` and the size `0x8`. All four FPGA bridges reported `enabled`.

## Building the Linux driver

With the device tree in place, we added a platform driver in `emb/driver_leds/driver_leds.c`. Linux can match it to the FPGA peripheral through the `nca,custom-leds` compatible string. When the driver binds, `leds_probe()` uses `devm_platform_ioremap_resource()` to reserve and map the register range described by `reg`. It writes `0xff` to the first register to turn on FPGA LEDs 1 through 7, then registers `/dev/custom_leds`.

Writing a decimal or hexadecimal value from 0 to 255 to `/dev/custom_leds` updates the LED register. Reading the device returns the last value stored by the driver in hexadecimal, such as `0xaa`. When the driver is removed, it writes zero to the LED register and deregisters the device.

On the host PC, we built the module from the repository root with the same ARM toolchain and kernel tree used for the board.

```bash
cd emb/driver_leds
export ARCH=arm
export CROSS_COMPILE="$PWD/../arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf/bin/arm-none-linux-gnueabihf-"
make
```

The build produced `driver_leds.ko`, which `file` identified as a 32-bit ARM ELF object. On the board, we verified the boot bitstream against the host copy and checked that the FPGA was operating and the lightweight bridge was enabled. Loading the module logged `leds_probe`, bound `ff200000.leds` to the driver, and created `/dev/custom_leds`.

| Value written | Value read back |
| --- | --- |
| `0xAA` | `0xaa` |
| `85` | `0x55` |

These are complementary output patterns. The readbacks confirm the device interface returned both values. After `rmmod driver_leds`, the device disappeared and the kernel logged `leds_remove`.

## Counting push-button interrupts

The existing `button_pio` captures falling edges from the active-low KEY0 and KEY1 inputs. Its four 32-bit register slots occupy 16 bytes.

| Offset | Register | Role |
| ---: | --- | --- |
| `0x0` | `data` | Current button levels |
| `0x4` | `direction` | Unused in this input-only PIO |
| `0x8` | `interruptmask` | Enables IRQs for the selected buttons |
| `0xc` | `edgecapture` | Latches falling edges. Writing a 1 clears the corresponding bit. |

In `soc_system.qsys`, `button_pio.irq` connects to line 1 of `hps_0.f2h_irq0` and is also connected to the ILC. The HPS mapping assigns SPI numbers starting at 40 for this bus, so line 1 gives SPI 41. The generated `soc_system.dts` lists the PIO at `0x100005000`, with a size of `0x10` and interrupt specifier `<0 41 1>`. The ARM address map in `qsys_headers/soc_system.h` gives the physical address `0xff205000`, which is the lightweight bridge base plus `0x5000`.

We added the following node to the Linux board device tree and rebuilt the DTB. Decompiling it confirmed both the LED and button nodes.

```dts
button_counter: buttons@ff205000 {
	compatible = "nca,button-counter";
	reg = <0xff205000 0x10>;
	interrupts = <0 41 4>;
};
```

In `reg`, the first cell is the physical base address and the second is the size in bytes. In `interrupts`, `0` selects SPI, `41` is the SPI number, and `4` selects an active-high level at the GIC. The falling edge happens at the button input. The PIO holds its IRQ output high until the handler clears the captured edge. We used `nca,button-counter` because `altr,pio-1.0` already matches Linux's built-in `gpio-altera` driver.

We cross-compiled `button_counter.ko` for ARM. At probe, the driver maps the PIO registers, gets the Linux IRQ number with `platform_get_irq()`, clears stale events, and registers the handler before enabling the two button bits. The handler acknowledges the captured bits and logs one count per handled IRQ. During removal, the driver masks the PIO and waits for any running handler before logging the final count for that device.

### Interrupt questions

1. Compare the module count with the increase in the sum of the per-CPU counts for `ff205000.buttons` in `/proc/interrupts`, measured over the same interval. We expect them to agree when every delivered IRQ contains a button event. A single handler invocation can report both button bits and still add just one to the count.
2. A mechanical contact can bounce and produce several falling edges for one press. A hardware filter can wait for the input to stay stable for a set time. A software debouncer can acknowledge each hardware IRQ and accept only one press per button within a short interval, or check the stable state later in deferred work.
3. If the handler leaves an enabled bit set in `edgecapture`, the IRQ remains high. The GIC can keep calling the handler, flooding the log and making the system unresponsive.
4. Linux translates the device tree specifier to a Linux IRQ number before the driver requests it. Moving the PIO to line 3 of `f2h_irq0` requires rebuilding the FPGA design and updating the DTS to `interrupts = <0 43 4>`. The C driver still calls `platform_get_irq()`.
5. `remove()` runs for each bound device when it is detached, while its mapped registers and private count are still available. Module exit unregisters the driver and can trigger several device removals.

### Board verification

We transferred both modules and the updated DTB to the board and matched their SHA-256 checksums against the host copies. We backed up the previous DTB as `socfpga_cyclone5_de0_nano_soc_before_buttons.dtb`, verified that the replacement matched the filename in `extlinux.conf`, checked its checksum on the boot partition, and rebooted.

After reboot, Linux exposed the live `buttons@ff205000` node with the expected address, size and interrupt specifier. The platform device `ff205000.buttons` had no driver before we loaded the module. After loading, it bound to `button-counter` and the kernel logged `probe OK, irq 49`. Linux reported this as IRQ 49 with GIC interrupt ID 73, which is SPI 41 plus the 32 IDs reserved for SGIs and PPIs. The two CPU counts in `/proc/interrupts` were both zero before pressing the buttons.

During the button test, `dmesg` recorded six interrupts with alternating masks `0x2` and `0x1`, confirming that both inputs reached the handler. Immediately before unloading, `/proc/interrupts` showed the following counts:

```text
 49:          6          0 GIC-0  73 Level     ff205000.buttons
```

After `rmmod button_counter`, the kernel logged `final interrupt count: 6`. The module count matched the increase in the sum of the two CPU counts. The platform device lost its driver link and the IRQ entry disappeared after unloading.
