# Status
The Embedded Artist LPC4357 boards boots up and a lot of stuff is working.

##Upstreaming
| What               |   Status   |Kernel             | Notes                                |
| :----------------- |:----------:|:-----------------:| :------------------------------------|
| Base + clocksource | Accepted   | 4.2               | |
| pinctrl (SCU)      | Accepted   | 4.2               | |
| gpio               | Accepted   | 4.2               | |
| reset (RGU)        | Accepted   | 4.2               | |
| dwmac (Ethernet)   | Accepted   | 4.2               | |
| uart               | Accepted   | 4.2               | |
| clk (CGU and CCU)  | Accepted   | 4.2               | |
| pl172 mpmc (EMC)   | Posted     |                   | |
| rtc                | Posted v2  |                   | |
| usb otg phy        | Posted v3  |                   | |
| spifi              | Posted v3  |                   | |
| dma                | Posted RFC |                   | |

##LPC18xx/43xx peripheral drivers
| Peripheral  |   Status   |Driver             | Notes                                |
| :---------- |:----------:|:-----------------:| :------------------------------------|
| CREG        |  Done      |lpc1850-creg       | Supported by standard syscon driver. |
| RGU         |  Done      |lpc1850-rgu        | Reset driver. |
| SCU         |  Done      |lpc1850-scu        | Pinctrl driver for System Control Unit. |
| GPIO        |  Done      |lpc1850-gpio       | GPIO driver.|
| Timer       |  Done      |lpc3250-timer      | Clocksource driver seems to work. |
| RTC         |  Done      |lpc1788-rtc        | Seems to work. |
| I2C         |  Done      |lpc1788-i2c        | Seems to work. Needs clean up.|
| CGU         |  Done      |lpc1850-cgu        | Clock driver for Clock Genereation Unit. |
| CCU         |  Done      |lpc1850-ccu        | Clock driver for Clock Control Unit. |
| EMC         |  Done      |pl172              | ARM PLC172. Seems to work. Only static CS supported. |
| USART       |  Done      |lpc1850-uart       | 8250 UART glue with RS485 support |
| Ethernet    |  Done      |lpc1850-dwmac      | DesignWare GMAC glue. |
| USB OTG PHY |  Done      |lpc1850-usb-otg-phy| PHY driver. |
| SPIFI       |  Done      |lpc1773-spifi      | SPI-NOR driver for SPIFI.|
| DMA MUX     |  Done      |lpc1850-dmamux     | DMA router driver.|
| USB0 OTG    |   OK       |generic-ehci       | Standard EHCI driver. |
| USB1        |   OK       |generic-ehci       | Standard EHCI driver. |
| SD/MMC      |   OK       |dw-mshc            | DesignWare SD/MMC. Has some issues. |
| SSP         |   OK       |pl022              | Not tested. Dev board doesn't have SPI devices. |
| CAN         |   OK       |c_can              | Should be support by CAN_C driver. Untested.|
| GPIO GRP INT| Started    |lpc1850-grp-int    | Work on irqchip in progress.|
| GPIO PIN INT| Started    |lpc1850-pin-int    | Work on irqchip in progress.|
| Boot ROM    | Started    |lpc1857-boot-rom   | Firmware driver for ROM API; IAP, OTP, etc. |
| Flash       | Started    |lpc1857-flash      | MTD driver. Needs above firmware driver. |
| I2S         | Started    |lpc1850-i2s        | ASoC driver. |
| GPDMA       |  WIP       |pl080              | Need DT bindings. https://www.marc.info/?l=devicetree&m=141050745127259&w=1|
| LCD         |    ?       |pl110              | Should be supported by amba-clcd. Untested. |
| MC PWM      |    ?       |lpc3220-motor-pwm  | See https://patchwork.kernel.org/patch/1741221/. |
| WWDT        |    ?       |?                  | Old driver should be rewritten to new WDT framework. |
| M0-core     |    -       |?                  | Worked on by 3rd-party.|
| NAND        |Not started |?                  | Needs some glue code/DT?.|
| ADC         |Not started |?                  | IIO driver.|
| DAC         |Not started |?                  | IIO driver.|
| EEPROM      |Not started |?                  | Should use new EEPROM framework if it goes upstream.|

Peripherals not in the table above are not a priority at this time.

##EA4357 Development Kit
| Device      |   Status   |Driver             | Notes                                |
| :---------- |:----------:|:-----------------:| :------------------------------------|
| UDA1380     |   -        |uda1380            | Mainline ASoC CODEC driver needs DT bindings |
| PCA9532     |   -        |pca9532            | Mainline led driver needs DT bindings |
| MMA7455     |   -        |mma7455            | http://marc.info/?l=linux-omap&m=125865112103416&w=2 |

##Upstreaming Log
* 2015-04-01 [PATCH 0/6] Add support for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=142792344110733&w=2
* 2015-04-02 [PATCH 0/6] Clk drivers for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=142800699801335&w=2
* 2015-04-03 [PATCH 0/6] pinctrl and gpio drivers for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=142809603923716&w=2


* 2015-04-27 [PATCH v2 0/7] Add support for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=143016894704253&w=2
* 2015-04-27 [PATCH v2 0/4] Clk drivers for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=143017088804894&w=2
* 2015-04-27 [PATCH v2 0/2] pinctrl for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=143017304205537&w=2
* 2015-04-27 [PATCH 0/2] reset driver for NXP LPC18xx family: http://marc.info/?l=linux-arm-kernel&m=143017407705816&w=2
* 2015-04-28 [PATCH 0/2] Add support for PL172 memory-controller: http://marc.info/?l=devicetree&m=143024189625522&w=2