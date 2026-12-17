# TP3 — Custom FPGA IP and Interrupts

In this lab, we configured the Cyclone V FPGA from the microSD card at boot, enabled the HPS–FPGA bridges in Linux, integrated a custom Avalon-MM LED peripheral into the GHRD, and wrote two platform drivers: one for the custom LED IP and one to count push-button interrupts from `button_pio` ([TP3 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp3.md)).

## 1. First FPGA bitstream (`blink`)

We created a Quartus project for the Cyclone V `5CSEBA6U23I7` with the provided `blink` VHDL entity, assigned the clock, key, and LED pins in `blink.qsf`, compiled the design, and converted the `.sof` to `blink.rbf`.

The VHDL rotates a single lit LED across all 8 FPGA LEDs every `10,000,000` cycles (~0.2 s at 50 MHz), and `KEY0` resets the pattern back to `LED0`. Because U-Boot was configured in TP1 to load `soc_system.rbf` from the FAT boot partition, we copied `blink.rbf` as `/mnt/soc_system.rbf` on `/dev/mmcblk0p1` and rebooted to verify automatic FPGA configuration.

## 2. Enabling the FPGA bridges

Before accessing FPGA peripherals from Linux, we enabled the four HPS–FPGA bridges in the board device tree.

The four bridge nodes are initially defined under `/soc` in `arch/arm/boot/dts/intel/socfpga/socfpga.dtsi` (included by `socfpga_cyclone5_de0_nano_soc.dts` via `socfpga_cyclone5.dtsi`):

| Label | Node in `socfpga.dtsi` | Bridge |
| --- | --- | --- |
| `fpga_bridge0` | `fpga_bridge@ff400000` | Lightweight HPS-to-FPGA (`lwhps2fpga`) |
| `fpga_bridge1` | `fpga_bridge@ff500000` | HPS-to-FPGA (`hps2fpga`) |
| `fpga_bridge2` | `fpga-bridge@ff600000` | FPGA-to-HPS (`fpga2hps`) |
| `fpga_bridge3` | `fpga-bridge@ffc25080` | FPGA-to-SDRAM (`fpga2sdram`) |

We backed up `socfpga_cyclone5_de0_nano_soc.dts` as `socfpga_cyclone5_de0_nano_soc_orig.dts` and appended overrides for `&fpga_bridge0` through `&fpga_bridge3` setting `status = "okay"` and `bridge-enable = <1>` (keeping all register, clock, and reset definitions from `socfpga.dtsi`).

We compiled the DTB with `make ARCH=arm dtbs`, backed up the previous DTB on `/dev/mmcblk0p1`, installed the new `socfpga_cyclone5_de0_nano_soc.dtb`, and rebooted. After reboot, checking `/sys/class/fpga_bridge/*/state` confirmed all four bridges were active:

```text
br0 (lwhps2fpga): enabled
br1 (hps2fpga): enabled
br2 (fpga2hps): enabled
br3 (fpga2sdram): enabled
```

## 3. Integrating `custom_leds` into the GHRD

Starting from the DE10-Nano GHRD, we opened `soc_system.qsys` in Platform Designer, removed `led_pio`, created our custom Avalon-MM slave component `custom_leds` from `custom_leds.vhd`, and connected it to the lightweight HPS-to-FPGA bridge. Register 0 stores the lower 8 bits on write and returns them (zero-extended to 32 bits) on read. In the top-level Verilog (`DE10_NANO_SoC_GHRD.v`), we connected `.custom_leds_0_leds_new_signal(custom_leds_out)` to an 8-bit wire, then routed `custom_leds_out[6:0]` to `fpga_led_internal[6:0]` and `LED[7:1]`, leaving `LED[0]` driven independently by the heartbeat logic.

After compiling the Quartus project, converting to `.rbf`, and installing it as `soc_system.rbf`, FPGA `LED0` blinked on reboot.

Looking at `DE10_NANO_SoC_GHRD.v`, that heartbeat blink comes from the `always` block starting at line 253: a counter clocked by `fpga_clk_50` counts up to `24,999,999` (25 million cycles = 0.5 s at 50 MHz), resets to 0, and toggles `led_level` (1 s full period). Line 267 (`assign LED[0] = led_level;`) routes that signal directly to `LED0`, while `fpga_led_internal[6:0]` drives `LED[7:1]`.

## 4. Quick test from Linux (`blink_leds.c`)

To test the IP from user space over `/dev/mem`, we generated `hps_0.h` from `soc_system.sopcinfo`:

```bash
sopc-create-header-files soc_system.sopcinfo --single hps_0.h --module hps_0
cp hps_0.h ../hps_fpga/hps_0.h
```

`hps_0.h` puts `CUSTOM_LEDS_0_BASE` at offset `0x0` (span 8 bytes) inside the lightweight bridge window (`0xFF200000`), so the physical address is `0xFF200000`. We cross-compiled `blink_leds.c`, copied it to the board, and ran `/root/blink_leds 3` while reading back the register:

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

All 3 blink cycles succeeded, confirming the HPS can read and write the custom IP through the lightweight bridge.

## 5. Describing `custom_leds` in the device tree

We added the `embeddedsw.dts.*` assignments to `custom_leds_hw.tcl` and regenerated the Platform Designer HDL. We then generated the Qsys headers (`qsys_headers/soc_system.h`) with `sopc-create-header-files`, and the intermediate `soc_system.dts` with `sopc2dts` from SoC EDS 20.1.

The lightweight bridge peripherals reported in `qsys_headers/soc_system.h` are:

| Peripheral | Base address | Span |
| --- | ---: | ---: |
| `CUSTOM_LEDS_0` | `0xff200000` | 8 bytes |
| `SYSID_QSYS` | `0xff201000` | 8 bytes |
| `JTAG_UART` | `0xff202000` | 8 bytes |
| `DIPSW_PIO` | `0xff204000` | 16 bytes |
| `BUTTON_PIO` | `0xff205000` | 16 bytes |
| `ILC` | `0xff230000` | 256 bytes |

In `soc_system.dts`, `sopc2dts` outputs `reg = <0x00000001 0x00000000 0x00000008>` (2 address cells). Since the Linux kernel's `/soc` bus in `socfpga.dtsi` uses 1 address cell and 1 size cell, we used the ARM physical address `0xff200000` from `soc_system.h` and added the node inside `/ { soc { ... }; };` in `socfpga_cyclone5_de0_nano_soc.dts`:

```dts
custom_leds_0: leds@ff200000 {
	compatible = "nca,custom-leds";
	reg = <0xff200000 0x8>;
};
```

After rebuilding and installing the DTB and rebooting, the node appeared under `/sys/firmware/devicetree/base/soc/leds@ff200000` with `compatible = "nca,custom-leds"` and `reg = <0xff200000 0x8>`, and all four bridges stayed enabled.

## 6. Linux platform driver (`driver_leds`)

We built `emb/driver_leds/driver_leds.c` against the board's `linux-socfpga` tree:

```bash
cd emb/driver_leds
export ARCH=arm
export CROSS_COMPILE="$PWD/../arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf/bin/arm-none-linux-gnueabihf-"
make
```

When loaded, the driver matches `nca,custom-leds`, maps the register range with `devm_platform_ioremap_resource()`, writes `0xff` to turn on FPGA LEDs 1–7, and creates `/dev/custom_leds`. Writing a decimal or hex value (0–255) updates the register, and reading returns the stored value in hex.

On the board, `insmod driver_leds.ko` logged `leds_probe`, bound `ff200000.leds`, and created `/dev/custom_leds`. Testing with two complementary bit patterns worked as expected:

| Value written | Value read back |
| --- | --- |
| `0xAA` | `0xaa` |
| `85` | `0x55` |

On `rmmod driver_leds`, the driver cleared the register, removed `/dev/custom_leds`, and logged `leds_remove`.

## 7. Push-button interrupt counter (`button_counter`)

### Hardware and device tree

The GHRD already includes `button_pio`, an input-only Altera PIO wired to the active-low `KEY0` and `KEY1` buttons and configured to capture falling edges. It has four 32-bit registers (16 bytes total):

| Offset | Register | Role |
| ---: | --- | --- |
| `0x0` | `data` | Current button levels |
| `0x4` | `direction` | Unused (input-only PIO) |
| `0x8` | `interruptmask` | Enables IRQs per button bit |
| `0xc` | `edgecapture` | Latches falling edges; writing `1` to a bit clears it |

- **In `soc_system.qsys`**: `button_pio.irq` is connected to line **1** of `hps_0.f2h_irq0` (as well as the `ILC`). Since `f2h_irq0` maps to GIC SPI numbers 40–71, line 1 corresponds to **SPI 41**.
- **In `soc_system.dts`**: `button_pio` appears with encoded child bus address `0x100005000`, size `0x10`, and `interrupts = <0 41 1>`.
- **Address in the Linux DTS**: `0xff205000` is **not** literally the same value as `0x100005000` in `soc_system.dts`. In the generated tree, the parent bridge `ranges` entry `<0x00000001 0x00005000 0xff205000 0x00000010>` explicitly maps the two child address cells (`0x1` and register offset `0x5000`) to the ARM physical address `0xff205000` and span `0x10` (matching `qsys_headers/soc_system.h`).

We added the node inside `/ { soc { ... }; };` in `socfpga_cyclone5_de0_nano_soc.dts`:

```dts
button_counter: buttons@ff205000 {
	compatible = "nca,button-counter";
	reg = <0xff205000 0x10>;
	interrupts = <0 41 4>;
};
```

- `reg = <0xff205000 0x10>`: physical base address and register span in bytes.
- `interrupts = <0 41 4>`: `0` = SPI (Shared Peripheral Interrupt), `41` = SPI number, `4` = active-high level trigger at the GIC. Even though the button triggers a falling edge at the pin, `button_pio` holds its IRQ output line high until `edgecapture` is acknowledged, so the GIC sees a level-triggered signal.
- **Why not `altr,pio-1.0`?** Because the built-in `gpio-altera` driver (`drivers/gpio/gpio-altera.c`) already claims `altr,pio-1.0`. Using our own compatible string (`nca,button-counter`) ensures Linux binds the device to our module instead.

### Driver implementation and board test

We wrote `emb/button_counter/button_counter.c` from scratch. In `probe()`, it maps the PIO registers, retrieves the virtual Linux IRQ number with `platform_get_irq()`, masks and clears any pending edges, registers the IRQ handler with `devm_request_irq()`, and only then enables `BUTTONS_MASK` (`0x3`) in `PIO_IRQ_MASK`. In `remove()`, it masks the PIO, frees the IRQ (waiting for any running handler to finish), clears `edgecapture`, and logs the final count.

<details>
<summary>Source for emb/button_counter/button_counter.c</summary>

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/interrupt.h>
#include <linux/io.h>
#include <linux/mod_devicetable.h>
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/slab.h>

#define PIO_IRQ_MASK		0x8
#define PIO_EDGE_CAPTURE	0xc
#define BUTTONS_MASK		0x3

struct button_counter_dev {
	void __iomem *regs;
	int irq;
	unsigned int count;
};

static irqreturn_t button_counter_irq(int irq, void *data)
{
	struct button_counter_dev *dev = data;
	u32 edges = ioread32(dev->regs + PIO_EDGE_CAPTURE) & BUTTONS_MASK;

	if (!edges)
		return IRQ_NONE;

	iowrite32(edges, dev->regs + PIO_EDGE_CAPTURE);
	dev->count++;
	pr_info("button_counter: interrupt %u (buttons 0x%x)\n",
		dev->count, edges);
	return IRQ_HANDLED;
}

static int button_counter_probe(struct platform_device *pdev)
{
	struct button_counter_dev *dev;
	int ret;

	dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
	if (!dev)
		return -ENOMEM;

	dev->regs = devm_platform_ioremap_resource(pdev, 0);
	if (IS_ERR(dev->regs))
		return PTR_ERR(dev->regs);

	dev->irq = platform_get_irq(pdev, 0);
	if (dev->irq < 0)
		return dev->irq;

	iowrite32(0, dev->regs + PIO_IRQ_MASK);
	iowrite32(BUTTONS_MASK, dev->regs + PIO_EDGE_CAPTURE);

	ret = devm_request_irq(&pdev->dev, dev->irq, button_counter_irq, 0,
			       dev_name(&pdev->dev), dev);
	if (ret)
		return dev_err_probe(&pdev->dev, ret, "cannot request IRQ\n");

	platform_set_drvdata(pdev, dev);
	dev_info(&pdev->dev, "probe OK, irq %d\n", dev->irq);
	iowrite32(BUTTONS_MASK, dev->regs + PIO_IRQ_MASK);
	return 0;
}

static void button_counter_remove(struct platform_device *pdev)
{
	struct button_counter_dev *dev = platform_get_drvdata(pdev);

	iowrite32(0, dev->regs + PIO_IRQ_MASK);
	/* Wait for any running handler before reading its final count. */
	devm_free_irq(&pdev->dev, dev->irq, dev);
	iowrite32(BUTTONS_MASK, dev->regs + PIO_EDGE_CAPTURE);
	dev_info(&pdev->dev, "final interrupt count: %u\n", dev->count);
}

static const struct of_device_id button_counter_of_match[] = {
	{ .compatible = "nca,button-counter" },
	{ }
};
MODULE_DEVICE_TABLE(of, button_counter_of_match);

static struct platform_driver button_counter_driver = {
	.probe = button_counter_probe,
	.remove = button_counter_remove,
	.driver = {
		.name = "button-counter",
		.of_match_table = button_counter_of_match,
	},
};
module_platform_driver(button_counter_driver);

MODULE_DESCRIPTION("DE10-Nano FPGA button interrupt counter");
MODULE_LICENSE("GPL");
```

</details>

After installing the updated DTB and rebooting, `ff205000.buttons` appeared under `/sys/bus/platform/devices/` with no driver attached. Loading `button_counter.ko` bound it and logged `probe OK, irq 49` (GIC interrupt ID 73 = 32 reserved SGI/PPI IDs + SPI 41).

During the button test, we recorded six interrupts with alternating `0x2` and `0x1` masks, confirming both inputs reached the handler. Right before unloading, `/proc/interrupts` showed:

```text
 49:          6          0 GIC-0  73 Level     ff205000.buttons
```

On `rmmod button_counter`, `dmesg` logged `final interrupt count: 6`, and the IRQ entry disappeared from `/proc/interrupts`.

### Answers to the interrupt questions

1. **Module counter vs `/proc/interrupts`**: They matched exactly — the module logged `final interrupt count: 6`, and `/proc/interrupts` showed `6` on CPU0 and `0` on CPU1 (total 6). They agree as long as every IRQ handled corresponds to a valid button edge (note that if both buttons triggered within the same handler call, it would still increment the counter by 1).
2. **Multiple counts on a single press (bouncing)**: We did not record an exact count of physical button presses during the test, so this is a general explanation: a mechanical push-button contact can physically bounce for a few milliseconds when pressed, producing several falling edges instead of one clean transition. (Note that our GHRD top-level Verilog already applies about 1 ms of FPGA debounce before `button_pio`.)
   - *Hardware fix*: add an RC low-pass filter / Schmitt trigger or an FPGA debouncer that waits for the input to stay stable for a fixed duration (e.g., 10–20 ms) before propagating the edge.
   - *Software fix*: still acknowledge the hardware IRQ immediately, but ignore further events from the same button for a short debounce window (using `jiffies` or a timer / delayed work).
3. **Forgetting to acknowledge `edgecapture`**: Because the PIO keeps its IRQ line asserted as long as an unmasked bit in `edgecapture` stays at `1`, the GIC immediately re-triggers the handler as soon as it returns. This can cause an interrupt storm that floods `dmesg` and makes the system unresponsive.
4. **Why IRQ 41 is not hardcoded in the driver**: Hardware wiring belongs in the device tree, not in the C code. Linux parses `interrupts` from the DTB and translates it into a virtual IRQ number returned by `platform_get_irq()`. If `button_pio` were moved to line 3 of `f2h_irq0`, we would rebuild the FPGA design and change the DTS to `interrupts = <0 43 4>` (40 + 3), without modifying a single line of `button_counter.c`.
5. **Why the final count is printed in `remove()` instead of `module_exit`**: A platform driver can manage multiple device instances, each with its own `struct button_counter_dev` and counter. `remove()` is called per device while its private data and mapped registers are still valid; `module_exit` only unregisters the driver itself (which triggers `remove()` for each bound device).
