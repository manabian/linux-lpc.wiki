# dmesg from NXP LPC4357 booting
```
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 3.17.0-rc3-00105-g44bc32152e7a (X@Y) (gcc version 4.8.2 (OSELAS.Toolchain-2013.12.2) ) #62 PREEMPT Sun Sep 7 16:35:17 CEST 2014
[    0.000000] CPU: ARMv7-M [410fc241] revision 1 (ARMv7M), cr=00000000
[    0.000000] CPU: unknown data cache, unknown instruction cache
[    0.000000] Machine model: Embedded Artist LPC4357 Developers Kit
[    0.000000] bootconsole [earlycon0] enabled
[    0.000000] Kernel command line: console=ttyS0,115200 earlyprintk clk_ignore_unused initrd=0x28d00000,2M root=/dev/ram0 init=/linuxrc
[    0.000000] PID hash table entries: 128 (order: -3, 512 bytes)
[    0.000000] Dentry cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Inode-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0x00000000 - 0x00001000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xffe00000   (2048 kB)
[    0.000000]     vmalloc : 0x00000000 - 0xffffffff   (4095 MB)
[    0.000000]     lowmem  : 0x28000000 - 0x2a000000   (  32 MB)
[    0.000000]       .text : 0x28008000 - 0x281bf21c   (1757 kB)
[    0.000000]       .init : 0x281c0000 - 0x281d1554   (  70 kB)
[    0.000000]       .data : 0x281d2000 - 0x281eb160   ( 101 kB)
[    0.000000]        .bss : 0x281eb160 - 0x281f7170   (  49 kB)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000] NR_IRQS:16 nr_irqs:16 16
[    0.000000] sched_clock: 32 bits at 100 Hz, resolution 10000000ns, wraps every 21474836480000000ns
[    0.010000] Calibrating delay loop... 15.79 BogoMIPS (lpj=78976)
[    0.140000] pid_max: default: 4096 minimum: 301
[    0.150000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.150000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.220000] devtmpfs: initialized
[    0.250000] pinctrl core: initialized pinctrl subsystem
[    0.260000] regulator-dummy: no parameters
[    0.400000] NET: Registered protocol family 16
[    0.720000] vmmc-supply: 3300 mV 
[    0.740000] pps_core: LinuxPPS API ver. 1 registered
[    0.750000] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.760000] PTP clock support registered
[    0.790000] Switched to clocksource lpc3250 timer
[    0.840000] NET: Registered protocol family 2
[    0.880000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.900000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.900000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.910000] TCP: reno registered
[    0.920000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.920000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.940000] NET: Registered protocol family 1
[    0.950000] Trying to unpack rootfs image as initramfs...
[    1.070000] rootfs image is not initramfs (no cpio magic); looks like an initrd
[    1.410000] Freeing initrd memory: 2048K (28d00000 - 28f00000)
[    1.760000] io scheduler noop registered (default)
[    1.800000] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    1.880000] console [ttyS0] disabled
[    1.880000] 40081000.serial: ttyS0 at MMIO 0x40081000 (irq = 19, base_baud = 9000000) is a 16550A
[    1.900000] console [ttyS0] enabled
[    1.900000] console [ttyS0] enabled
[    1.900000] bootconsole [earlycon0] disabled
[    1.900000] bootconsole [earlycon0] disabled
[    2.250000] brd: module loaded
[    2.270000] stmmaceth 40010000.ethernet: no reset control found
[    2.280000] stmmac - user ID: 0x11, Synopsys ID: 0x36
[    2.280000]  Ring mode enabled
[    2.290000]  DMA HW capability register supported
[    2.290000]  Enhanced/Alternate descriptors
[    2.300000]  Enabled extended descriptors
[    2.300000]  RX Checksum Offload Engine supported (type 2)
[    2.310000]  TX Checksum insertion supported
[    2.310000]  Wake-Up On Lan supported
[    2.320000]  Enable RX Mitigation via HW Watchdog Timer
[    2.360000] libphy: stmmac: probed
[    2.370000] eth0: PHY ID 0007c0f1 at 1 IRQ POLL (stmmac-0:01) active
[    2.460000] at24 0-0050: 2048 byte 24c16 EEPROM, writable, 1 bytes/write
[    2.480000] lpc2k-i2c 400a1000.i2c: LPC2K I2C adapter
[    2.490000] i2c i2c-0: i2c_lpc2k_xfer msg_num = 2
[   12.500000] lm75: probe of 0-0048 failed with error -110
[   12.510000] Synopsys Designware Multimedia Card Interface Driver
[   12.540000] dw_mmc 40004000.mmcsd: fifo-depth property not found, using value of FIFOTH register as default
[   12.560000] dw_mmc 40004000.mmcsd: Using internal DMA controller.
[   12.560000] dw_mmc 40004000.mmcsd: Version ID is 230a
[   12.570000] dw_mmc 40004000.mmcsd: DW MMC controller at irq 17, 32 bit host data width, 32 deep fifo
[   12.610000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 400000Hz, actual 400000HZ div = 15)
[   12.640000] dw_mmc 40004000.mmcsd: 1 slots initialized
[   12.680000] TCP: cubic registered
[   12.680000] NET: Registered protocol family 17
[   12.720000] drivers/rtc/hctosys.c: unable to open rtc device (rtc0)
[   12.810000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 25000000Hz, actual 12000000HZ div = 0)
[   12.830000] mmc0: new SDHC card at address 0007
[   12.850000] mmcblk0: mmc0:0007 SD08G 7.42 GiB 
[   12.950000] Alternate GPT is invalid, using primary GPT.
[   12.970000]  mmcblk0: p1 p2 p3 p4 p5 p6 p7
[   13.120000] clk: Not disabling unused clocks
[   13.130000] RAMDISK: gzip image found at block 0
[   14.890000] VFS: Mounted root (ext2 filesystem) readonly on device 1:0.
[   14.900000] devtmpfs: mounted
[   14.910000] Freeing unused kernel memory: 68K (281c0000 - 281d1000)
```