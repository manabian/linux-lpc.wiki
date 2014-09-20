#/proc/iomem
```
10000000-10007fff : /soc/sram@10000000
10080000-10089fff : /soc/sram@10080000
20000000-2000ffff : /soc/sram@20000000
28000000-29ffffff : System RAM
  28008000-281e3927 : Kernel code
  281f6000-2823b58f : Kernel data
40004000-40004fff : /soc/mmcsd@40004000
40010000-40011fff : /soc/ethernet@40010000
40046000-40046fff : /soc/rtc@40046000
40081000-4008101f : serial
40086000-40086fff : /soc/scu@40086000
400a1000-400a1fff : /soc/i2c@400a1000
400f4000-400f7fff : /soc/gpio@400f4000
```

#/proc/interrupts
```
           CPU0       
 16:      47561  nvic_irq  13  lpc3250 clockevent
 17:         61  nvic_irq   6  dw-mci
 19:        471  nvic_irq  47  40046000.rtc
 20:       1752  nvic_irq  24  serial
 22:          8  nvic_irq  18  400a1000.i2c
Err:          0
```