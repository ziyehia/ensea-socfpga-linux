# TP2 — Accessing the HPS LED

In this lab, we controlled the HPS user LED on the DE10-Nano in several ways: first from user space through the existing Linux LED driver, then directly through its GPIO registers with `mmap()`, and finally from a kernel module using `ioremap()`, a software timer, and a `/proc` entry to adjust the blink interval on the fly ([TP2 instructions](https://github.com/lfiack/ENSEA_3ESE_socfpga_public/blob/main/tp/tp2.md)).

## 1. User-space access

### Using the Linux LED driver

The HPS LED is exposed by the kernel at `/sys/class/leds/hps_led0/brightness`. Writing `'1'` turns it on and `'0'` turns it off.

We wrote `led_blink.c` to open that sysfs file with `open(..., O_WRONLY)`, write a single character with `write()`, check that 1 byte was written, and close the descriptor. It blinks the LED for three cycles with a 1-second delay per state.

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

### Finding the GPIO address in the device tree

Before accessing the LED registers directly, we looked up its port, pin, and base address in the kernel device tree sources:

- In `socfpga_cyclone5_de0_nano_soc.dts`, the `led-hps0` node has `gpios = <&portb 24 0>;`, which means `hps_led0` is connected to **port B (`portb`), pin 24** (active-high).
- `socfpga_cyclone5_de0_nano_soc.dts` includes `socfpga.dtsi` indirectly: it has `#include "socfpga_cyclone5.dtsi"`, and `socfpga_cyclone5.dtsi` in turn includes `socfpga.dtsi`.
- In `socfpga.dtsi`, the parent controller `gpio1: gpio@ff709000` defines `reg = <0xff709000 0x1000>;` (base address **`0xFF709000`**, register span `0x1000` bytes), and its child node `portb` sets `reg = <0>;` as the port index within that controller. The board DTS enables `gpio1` with `status = "okay"`.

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

In `led_blink_remap.c`, we opened `/dev/mem` (`O_RDWR | O_SYNC`) and mapped `0x1000` bytes starting at `0xFF709000` into user space with `mmap()`. For port 0 of this GPIO controller, the output data register is at offset `0x00` and the direction register is at offset `0x04`. We set bit 24 in the direction register to configure the pin as an output, then toggled bit 24 in the data register while preserving the other bits.

The initial `mmap()` test did not visibly blink, and the cause remained inconclusive. The default `heartbeat` trigger on `hps_led0` is a plausible competing writer, though we did not repeat the `mmap()` test under controlled conditions to confirm it (we did disable the trigger before testing the kernel module later).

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

## 2. Kernel module

### Testing the build chain

We cross-compiled a minimal "Hello world" module on the host PC against the `linux-socfpga` tree from TP1, setting `KERNEL_SOURCE` and `CFLAGS_MODULE=-fno-pic` in the `Makefile`. An initial build of `module.o` failed due to a missing or mismatched build target, and we built the module as `tp2_led_test` (later, a repeat `insmod` returned `File exists` (`EEXIST`) because the module was already loaded).

Loading and unloading it on the board printed the expected init and exit messages:

```text
root@de10-yz:~# insmod ./tp2_led_test.ko
[ 1824.737444] Hello world!
root@de10-yz:~# rmmod tp2_led_test
[ 1830.240140] Bye bye...
```

### Controlling the LED with `ioremap()`

Next, we updated the module to map the GPIO controller at `0xff709000` into kernel virtual memory using `ioremap()`.

The header required for `ioremap()`, `iounmap()`, `readl()`, and `writel()` is **`<linux/io.h>`**.

Before testing, we disabled the `heartbeat` trigger on `hps_led0` so it stopped toggling the GPIO (while `gpio-leds` itself remained bound). On `insmod`, the module configures bit 24 as an output and turns the LED on; on `rmmod`, it clears bit 24 and calls `iounmap()`. In `dmesg`, bit 24 read back as `1` after loading and `0` after unloading.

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

We then added a `struct timer_list` to toggle bit 24 every 500 ms. `timer_setup()` registers the callback, and inside `blink_led()` we invert bit 24 and re-arm the timer with `mod_timer(..., jiffies + msecs_to_jiffies(BLINK_INTERVAL_MS))`.

On unload, we call `timer_shutdown_sync(&led_timer)` *before* turning the LED off and calling `iounmap(gpio)`. This guarantees that no callback is still running or re-arming itself after the mapping is freed (which would crash the kernel).

On the board, the GPIO toggled between high and low while loaded, and stayed low immediately after `rmmod`.

<details>
<summary>Module source with software timer</summary>

```text
cat module.c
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

### Changing the blink interval through `/proc`

To change the blink interval while the module is running, we added a `/proc` file created with `proc_create()` at load time and removed with `proc_remove()` on unload (before shutting down the timer). Its filename defaults to `blink_period` and can be overridden with the `proc_name` module parameter:

```c
static char *proc_name = "blink_period";
module_param(proc_name, charp, 0444);
```

- **Write handler (`period_write`)**: copies the user buffer, parses it in base 10 with `kstrtol()`, and rejects non-positive or invalid values (`0`, negative numbers, non-numeric text) before updating `blink_interval_ms`. The timer picks up the new delay on its next re-arm.
- **Read handler (`period_read`)**: formats the current value with `scnprintf()` and returns it with `simple_read_from_buffer()`.

On the DE10-Nano, we read the default value (`500`), wrote `200`, and read `200` back. The measured GPIO transitions were 203–223 ms apart (since the value sets the half-period between state changes, a full blink cycle takes ~400 ms). We also verified that writing `0`, `-5`, and `abc` returned an error without changing the interval.

Loading the module with `proc_name=tp2_led_period` created `/proc/tp2_led_period`, and unloading it removed the file and left the LED off:

```bash
insmod /root/tp2_led_procfs.ko proc_name=tp2_led_period
echo 200 > /proc/tp2_led_period
rmmod tp2_led_test
```

*(Note: we copied `tp2_led_test.ko` to the board as `tp2_led_procfs.ko` to keep the earlier build separate, so its internal module name for `rmmod` remained `tp2_led_test`.)*

<details>
<summary>Final module source with procfs (emb/module/module.c)</summary>

```c
#include <linux/bits.h>
#include <linux/compiler.h>
#include <linux/errno.h>
#include <linux/fs.h>
#include <linux/init.h>
#include <linux/io.h>
#include <linux/jiffies.h>
#include <linux/kstrtox.h>
#include <linux/limits.h>
#include <linux/module.h>
#include <linux/proc_fs.h>
#include <linux/sprintf.h>
#include <linux/string.h>
#include <linux/timer.h>
#include <linux/uaccess.h>

#define GPIO_BASE	0xff709000
#define GPIO_SIZE	0x1000
#define GPIO_DATA	0x00
#define GPIO_DIRECTION	0x04
#define LED_MASK	BIT(24)
#define DEFAULT_INTERVAL_MS	500

static void __iomem *gpio;
static struct timer_list led_timer;
static struct proc_dir_entry *period_entry;
static unsigned int blink_interval_ms = DEFAULT_INTERVAL_MS;
static char *proc_name = "blink_period";

module_param(proc_name, charp, 0444);
MODULE_PARM_DESC(proc_name, "Name of the LED blink interval file under /proc");

static ssize_t period_read(struct file *file, char __user *buffer,
			   size_t count, loff_t *offset)
{
	char text[16];
	int length;

	length = scnprintf(text, sizeof(text), "%u\n",
			   READ_ONCE(blink_interval_ms));
	return simple_read_from_buffer(buffer, count, offset, text, length);
}

static ssize_t period_write(struct file *file, const char __user *buffer,
			    size_t count, loff_t *offset)
{
	char text[32];
	long interval;
	int ret;

	if (!count)
		return 0;
	if (count >= sizeof(text))
		return -E2BIG;
	if (copy_from_user(text, buffer, count))
		return -EFAULT;
	if (memchr(text, '\0', count))
		return -EINVAL;
	text[count] = '\0';

	ret = kstrtol(text, 10, &interval);
	if (ret)
		return ret;
	if (interval <= 0)
		return -EINVAL;
	if (interval > INT_MAX)
		return -ERANGE;

	WRITE_ONCE(blink_interval_ms, (unsigned int)interval);
	return count;
}

static const struct proc_ops period_ops = {
	.proc_read = period_read,
	.proc_write = period_write,
	.proc_lseek = default_llseek,
};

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
	mod_timer(timer, jiffies + msecs_to_jiffies(READ_ONCE(blink_interval_ms)));
}

static int __init le_module_init(void)
{
	if (!proc_name || !proc_name[0] || strchr(proc_name, '/'))
		return -EINVAL;

	gpio = ioremap(GPIO_BASE, GPIO_SIZE);
	if (!gpio)
		return -ENOMEM;

	period_entry = proc_create(proc_name, 0644, NULL, &period_ops);
	if (!period_entry) {
		pr_err("tp2_led_test: could not create /proc/%s\n", proc_name);
		iounmap(gpio);
		return -EINVAL;
	}

	writel(readl(gpio + GPIO_DIRECTION) | LED_MASK, gpio + GPIO_DIRECTION);
	set_led(true);
	timer_setup(&led_timer, blink_led, 0);
	mod_timer(&led_timer,
		  jiffies + msecs_to_jiffies(READ_ONCE(blink_interval_ms)));
	return 0;
}

static void __exit le_module_exit(void)
{
	proc_remove(period_entry);
	timer_shutdown_sync(&led_timer);
	set_led(false);
	iounmap(gpio);
}

module_init(le_module_init);
module_exit(le_module_exit);

MODULE_AUTHOR("Quelqu'un");
MODULE_DESCRIPTION("HPS LED blinking with a configurable interval in procfs");
MODULE_LICENSE("GPL");
```

</details>
