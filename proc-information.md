#/proc/iomem
```
10000000-10007fff : 10000000.sram
10080000-10089fff : 10080000.sram
10400000-1040ffff : /soc/rom@10400000
14000000-17ffffff : flash
1b000000-1b07ffff : flash
1c000000-1c3fffff : 1c000000.flash
1e000000-1e000001 : /soc/memory-controller@40005000/cs2/mmio-gpio@0,0
20000000-2000ffff : 20000000.sram
28000000-29ffffff : System RAM
  28008000-28258f0b : Kernel code
  2826c000-282b5b2f : Kernel data
40002000-40002fff : /soc/dma@40002000
  40002000-40002fff : pl08xdmac
40003000-40003fff : spifi
40004000-40004fff : /soc/mmcsd@40004000
40005000-40005fff : /soc/memory-controller@40005000
  40005000-40005fff : memory-pl172
40006100-400061ff : /soc/ehci@40006100
4000d000-4000dfff : controller
40010000-40011fff : /soc/ethernet@40010000
40046000-40046fff : /soc/rtc@40046000
40053000-40053fff : /soc/reset-controller@40053000
40081000-4008101f : serial
40086000-40086fff : /soc/scu@40086000
40088000-40088fff : /soc/interrupt-controller@40088000
40089000-40089fff : /soc/interrupt-controller@40089000
400a1000-400a1fff : /soc/i2c@400a1000
400c2000-400c201f : serial
400f4000-400f7fff : /soc/gpio@400f4000
```

#/proc/interrupts
```
           CPU0       
 16:      38936  nvic_irq  13 Edge      lpc3220 clockevent
 17:         11  nvic_irq   2 Edge      pl08xdmac
 19:          1  nvic_irq   6 Edge      dw-mci
 20:        110  nvic_irq   8 Edge      ehci_hcd:usb1
 23:        381  nvic_irq  47 Edge      40046000.rtc
 24:        107  nvic_irq  24 Edge      serial
 36:          8  nvic_irq  18 Edge      400a1000.i2c
Err:          0
```