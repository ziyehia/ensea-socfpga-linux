# TP4 — Two-player FPGA breakout

For the synthesis project, we started from a separate copy of the Rev. E DE10-Nano reference design in `emb/tp4` ([TP4 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp4.md) · [Provided HDL](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/tree/main/tp/assets)). We integrated the provided encoder, HDMI timing, ADV7513 configuration, and I²C blocks, then wrote a VHDL sprite renderer (`tp4_sprites.vhd`), its Linux platform drivers (`encoder_tp4.ko`, `sprites_tp4.ko`), and a two-player breakout game in C driven by the two rotary encoders.

## Step 1 — Reading the encoders

We added two instances of `encoder_avalon` in Platform Designer on the lightweight HPS-to-FPGA bridge. Each exposes a single read-only 32-bit Avalon register that returns the signed motion delta accumulated since the last read and resets the counter to zero.

| Linux device | TELECRAN A/B pins | Physical base | Span |
| --- | --- | ---: | ---: |
| `/dev/encoder0` | `AF27`, `AF28` | `0xff206000` | 4 bytes |
| `/dev/encoder1` | `AA26`, `AA13` | `0xff207000` | 4 bytes |

In `socfpga_cyclone5_de0_nano_soc_tp4.dts`, we declared both nodes with `compatible = "nca,quadrature-encoder"` and added the `encoder0` and `encoder1` aliases. A single driver (`emb/tp4/driver/encoder_tp4.ko`) probes both instances with separate register mappings and private state. The first nonempty `read()` after opening either device captures and clears the hardware accumulator. The driver caches the signed decimal sample for partial reads. After EOF, the caller opens the device again for the next sample.

In simulation, rotating the two encoders in opposite directions produced `+4` and `-4`, reading encoder 0 cleared only its own accumulator, and glitches shorter than the debounce window were ignored.

On the DE10-Nano, both platform devices bound to `encoder_tp4.ko` and created `/dev/encoder0` and `/dev/encoder1`. Turning the knobs produced samples such as `25, 0` and `-7, 0` for the first encoder, `0, 16` when turning only the second knob, and `0, 0` on repeated reads while both knobs were idle.

## Step 2 — Standalone HDMI pattern

To validate the video pipeline before adding sprites, we first built a standalone 720p60 test pattern on the FPGA.

A PLL generates the 74.25 MHz pixel clock from the board's 50 MHz clock (Quartus reported 74.27 MHz for the fitted PLL). The timing generator outputs a 1280 × 720 active area inside a 1650 × 750 total frame. Because the RGB pattern is registered, we set the timing generator's pixel latency to 1 cycle so `RGB`, `HS`, `VS`, and `DE` stay aligned.

At 50 MHz, the ADV7513 configuration block initializes the HDMI transmitter over I²C (32 register writes, selecting AVI video code 4 for 720p60). Both the video timing and I²C configuration circuits are released from reset in their respective clock domains once the PLL locks.

Before programming the board, GHDL verified every pixel, blanking interval, and sync signal over a full frame, and a separate testbench with a mock I²C slave confirmed all 32 configuration writes.

After compiling in Quartus (positive timing slack), converting to `.rbf`, backing up the TP3 boot files, and rebooting with the TP4 bitstream and DTB, VLC displayed the expected two rows of four color fields inside a thin white border over our USB HDMI capture adapter (1280 × 720 MJPEG at 60 fps).

![VLC snapshot of the DE10-Nano HDMI test pattern with eight color fields and a white border](assets/tp4/hdmi-vlc.png)

*Figure 1. Standalone 720p60 HDMI test pattern captured in VLC from the DE10-Nano.*

## Step 3 — Sprite renderer

We wrote the TP4 top level (`tp4.vhd`), HDMI wrapper (`tp4_hdmi.vhd`), sprite renderer (`tp4_sprites.vhd`), and testbenches in VHDL.

The sprite peripheral sits at ARM physical address `0xff208000` with a 2 KiB (`0x800`) Avalon window. The first 1 KiB holds a table of 64 sprite slots, each occupying four 32-bit words (16 bytes):

- **Word 0 (origin)**: `Y` in bits `[31:16]`, `X` in bits `[15:0]` (unsigned 16-bit).
- **Word 1 (extent)**: `height` in bits `[31:16]`, `width` in bits `[15:0]` (unsigned 16-bit). A width or height of 0 hides the sprite.
- **Word 2 (color)**: 24-bit RGB in bits `[23:0]`.
- **Word 3**: reserved.

When two sprites overlap, the lower slot index has priority and draws on top.

| Offset | Control register | Use |
| ---: | --- | --- |
| `0x400` | `COMMIT` | Write `1` to request a copy of the staging table at the next vertical blanking interval |
| `0x404` | `STATUS` | Bit 0 is `1` while the staging table is frozen for copy |
| `0x408` | `IRQ_STATUS` | Read pending bit or write `1` to acknowledge |
| `0x40c` | `IRQ_ENABLE` | Bit 0 enables IRQ delivery to the HPS |
| `0x410` | `FRAME_COUNT` | Hardware counter of vertical blanking events |

Linux writes into a staging RAM on the 50 MHz Avalon clock. Writing `1` to `COMMIT` freezes writes to the staging table until the pixel-clock domain copies it through the dual-clock memory at the start of vertical blanking. Two-flip-flop synchronizers pass the commit request and acknowledgement across the clock boundary. During the copy, the pixel domain precomputes clipped rectangle bounds and finishes before active video resumes. Pixel selection runs in a two-cycle pipeline, matched by a two-cycle delay on `HS`, `VS`, and `DE` in the timing generator.

At each vertical blanking start, a separate synchronized frame event increments `FRAME_COUNT` in the Avalon domain and asserts a level-sensitive interrupt until Linux acknowledges it. In Platform Designer, this IRQ is wired to line 3 of `f2h_irq0`, which maps to GIC SPI 43 (`40 + 3`).

<details>
<summary>TP4 device tree additions (socfpga_cyclone5_de0_nano_soc_tp4.dts)</summary>

```dts
#include "socfpga_cyclone5_de0_nano_soc.dts"

/ {
	aliases {
		encoder0 = &encoder0;
		encoder1 = &encoder1;
	};

	soc {
		encoder0: encoder@ff206000 {
			compatible = "nca,quadrature-encoder";
			reg = <0xff206000 0x4>;
		};

		encoder1: encoder@ff207000 {
			compatible = "nca,quadrature-encoder";
			reg = <0xff207000 0x4>;
		};

		game@ff208000 {
			compatible = "nca,tp4-sprites";
			reg = <0xff208000 0x800>;
			interrupts = <0 43 4>;
		};
	};
};
```

</details>

In GHDL simulation, the renderer testbench verified sprite placement and sizing, screen-edge clipping, overlap priority, slot 63, frame-boundary commits, write-protection while a commit is pending, and level-IRQ deassertion on acknowledge. A combined video simulation confirmed that a committed sprite appeared at the expected pixel coordinates on the following frame with `RGB` and `DE` aligned.

## Step 4 — Two-player breakout

The Linux driver (`emb/tp4/driver/sprites_tp4.ko`) exposes `/dev/tp4_game`. Its IRQ handler clears `IRQ_STATUS`, reads back the register to flush the acknowledge, reads the hardware frame count into the driver's state, and wakes waiting readers.

Each call to `open()` creates its own `last_seen` frame state.

- Blocking `read()` sleeps in `wait_event_interruptible()` until a newer frame arrives and returns the 32-bit frame number.
- Nonblocking `read()` (`O_NONBLOCK`) returns `-EAGAIN` when no new frame is available yet, and `poll()` reports readability as soon as the counter advances.
- If user space falls behind, the returned frame number jumps by more than 1, allowing the game to count missed frames.

Each frame, the user-space game (`emb/tp4/game/breakout.c`) reads the frame number from `/dev/tp4_game`, reads both encoder deltas, updates paddles, balls, and brick collisions, writes the updated sprite table with `pwrite()`, and triggers `COMMIT`.

After building the final Quartus bitstream (positive setup and hold slack on both the 50 MHz Avalon and pixel clocks) and booting with the TP4 bitstream and DTB, Linux registered `/dev/tp4_game` on virtual IRQ 49 (GIC hardware ID 75 = 32 reserved SGI/PPI IDs + SPI 43). Our on-board diagnostic verified `EAGAIN` on empty nonblocking reads, `poll()` wakeups on new frames, missed-frame detection with an intentionally slow reader (2 skipped frames), and rejection of out-of-range sprite writes.

### Gameplay and final result

Once the initial version was running over HDMI on the board (Figure 2), we refined the visuals and rules for the final two-ball version (Figure 3).

- The left encoder controls the cyan paddle at the bottom, and the right encoder controls the amber paddle at the top. Turning either knob starts the serve countdown.
- Each round starts with two balls, one heading towards each player. Points go to the player whose color matches the ball. A regular brick is worth one point, a gold brick is worth two, and a purple shield takes two hits to break.
- Missing either ball costs one of the player's three lives. A round ends when a player loses all lives or the brick field is cleared. If the players clear the field, the higher score wins the round. The result stays visible until either player turns a knob to continue. The first player to win two rounds wins the match.

The final ARM build passed the automated checks for knob start and resume, color-based scoring, the 64-sprite limit, and 12,000 simulated frames. This sample from live play on the DE10-Nano shows movement on both encoders and zero missed frames.

```text
frame=361681 score=5:7 paddles=512:704 motion=3555:2735 misses=0
```

![VLC HDMI capture of the breakout game running on the DE10-Nano](assets/tp4/breakout-terminal-vlc.png)

*Figure 2. Live HDMI capture of the earlier single-ball version during board testing.*

![Final two-ball game showing cyan and amber paddles, scores, life indicators and the brick field](assets/tp4/breakout-final.png)

*Figure 3. Final two-ball layout rendered on the PC from the game's sprite table.*
