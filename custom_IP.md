# TP3 — Custom FPGA IP

The DE10-Nano combines an ARM processor subsystem (HPS) with programmable FPGA logic. Before adding a custom peripheral, we prepared Linux to use the bridges between the HPS and the FPGA. The lightweight HPS-to-FPGA bridge is the path we will use to reach the control registers of the custom IP from Linux. [TP3 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp3.md#activer-les-bridges-fpga)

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


arrivé à Création d'une IP Custom q10, got compile error "Error (12002): Port "led_pio_external_connection_export" does not exist in macrofunction "u0"
Error: Quartus Prime Analysis & Synthesis was unsuccessful. 1 error, 46 warnings
	Error: Peak virtual memory: 992 megabytes
	Error: Processing ended: Wed Dec  9 11:59:58 2026
	Error: Elapsed time: 00:02:27
	Error: Total CPU time (on all processors): 00:02:35
Error (293001): Quartus Prime Full Compilation was unsuccessful. 3 errors, 46 warnings
"
