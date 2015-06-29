# dmesg from NXP LPC4357 booting
```
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.1.0-rc8-next-20150620-00080-g9ba8a009cf18-dirty (x@y) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #433 PREEMPT Sun Jun 28 15:50:10 CEST 5
[    0.000000] CPU: ARMv7-M [410fc241] revision 1 (ARMv7M), cr=00000000
[    0.000000] CPU: unknown data cache, unknown instruction cache
[    0.000000] Machine model: Embedded Artists' LPC4357 Developer's Kit
[    0.000000] bootconsole [earlycon0] enabled
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 8128
[    0.000000] Kernel command line: console=ttyS0,115200 earlyprintk initrd=0x28d00000,2M root=/dev/ram0 init=/linuxrc
[    0.000000] PID hash table entries: 128 (order: -3, 512 bytes)
[    0.000000] Dentry cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Inode-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.000000] Memory: 27568K/32768K available (1771K kernel code, 108K rwdata, 600K rodata, 76K init, 186K bss, 5200K reserved, 0K cma-reserved)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0x00000000 - 0x00001000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
[    0.000000]     vmalloc : 0x00000000 - 0xffffffff   (4095 MB)
[    0.000000]     lowmem  : 0x28000000 - 0x2a000000   (  32 MB)
[    0.000000]       .text : 0x28008000 - 0x28258f0c   (2372 kB)
[    0.000000]       .init : 0x28259000 - 0x2826c000   (  76 kB)
[    0.000000]       .data : 0x2826c000 - 0x282870c0   ( 109 kB)
[    0.000000]        .bss : 0x282870c0 - 0x282b5b30   ( 187 kB)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000]  Build-time adjustment of leaf fanout to 32.
[    0.000000] NR_IRQS:16 nr_irqs:16 16
[    0.000000] clocksource: lpc3220 timer: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 13272641988 ns
[    0.000299] sched_clock: 32 bits at 144MHz, resolution 6ns, wraps every 14913080828ns
[    0.012901] Calibrating delay loop... 15.87 BogoMIPS (lpj=79360)
[    0.146593] pid_max: default: 4096 minimum: 301
[    0.154300] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.161572] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.226087] devtmpfs: initialized
[    0.518643] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.531514] pinctrl core: initialized pinctrl subsystem
[    0.576073] NET: Registered protocol family 16
[    0.814145] sram 10000000.sram: adding chunk 0x0-0x8000
[    0.820615] sram 10000000.sram: SRAM pool: 32 KiB @ 0x10000000
[    0.834769] sram 10080000.sram: found reserved block 0x8000-0xa000
[    0.842076] sram 10080000.sram: adding chunk 0x0-0x8000
[    0.848193] sram 10080000.sram: SRAM pool: 32 KiB @ 0x10080000
[    0.861655] sram 20000000.sram: adding chunk 0x0-0x10000
[    0.868215] sram 20000000.sram: SRAM pool: 64 KiB @ 0x20000000
[    1.153555] pl08xdmac 40002000.dma: initialized 8 virtual memcpy channels
[    1.161881] pl08xdmac 40002000.dma: initialized 0 virtual slave channels
[    1.207199] pl08xdmac 40002000.dma: DMA: PL080 rev0 at 0x40002000 irq 17
[    1.243043] SCSI subsystem initialized
[    1.260207] usbcore: registered new interface driver usbfs
[    1.268359] usbcore: registered new interface driver hub
[    1.276334] usbcore: registered new device driver usb
[    1.285514] pps_core: LinuxPPS API ver. 1 registered
[    1.290956] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.301809] PTP clock support registered
[    1.340914] clocksource: Switched to clocksource lpc3220 timer
[    1.401798] NET: Registered protocol family 2
[    1.432890] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    1.443768] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    1.451787] TCP: Hash tables configured (established 1024 bind 1024)
[    1.459750] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    1.466991] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    1.478821] NET: Registered protocol family 1
[    1.493042] Trying to unpack rootfs image as initramfs...
[    1.545777] rootfs image is not initramfs (no cpio magic); looks like an initrd
[    1.885137] Freeing initrd memory: 2048K (28d00000 - 28f00000)
[    2.191350] jffs2: version 2.2. (NAND) �© 2001-2006 Red Hat, Inc.
[    2.354735] io scheduler noop registered (default)
[    2.472411] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    2.547708] console [ttyS0] disabled
[    2.553345] 40081000.serial: ttyS0 at MMIO 0x40081000 (irq = 24, base_baud = 9000000) is a 16550A
[    2.564134] console [ttyS0] enabled
[    2.564134] console [ttyS0] enabled
[    2.572427] bootconsole [earlycon0] disabled
[    2.572427] bootconsole [earlycon0] disabled
[    2.606411] 400c2000.serial: ttyS3 at MMIO 0x400c2000 (irq = 38, base_baud = 9000000) is a 16550A
[    3.015992] brd: module loaded
[    3.063590] nxp-spifi 40003000.spifi: s25fl016k (2048 Kbytes)
[    3.069981] 1 ofpart partitions found on MTD device 40003000.spifi
[    3.077023] Creating 1 MTD partitions on "40003000.spifi":
[    3.083469] 0x000000000000-0x000000200000 : "data"
[    3.156828] stmmac - user ID: 0x11, Synopsys ID: 0x36
[    3.162648]  Ring mode enabled
[    3.166040]  DMA HW capability register supported
[    3.171294]  Enhanced/Alternate descriptors
[    3.176042]  Enabled extended descriptors
[    3.180442]  RX Checksum Offload Engine supported (type 2)
[    3.186710]  TX Checksum insertion supported
[    3.191748]  Wake-Up On Lan supported
[    3.198038]  Enable RX Mitigation via HW Watchdog Timer
[    3.242186] libphy: stmmac: probed
[    3.246157] eth0: PHY ID 0007c0f1 at 1 IRQ POLL (stmmac-0:01) active
[    3.264200] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    3.271783] ehci-platform: EHCI generic platform driver
[    3.286363] ehci-platform 40006100.ehci: EHCI Host Controller
[    3.293910] ehci-platform 40006100.ehci: new USB bus registered, assigned bus number 1
[    3.304938] ehci-platform 40006100.ehci: irq 20, io mem 0x40006100
[    3.331765] ehci-platform 40006100.ehci: USB 2.0 started, EHCI 1.00
[    3.372242] hub 1-0:1.0: USB hub found
[    3.377141] hub 1-0:1.0: 1 port detected
[    3.404301] usbcore: registered new interface driver usb-storage
[    3.441507] input: gpio_joystick as /devices/platform/gpio_joystick/input/input0
[    3.701716] usb 1-1: new high-speed USB device number 2 using ehci-platform
[    3.904453] usb-storage 1-1:1.0: USB Mass Storage device detected
[    3.918104] scsi host0: usb-storage 1-1:1.0
[    4.942087] scsi 0:0:0:0: Direct-Access     Corsair  Flash Voyager    1100 PQ: 0 ANSI: 0 CCS
[    4.998005] sd 0:0:0:0: [sda] 15859712 512-byte logical blocks: (8.12 GB/7.56 GiB)
[    5.016590] sd 0:0:0:0: [sda] Write Protect is off
[    5.029017] sd 0:0:0:0: [sda] No Caching mode page found
[    5.037175] sd 0:0:0:0: [sda] Assuming drive cache: write through
[    5.152357]  sda: sda1
[    5.197517] sd 0:0:0:0: [sda] Attached SCSI removable disk
[    6.452926] lpc24xx-rtc 40046000.rtc: retrieved date and time is invalid
[    8.168665] lpc24xx-rtc 40046000.rtc: rtc core: registered lpc24xx-rtc as rtc0
[    8.217217] at24 0-0050: 256 byte 24c02 EEPROM, writable, 1 bytes/write
[    8.230905] at24 0-0057: 8192 byte 24c64 EEPROM, writable, 1 bytes/write
[    8.243690] lpc2k-i2c 400a1000.i2c: LPC2K I2C adapter
[    8.260434] lm75 0-0048: hwmon0: sensor 'lm75'
[    8.269245] Synopsys Designware Multimedia Card Interface Driver
[    8.301407] dw_mmc 40004000.mmcsd: fifo-depth property not found, using value of FIFOTH register as default
[    8.313077] dw_mmc 40004000.mmcsd: IDMAC supports 32-bit address mode.
[    8.320396] dw_mmc 40004000.mmcsd: Using internal DMA controller.
[    8.327725] dw_mmc 40004000.mmcsd: Version ID is 230a
[    8.334507] dw_mmc 40004000.mmcsd: DW MMC controller at irq 19, 32 bit host data width, 32 deep fifo
[    8.346908] dw_mmc 40004000.mmcsd: No vqmmc regulator found
[    8.371817] mmc_host mmc0: Bus speed (slot 0) = 12000000Hz (slot req 400000Hz, actual 400000HZ div = 15)
[    8.403838] dw_mmc 40004000.mmcsd: 1 slots initialized
[    8.416811] leds-pca953x: probe of 0-0060 failed with error -5
[    8.429070] nxp-boot-rom 10400000.rom: NXP LPC4357 boot code version 12.1
[    8.451838] usbcore: registered new interface driver usbhid
[    8.457751] usbhid: USB HID core driver
[    8.601783] memory-pl172 40005000.memory-controller: ARM PL172 revision r2p4
[    8.622704] 1c000000.flash: Found 1 x16 devices at 0x0 in 16-bit bank. Manufacturer ID 0x0000bf Chip ID 0x00235b
[    8.633844] number of CFI chips: 1
[    8.637942] 1 ofpart partitions found on MTD device 1c000000.flash
[    8.644978] Creating 1 MTD partitions on "1c000000.flash":
[    8.651430] 0x000000000000-0x000000400000 : "data"
[    8.721808] NET: Registered protocol family 17
[    8.771658] 1 ofpart partitions found on MTD device 4000d000.flash
[    8.778267] Creating 1 MTD partitions on "4000d000.flash":
[    8.784707] 0x000000000000-0x000000080000 : "data"
[    8.827385] lpc24xx-rtc 40046000.rtc: retrieved date and time is invalid
[   10.162291] lpc24xx-rtc 40046000.rtc: setting system clock to 1970-01-01 00:00:00 UTC (0)
[   10.347324] vmmc-supply: disabling
[   10.359916] lpc18xx-dmamux dma-mux: mapping dmamux 2.1 to dma request 2
[   10.368696] lpc18xx-dmamux dma-mux: mapping dmamux 1.1 to dma request 1
[   10.379146] RAMDISK: gzip image found at block 0
[   13.658465] VFS: Mounted root (ext2 filesystem) readonly on device 1:0.
[   13.668023] devtmpfs: mounted
[   13.677784] Freeing unused kernel memory: 76K (28259000 - 2826c000)
[   76.792096] random: nonblocking pool is initialized
```