# dmesg from NXP LPC4357 booting
```
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 3.17.0-rc3-00096-g8e898021d4d4 (subcon@archz) (gcc version 4.8.2 (OSELAS.Toolchain-2013.12.2) ) #16 PREEMPT Fri Sep 5 18:08:28 CEST 2014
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
[    0.000000]       .text : 0x28008000 - 0x28198048   (1601 kB)
[    0.000000]       .init : 0x28199000 - 0x281a9b24   (  67 kB)
[    0.000000]       .data : 0x281aa000 - 0x281c14c0   (  94 kB)
[    0.000000]        .bss : 0x281c14c0 - 0x281cd350   (  48 kB)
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
[    0.380000] NET: Registered protocol family 16
[    0.650000] pl08xdmac 40002000.dma: no platform data supplied
[    0.660000] pl08xdmac: probe of 40002000.dma failed with error -22
[    0.670000] vmmc-supply: 3300 mV
[    0.680000] ssp-pl022 40083000.ssp: ARM PL022 driver, device ID: 0x00041022
[    0.690000] ssp-pl022 40083000.ssp: probe: no chip select defined
[    0.730000] Switched to clocksource lpc3250 timer
[    0.780000] NET: Registered protocol family 2
[    0.830000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.840000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.840000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.850000] TCP: reno registered
[    0.860000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.860000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.880000] NET: Registered protocol family 1
[    0.890000] Trying to unpack rootfs image as initramfs...
[    1.020000] rootfs image is not initramfs (no cpio magic); looks like an initrd
[    1.360000] Freeing initrd memory: 2048K (28d00000 - 28f00000)
[    1.700000] io scheduler noop registered (default)
[    1.740000] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    1.820000] console [ttyS0] disabled
[    1.820000] 40081000.serial: ttyS0 at MMIO 0x40081000 (irq = 19, base_baud = 9000000) is a 16550A
[    1.830000] console [ttyS0] enabled
[    1.830000] console [ttyS0] enabled
[    1.840000] bootconsole [earlycon0] disabled
[    1.840000] bootconsole [earlycon0] disabled
[    2.190000] brd: module loaded
[    2.210000] Synopsys Designware Multimedia Card Interface Driver
[    2.240000] dw_mmc 40004000.mmcsd: fifo-depth property not found, using value of FIFOTH register as default
[    2.260000] dw_mmc 40004000.mmcsd: Using internal DMA controller.
[    2.260000] dw_mmc 40004000.mmcsd: Version ID is 230a
[    2.270000] dw_mmc 40004000.mmcsd: DW MMC controller at irq 18, 32 bit host data width, 32 deep fifo
[    2.310000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 400000Hz, actual 400000HZ div = 15)
[    2.340000] dw_mmc 40004000.mmcsd: 1 slots initialized
[    2.370000] TCP: cubic registered
[    2.370000] NET: Registered protocol family 17
[    2.650000] clk: Not disabling unused clocks
[    2.670000] RAMDISK: gzip image found at block 0
[    2.670000] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 25000000Hz, actual 12000000HZ div = 0)
[    2.790000] mmc0: new SD card at address aaaa
[    2.810000] mmcblk0: mmc0:aaaa SU02G 1.84 GiB
[    2.830000]  mmcblk0: p1 p2
[    4.450000] VFS: Mounted root (ext2 filesystem) readonly on device 1:0.
[    4.470000] devtmpfs: mounted
[    4.490000] Freeing unused kernel memory: 64K (28199000 - 281a9000)
```