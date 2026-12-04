root@de10-yz:~/programs# cat led_blink.c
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


## LED address
in linux-socfpga/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_de0_nano_soc.dts
I find 
	leds {
		compatible = "gpio-leds";
		led-hps0 {
			label = "hps_led0";
			gpios = <&portb 24 0>;
			linux,default-trigger = "heartbeat";
		};
	};
	
Port : port B
Pin : pin 24

`socfpga_cyclone5.dtsi` is included with this line:
#include "socfpga_cyclone5.dtsi"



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
	
The GPIO controller used by hps_led0 has a base address of 0xFF709000, as specified by the reg property of gpio1. The LED is connected to pin 24 of port B (portb).

my code:
root@de10-yz:~/programs# cat led_blink_remap.c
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




	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
