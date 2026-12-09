# TP2 — Accessing the HPS LED

In TP1, we built Linux for the DE10-Nano and ran a test program on the board. In this lab, we used that system to control the HPS LED. We started with the Linux LED driver, then accessed the GPIO registers directly. Finally, we moved the LED control into a kernel module and added a timer and a way to change its interval while it was running. [TP2 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp2.md)

## 1. User-Space Access

### Using the LED driver

Linux exposes the HPS LED as `/sys/class/leds/hps_led0/brightness`. Writing `1` turns it on and writing `0` turns it off. In our C program, `open()` opens that file in write-only mode and gives us a file descriptor. We pass that descriptor to `write()` along with the character to send. We check that it wrote one byte and then close the descriptor. The program alternates the two values for three cycles, with one second in each state. [Linux LED documentation](https://docs.kernel.org/leds/leds-class.html) · [write(2)](https://man7.org/linux/man-pages/man2/write.2.html)

<details>
<summary>Source for led_blink.c</summary>

```text
root@de10-yz:~/programs# cat led_blink.c
```

```c
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

#define BUF_SIZE 1
#define ON '1'
#define OFF '0'

static int set_led(char value)
{
    int fd = open("/sys/class/leds/hps_led0/brightness", O_WRONLY);
    if (fd == -1) {
        perror("open");
        return -1;
    }

    ssize_t written = write(fd, &value, BUF_SIZE);
    if (written == -1) {
        perror("write");
    } else if (written != 1) {
        fprintf(stderr, "Aucun octet écrit\n");
    }

    if (close(fd) == -1) {
        perror("close");
        return -1;
    }

    return written == 1 ? 0 : -1;
}

int main(void)
{
    for (int cycle = 0; cycle < 3; cycle++) {
        if (set_led(ON) == -1) {
            return 1;
        }
        sleep(1);

        if (set_led(OFF) == -1) {
            return 1;
        }
        sleep(1);
    }

    return 0;
}
```

</details>

### Finding the GPIO address

To access the LED directly, we first needed to find its pin and the address of the GPIO controller. In `socfpga_cyclone5_de0_nano_soc.dts`, the property `gpios = <&portb 24 0>` puts `hps_led0` on **pin 24 of port B**. The final zero gives it active-high polarity.

The board DTS includes `socfpga_cyclone5.dtsi` with the line below. That file in turn includes `socfpga.dtsi`, where we found the definition of `gpio1` and its child `portb`.

```dts
#include "socfpga_cyclone5.dtsi"
```

The parent node's `reg = <0xff709000 0x1000>` gives the GPIO controller's **base address of `0xFF709000`** and a register range of `0x1000` bytes. The child node's `reg = <0>` gives the port index within that controller. The board DTS enables `gpio1` with `status = "okay"`.

<details>
<summary>Device tree excerpts</summary>

```dts
	leds {
		compatible = "gpio-leds";
		led-hps0 {
			label = "hps_led0";
			gpios = <&portb 24 0>;
			linux,default-trigger = "heartbeat";
		};
	};
```

```dts
		gpio1: gpio@ff709000 {
			#address-cells = <1>;
			#size-cells = <0>;
			compatible = "snps,dw-apb-gpio";
			reg = <0xff709000 0x1000>;
			clocks = <&l4_mp_clk>;
			resets = <&rst GPIO1_RESET>;
			status = "disabled";

			portb: gpio-controller@0 {
				compatible = "snps,dw-apb-gpio-port";
				gpio-controller;
				#gpio-cells = <2>;
				snps,nr-gpios = <29>;
				reg = <0>;
				interrupt-controller;
				#interrupt-cells = <2>;
				interrupts = <0 165 4>;
			};
		};
```

</details>

### Mapping the registers with `mmap()`

We opened `/dev/mem` on the board and used `mmap()` to map the GPIO controller's physical address range into the C program. The returned pointer gives us access to the 32-bit registers. For port index 0, the output data register is at offset `0x00` and the direction register is at offset `0x04`. We set bit 24 in the direction register to make it an output. The program then sets and clears bit 24 in the data register, preserving the other bits. [mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html)

The first run produced no visible blinking. This part of the test remained inconclusive.

<details>
<summary>Source for led_blink_remap.c</summary>

```text
root@de10-yz:~/programs# cat led_blink_remap.c
```

```c
#define _FILE_OFFSET_BITS 64

#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <sys/mman.h>
#include <unistd.h>

#define GPIO_BASE       0xFF709000
#define GPIO_MAP_SIZE   0x1000
#define GPIO_DATA_OFF   0x00
#define GPIO_DIR_OFF    0x04
#define LED_MASK        (UINT32_C(1) << 24)
#define BLINK_COUNT     3
#define DELAY_SECONDS   1

int main(void)
{
    int fd = open("/dev/mem", O_RDWR | O_SYNC);
    if (fd == -1) {
        perror("open /dev/mem");
        return 1;
    }

    void *mapping = mmap(NULL, GPIO_MAP_SIZE, PROT_READ | PROT_WRITE,
                         MAP_SHARED, fd, GPIO_BASE);
    if (mapping == MAP_FAILED) {
        perror("mmap");
        close(fd);
        return 1;
    }

    volatile uint32_t *gpio = mapping;
    volatile uint32_t *data = gpio + GPIO_DATA_OFF / sizeof(*gpio);
    volatile uint32_t *direction = gpio + GPIO_DIR_OFF / sizeof(*gpio);

    *direction |= LED_MASK;

    for (int i = 0; i < BLINK_COUNT; i++) {
        *data |= LED_MASK;
        sleep(DELAY_SECONDS);
        *data &= ~LED_MASK;
        sleep(DELAY_SECONDS);
    }

    int status = 0;
    if (munmap(mapping, GPIO_MAP_SIZE) == -1) {
        perror("munmap");
        status = 1;
    }
    if (close(fd) == -1) {
        perror("close");
        status = 1;
    }
    return status;
}
```

</details>

## 2. Kernel Module

### Checking the build and load steps

We cross-compiled a small module on the PC using the ARM toolchain and the `linux-socfpga` build from TP1. In the module's Makefile, we pointed `KERNEL_SOURCE` to that build and passed `CFLAGS_MODULE=-fno-pic` as required by the lab. The first build used the internal name `module`, which conflicted with an entry in the board's kernel. We rebuilt it as `tp2_led_test`. [Linux Kbuild documentation](https://docs.kernel.org/kbuild/modules.html)

On the board, the two log messages confirmed that Linux called the module's initialization and exit functions.

```text
root@de10-yz:~# insmod ./tp2_led_test.ko
[ 1824.737444] Hello world!
root@de10-yz:~# rmmod tp2_led_test
[ 1830.240140] Bye bye...
```

### Controlling the LED with `ioremap()`

Once we could load and unload the test module, we used `ioremap()` to map the same physical GPIO address into kernel memory. The required header is `<linux/io.h>`. It also provides `readl()` and `writel()` for accessing the registers and `iounmap()` for releasing the mapping. [Linux device I/O documentation](https://docs.kernel.org/driver-api/device-io.html)

We disabled the LED's `heartbeat` trigger so it would leave control to the module. The module sets the pin as an output and turns the LED on at load time. At unload time it clears bit 24 and releases the mapping. On the board, `dmesg` reported bit 24 as `1` after loading and `0` after unloading.

<details>
<summary>Module source with ioremap</summary>

```text
cat module.c
```

```c
#include <linux/bits.h>
#include <linux/errno.h>
#include <linux/init.h>
#include <linux/io.h>
#include <linux/module.h>

#define GPIO_BASE       0xff709000
#define GPIO_SIZE       0x1000
#define GPIO_DATA       0x00
#define GPIO_DIRECTION  0x04
#define LED_MASK        BIT(24)

static void __iomem *gpio;

static void set_led(bool on)
{
        u32 data = readl(gpio + GPIO_DATA);

        if (on)
                data |= LED_MASK;
        else
                data &= ~LED_MASK;

        writel(data, gpio + GPIO_DATA);
        pr_info("tp2_led_test: GPIO bit 24 = %u\n",
                (unsigned int)!!(readl(gpio + GPIO_DATA) & LED_MASK));
}

static int __init le_module_init(void)
{
        gpio = ioremap(GPIO_BASE, GPIO_SIZE);
        if (!gpio)
                return -ENOMEM;

        writel(readl(gpio + GPIO_DIRECTION) | LED_MASK, gpio + GPIO_DIRECTION);
        set_led(true);
        return 0;
}

static void __exit le_module_exit(void)
{
        set_led(false);
        iounmap(gpio);
}

module_init(le_module_init);
module_exit(le_module_exit);

MODULE_AUTHOR("Quelqu'un");
MODULE_DESCRIPTION("HPS LED control using ioremap");
MODULE_LICENSE("GPL");
```

</details>

### Adding a software timer

We added a timer to invert the LED's bit every 500 ms. `timer_setup()` registers the callback, and each call to the callback uses `mod_timer()` to schedule the next change. At unload time, we call `timer_shutdown_sync()` before turning the LED off and releasing the GPIO mapping. It waits for any running callback and prevents the timer from being armed again. [Linux timer documentation](https://docs.kernel.org/driver-api/basics.html#c.timer_shutdown_sync)

On the board, the GPIO alternated between high and low while the module was loaded. After `rmmod`, it was low immediately and stayed low in the later readings.

<details>
<summary>Module source with the software timer</summary>

```text
🖎  cat module.c
```

```c
#include <linux/bits.h>
#include <linux/errno.h>
#include <linux/init.h>
#include <linux/io.h>
#include <linux/jiffies.h>
#include <linux/module.h>
#include <linux/timer.h>

#define GPIO_BASE       0xff709000
#define GPIO_SIZE       0x1000
#define GPIO_DATA       0x00
#define GPIO_DIRECTION  0x04
#define LED_MASK        BIT(24)
#define BLINK_INTERVAL_MS       500

static void __iomem *gpio;
static struct timer_list led_timer;

static void set_led(bool on)
{
        u32 data = readl(gpio + GPIO_DATA);

        if (on)
                data |= LED_MASK;
        else
                data &= ~LED_MASK;

        writel(data, gpio + GPIO_DATA);
        pr_info("tp2_led_test: GPIO bit 24 = %u\n",
                (unsigned int)!!(readl(gpio + GPIO_DATA) & LED_MASK));
}

static void blink_led(struct timer_list *timer)
{
        u32 data = readl(gpio + GPIO_DATA);

        writel(data ^ LED_MASK, gpio + GPIO_DATA);
        mod_timer(timer, jiffies + msecs_to_jiffies(BLINK_INTERVAL_MS));
}

static int __init le_module_init(void)
{
        gpio = ioremap(GPIO_BASE, GPIO_SIZE);
        if (!gpio)
                return -ENOMEM;

        writel(readl(gpio + GPIO_DIRECTION) | LED_MASK, gpio + GPIO_DIRECTION);
        set_led(true);
        timer_setup(&led_timer, blink_led, 0);
        mod_timer(&led_timer, jiffies + msecs_to_jiffies(BLINK_INTERVAL_MS));
        return 0;
}

static void __exit le_module_exit(void)
{
        timer_shutdown_sync(&led_timer);
        set_led(false);
        iounmap(gpio);
}

module_init(le_module_init);
module_exit(le_module_exit);

MODULE_AUTHOR("Quelqu'un");
MODULE_DESCRIPTION("HPS LED blinking using ioremap and a software timer");
MODULE_LICENSE("GPL");
```

</details>

### Changing the Blink Interval Through `/proc`

In the previous step, the timer toggled the LED every 500 ms. We added `/proc/blink_period` so we could change that delay while the module was running. At load time, `proc_create()` creates the file and connects it to our read and write functions. The `proc_name` parameter lets us give the file a different name.

```c
static char *proc_name = "blink_period";
module_param(proc_name, charp, 0444);
```

When we write to the file, the module copies the text from user space and converts it to a decimal integer with `kstrtol()`. It checks that the value is positive before saving it. The timer reads the new value the next time it rearms. On a read, `scnprintf()` formats the current delay as text, and `simple_read_from_buffer()` returns it to the caller. [Linux kernel API documentation](https://docs.kernel.org/core-api/kernel-api.html)

```c
length = scnprintf(text, sizeof(text), "%u\n",
		   READ_ONCE(blink_interval_ms));
return simple_read_from_buffer(buffer, count, offset, text, length);
```

On the DE10-Nano, we read the default value of 500 ms, wrote 200 ms, and read it back. The measured GPIO transitions were 203–223 ms apart. This value sets the delay between two changes of state, so a full blink cycle at 200 ms takes about 400 ms. We also checked that `0`, `-5`, and `abc` were rejected.

Loading the module with `proc_name=tp2_led_period` created `/proc/tp2_led_period`. On unload, `proc_remove()` removes the file before the timer shuts down. We checked that the file disappeared and the GPIO stayed low.

For the demonstration, we can load the module with a custom name and write the new interval on the board.

```bash
insmod /root/tp2_led_procfs.ko proc_name=tp2_led_period
echo 200 > /proc/tp2_led_period
rmmod tp2_led_test
```
