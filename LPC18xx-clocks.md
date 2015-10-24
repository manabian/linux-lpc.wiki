## Overview
The main clock system on LPC18xx/LPC43xx consist of 3 clock hardware blocks; CGU, CCU1 and CCU2.

![LPC18xx CGU/CCU](https://raw.githubusercontent.com/wiki/manabian/linux-lpc/lpc18xx_clk_cgu_ccu.png)
Digaram taken from the NXP LPC43XX User manual (UM10503)


## CGU - Clock Generation Unit
![LPC18xx CGU](https://raw.githubusercontent.com/wiki/manabian/linux-lpc/lpc18xx_clk_cgu.png)
Digaram taken from the NXP LPC43XX User manual (UM10503)

### CGU base clocks
| Number | Name              | Description                          |
|:------:|:------------------|:-------------------------------------|
|   0    | BASE_SAFE_CLK     | Base safe clock (always on) for WWDT |
|   1    | BASE_USB0_CLK     | Base clock for USB0 |
|   2    | BASE_PERIPH_CLK   | Base clock for Cortex-M0SUB subsystem, SPI, and SGPIO |
|   3    | BASE_USB1_CLK     | Base clock for USB1 |
|   4    | BASE_M3/M4_CLK    | System base clock for ARM Cortex-M3/M4 core and APB peripheral blocks 0 and 2 |
|   5    | BASE_SPIFI_CLK    | Base clock for SPIFI |
|   6    | BASE_SPI_CLK      | Base clock for SPI |
|   7    | BASE_PHY_RX_CLK   | Base clock for Ethernet PHY Receive clock |
|   8    | BASE_PHY_TX_CLK   | Base clock for Ethernet PHY Transmit clock |
|   9    | BASE_APB1_CLK     | Base clock for APB peripheral block 1 |
|  10    | BASE_APB3_CLK     | Base clock for APB peripheral block 3 |
|  11    | BASE_LCD_CLK      | Base clock for LCD |
|  12    | BASE_ADCHS_CLK    | Base clock for ADCHS |
|  13    | BASE_SDIO_CLK     | Base clock for SD/MMC |
|  14    | BASE_SSP0_CLK     | Base clock for SSP0 |
|  15    | BASE_SSP1_CLK     | Base clock for SSP1 |
|  16    | BASE_UART0_CLK    | Base clock for UART0 |
|  17    | BASE_UART1_CLK    | Base clock for UART1 |
|  18    | BASE_UART2_CLK    | Base clock for UART2 |
|  19    | BASE_UART3_CLK    | Base clock for UART3 |
|  20    | BASE_OUT_CLK      | Base clock for CLKOUT pin |
| 21-24  | -                 | |
|  25    | BASE_AUDIO_CLK    | Base clock for audio system (I2S) |
|  26    | BASE_CGU_OUT0_CLK | Base clock for CGU_OUT0 clock output |
|  27    | BASE_CGU_OUT1_CLK | Base clock for CGU_OUT1 clock output |


## CCU - Clock Control Unit

### CCU1

### CCU2
