# ENSEA SoC-FPGA Labs

We built an embedded Linux system on the DE10-Nano Rev. E and used its Cyclone V SoC to explore how software on the ARM processor communicates with FPGA logic. The four labs progress from booting Linux and controlling an LED to integrating custom hardware and building a Breakout game with two modes.

In the final project, two rotary encoders control the paddles. The C game runs on Linux, while the FPGA draws the scene with a VHDL sprite renderer and sends it over HDMI. A frame interrupt synchronizes updates between the two.

## Lab reports

| Lab | What we built |
| --- | --- |
| [TP1 — System Setup](system_setup.md) | Cross-compiled U-Boot and Linux, assembled a Debian root filesystem, and booted the board from microSD. |
| [TP2 — Accessing the HPS LED](LED_access.md) | Controlled the LED through sysfs, memory-mapped GPIO registers, and a Linux kernel module. |
| [TP3 — Custom FPGA IP and Interrupts](custom_IP.md) | Integrated an Avalon-MM LED peripheral, wrote its Linux driver, and handled push-button interrupts. |
| [TP4 — Synthesis Project](synthesis_project.md) | Combined encoder inputs, Linux drivers, and an HDMI sprite renderer into DUO and SOLO Breakout. |

## Gameplay videos

### DUO preview

![Five seconds of DUO gameplay with two paddles and two balls](videos/duo-game-preview.gif)

[Full DUO gameplay demo](videos/duo_game_demo.mp4) · 19 seconds

### SOLO preview

![Five seconds of SOLO gameplay with cannons, falling bricks, and a bonus ball](videos/solo-game-preview.gif)

[Full SOLO gameplay demo](videos/solo_game_demo.mp4) · 45 seconds

## Game rules

At the mode menu, turn the **left encoder for DUO** or the **right encoder for SOLO**. Turn either encoder on the result screen to return to the menu. Press **KEY0 and KEY1 together** on the DE10-Nano to leave a game in progress.

In both modes, the part of the paddle that hits the ball determines its direction. All balls move at the same speed. The meter advances on every paddle return, and every third return raises the shared speed.

### DUO

![DUO gameplay with two paddles, two balls, and a shared brick field](assets/tp4/duo-hdmi.png)

*DUO on the DE10-Nano HDMI output.*

- The left encoder controls the cyan paddle at the bottom. The right encoder controls the amber paddle at the top. Each player starts with three lives, and the two balls serve from opposite sides.
- Bricks score for the ball's color, whoever returned it. Regular bricks are worth 1 point, gold bricks are worth 2, and purple shields take two hits.
- Missing either ball costs one life. The match lasts a single round. If one player runs out of lives, the other wins. If the brick field is cleared, the higher score wins. Equal scores when the field is cleared or both players losing their last life on the same frame produce a draw.

### SOLO

![SOLO gameplay with a countdown, a single paddle, cannons, and falling bricks](assets/tp4/solo-hdmi.png)

*SOLO on the DE10-Nano HDMI output.*

Either encoder moves the bottom paddle. You start with three lives and win by surviving **45 seconds** or breaking a legendary brick. A missile or a falling brick hitting the paddle costs a life. If all active balls are lost and no bonus ball is in reserve, you also lose a life.

| Spawn | Effect | Chance before the final phase |
| --- | --- | ---: |
| Regular brick | 1 point | 14.5% |
| Gold brick | 2 points | 12% |
| Green bonus brick | Adds a ball, with no points | 18% |
| Cannon | Fires missiles down through its opening. One ball hit destroys it. | 16.25% |
| Orange falling brick | Detaches after a delay. A ball can break it before or during the fall for 1 point. | 35.25% |
| Legendary brick | Ends the game with an immediate win when broken. | 4% |

The field keeps at least four breakable targets available. Before the final phase, if a cannon or falling brick is rolled when its slots are full, a regular brick spawns instead. In the **final 15 seconds**, only falling bricks are added. The game schedules one every 1.5 seconds and halves the time they stay attached. If the falling-brick slots are full, the next scheduled brick waits for a slot to open.
