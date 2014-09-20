# dmesg from NXP LPC4357 booting
```
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 3.17.0-rc3-00114-g5820f611c542-dirty (X@Y) (gcc version 4.8.2 (OSELAS.Toolchain-2013.12.2) ) #159 PREEMPT Sat Sep 20 14
[    0.000000] CPU: ARMv7-M [410fc241] revision 1 (ARMv7M), cr=00000000
[    0.000000] CPU: unknown data cache, unknown instruction cache
[    0.000000] Machine model: Embedded Artist LPC4357 Developers Kit
[    0.000000] bootconsole [earlycon0] enabled
[    0.000000] On node 0 totalpages: 8192
[    0.000000] free_area_init_node: node 0, pgdat 2820f974, node_mem_map 29fc0000
[    0.000000]   Normal zone: 64 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 8192 pages, LIFO batch:0
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0 
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 8128
[    0.000000] Kernel command line: console=ttyS0,115200 earlyprintk clk_ignore_unused initrd=0x28d00000,2M root=/dev/ram0 init=/linuxrc
[    0.000000] PID hash table entries: 128 (order: -3, 512 bytes)
[    0.000000] Dentry cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Inode-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.000000] Memory: 28104K/32768K available (1446K kernel code, 104K rwdata, 456K rodata, 70K init, 173K bss, 4664K reserved)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0x00000000 - 0x00001000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xffe00000   (2048 kB)
[    0.000000]     vmalloc : 0x00000000 - 0xffffffff   (4095 MB)
[    0.000000]     lowmem  : 0x28000000 - 0x2a000000   (  32 MB)
[    0.000000]       .text : 0x28008000 - 0x281e3928   (1903 kB)
[    0.000000]       .init : 0x281e4000 - 0x281f5a84   (  71 kB)
[    0.000000]       .data : 0x281f6000 - 0x282100a0   ( 105 kB)
[    0.000000]        .bss : 0x282100a0 - 0x2823b590   ( 174 kB)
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
[    0.410000] NET: Registered protocol family 16
[    0.430000]  (null): Failed to create debugfs directory
[    0.770000] vmmc-supply: 3300 mV 
[    0.790000] usbcore: registered new interface driver usbfs
[    0.800000] usbcore: registered new interface driver hub
[    0.810000] usbcore: registered new device driver usb
[    0.820000] pps_core: LinuxPPS API ver. 1 registered
[    0.820000] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.830000] PTP clock support registered
[    0.870000] Switched to clocksource lpc3250 timer
[    0.920000] NET: Registered protocol family 2
[    0.960000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.980000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.980000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.990000] TCP: reno registered
[    1.000000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    1.000000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    1.020000] NET: Registered protocol family 1
[    1.030000] Trying to unpack rootfs image as initramfs...
[    1.090000] rootfs image is not initramfs (no cpio magic); looks like an initrd
[    1.440000] Freeing initrd memory: 2048K (28d00000 - 28f00000)
[    1.790000] io scheduler noop registered (default)
[    1.840000] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    1.920000] console [ttyS0] disabled
[    1.920000] 40081000.serial: ttyS0 at MMIO 0x40081000 (irq = 20, base_baud = 9000000) is a 16550A
[    1.930000] console [ttyS0] enabled
[    1.940000] bootconsole [earlycon0] disabled
[    2.290000] brd: module loaded
[    2.310000] stmmaceth 40010000.ethernet: no reset control found
[    2.320000] stmmac - user ID: 0x11, Synopsys ID: 0x36
[    2.330000]  Ring mode enabled
[    2.330000]  DMA HW capability register supported
[    2.330000]  Enhanced/Alternate descriptors
[    2.340000]  Enabled extended descriptors
[    2.340000]  RX Checksum Offload Engine supported (type 2)
[    2.350000]  TX Checksum insertion supported
[    2.360000]  Wake-Up On Lan supported
[    2.360000]  Enable RX Mitigation via HW Watchdog Timer
[    2.400000] libphy: stmmac: probed
[    2.410000] eth0: PHY ID 0007c0f1 at 1 IRQ POLL (stmmac-0:01) active
[    2.420000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    2.430000] lpc18xx-ehci: NXP On-Chip EHCI Controller
[    5.450000] lpc2k-rtc 40046000.rtc: rtc core: registered lpc2k-rtc as rtc0
[    5.490000] at24 0-0050: 256 byte 24c02 EEPROM, writable, 1 bytes/write
[    5.510000] at24 0-0057: 8192 byte 24c64 EEPROM, writable, 1 bytes/write
[    5.520000] lpc2k-i2c 400a1000.i2c: LPC2K I2C adapter
[    5.540000] lm75 0-0048: hwmon0: sensor 'lm75'
[    5.550000] Synopsys Designware Multimedia Card Interface Driver
[    5.580000] dw_mmc 40004000.mmcsd: fifo-depth property not found, using value of FIFOTH register as default
[    5.590000] dw_mmc 40004000.mmcsd: Using internal DMA controller.
[    5.600000] dw_mmc 40004000.mmcsd: Version ID is 230a
[    5.610000] dw_mmc 40004000.mmcsd: DW MMC controller at irq 17, 32 bit host data width, 32 deep fifo
[    5.650000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 400000Hz, actual 400000HZ div = 15)
[    5.680000] dw_mmc 40004000.mmcsd: 1 slots initialized
[    5.700000] leds-pca953x: probe of 0-0060 failed with error -5
[    5.730000] usbcore: registered new interface driver usbhid
[    5.730000] usbhid: USB HID core driver
[    5.750000] TCP: cubic registered
[    5.750000] NET: Registered protocol family 17
[    5.790000] lpc2k-rtc 40046000.rtc: setting system clock to 2014-09-20 15:28:10 UTC (1411226890)
[    5.860000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 25000000Hz, actual 12000000HZ div = 0)
[    5.880000] mmc0: new SDHC card at address 0007
[    5.900000] mmcblk0: mmc0:0007 SD08G 7.42 GiB 
[    6.000000] Alternate GPT is invalid, using primary GPT.
[    6.020000]  mmcblk0: p1 p2 p3 p4 p5 p6 p7
[    6.190000] clk: Not disabling unused clocks
[    6.210000] RAMDISK: gzip image found at block 0
[    9.860000] VFS: Mounted root (ext2 filesystem) readonly on device 1:0.
[    9.870000] devtmpfs: mounted
[    9.880000] Freeing unused kernel memory: 68K (281e4000 - 281f5000)
[   70.830000] random: nonblocking pool is initialized
```