# ENSEA SoC-FPGA Labs

We built an embedded Linux system on the DE10-Nano Rev. E and used its Cyclone V SoC to explore how software on the ARM processor communicates with FPGA logic. The four labs progress from booting Linux and controlling an LED to integrating custom hardware and building a two-player Breakout game.

In the final project, two rotary encoders control the paddles. The C game runs on Linux, while the FPGA draws the scene with a VHDL sprite renderer and sends it over HDMI. A frame interrupt synchronizes updates between the two.

## Lab reports

| Lab | What we built |
| --- | --- |
| [TP1 — System Setup](system_setup.md) | Cross-compiled U-Boot and Linux, assembled a Debian root filesystem, and booted the board from microSD. |
| [TP2 — Accessing the HPS LED](LED_access.md) | Controlled the LED through sysfs, memory-mapped GPIO registers, and a Linux kernel module. |
| [TP3 — Custom FPGA IP and Interrupts](custom_IP.md) | Integrated an Avalon-MM LED peripheral, wrote its Linux driver, and handled push-button interrupts. |
| [TP4 — Synthesis Project](synthesis_project.md) | Combined the encoder inputs, Linux drivers, and HDMI sprite renderer into a two-player game. |
