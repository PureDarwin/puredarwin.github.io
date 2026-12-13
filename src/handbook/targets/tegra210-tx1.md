# NVIDIA Jetson TX1 (Tegra X1)

The Jetson TX1 developer kit has an NVIDIA Tegra X1 (tegra210): 4 Cortex-A57 cores and a
Maxwell GPU, the GM20B. PureDarwin has booted it to the Argon desktop on HDMI, with a USB
keyboard and mouse and nouveau rendering on the GPU.

The TX1 runs on the sun50i kernel. Its collection is the sun50i collection with the
Tegra drivers and nouveau added, and with drivers it doesn't need left out to make room.

## What Works

| Part | State | Driver |
| --- | --- | --- |
| CPU | 4 cores | `PDArmPlatformExpert` |
| Serial | UARTA, on the J17 header | in the kernel |
| Watchdog | Yes | `PDArmPlatformExpert` (`PDTegraWatchdog`) |
| eMMC and SD card | The Tegra SDHCI. The eMMC is read-only unless you add `pdtegrammcrw=1` | `PDTegraSDMMC` |
| USB host | The XUSB xHCI. Its falcon firmware is loaded first, then `RavynXHCIPort` takes over | `PDTegraXUSB`, `RavynXHCIPort` |
| USB keyboard and mouse | Yes, on the USB-A port | `IOHIDFamily` |
| USB device port | A USB gadget with adb and a serial console | `PDTegraUSB`, `PDGadgetFamily` |
| Display | HDMI scanout | `PDTegraDisplay` |
| GPU | nouveau on the GM20B, with Mesa | `PDDRMnouveau`, `PDDRMDri` |
| Ethernet | Not working | - |
| Wi-Fi | Not working | - |
| Audio | None | - |

**USB gadget.** The device port shows up on the host as `1209:0001`. `pdadbd` in the
ramdisk answers `adb`, so `adb shell` gives you a root shell, and the CDC ACM port is a
serial console.

**GPU.** nouveau needs the GM20B firmware, which the ramdisks carry. The `-sd` ramdisks
add Mesa with nouveau and llvmpipe, and `pdgltri`, a GL triangle test.

## Building

There are five ramdisk targets:

| Attribute | Size | What it is |
| --- | --- | --- |
| `.#ramdisk-arm64-tegra210` | 160 MB | A shell, adb, the GPU and XUSB firmware |
| `.#ramdisk-arm64-tegra210-sd` | 512 MB | The same plus Mesa and `pdgltri`. Too big for a RAM boot, so it goes on the SD card |
| `.#ramdisk-arm64-tegra210-sd-desktop` | 1536 MB | The SD root plus the Argon desktop |
| `.#ramdisk-arm64-tegra210-mainline-dtb` | 160 MB | The first one with the mainline Linux device tree |
| `.#ramdisk-arm64-tegra210-sd-mainline-dtb` | 512 MB | The SD one with the mainline device tree |

The collection on its own is `.#kc.arm64.tegra210.release`.

Each ramdisk build leaves `BOOTAA64.EFI`, `kernel`, `boot-args.txt` and `ramdisk.img`
in `result/`. The `-mainline-dtb` builds also leave `board.dtb` and a `board-dtb` folder
with its source note and licences. Never ship the dtb without that folder.

**Device trees.** By default the TX1 uses the device tree the firmware hands over. The
`-mainline-dtb` targets replace it with the tree from Linux 6.14, with the GPU node turned
on. They are off by default because the firmware fixes up its own tree at boot, with the
memory size and the carveouts. A replaced tree loses those fixups. Check the memory map
early in the first boot before you trust it.

## Booting

The flake builds the boot files, but it has no script that boots the TX1. During bringup
the board was put into recovery mode (RCM), a mainline U-Boot was loaded over USB, and
PureDarwin was RAM-booted from there over fastboot. Those tools aren't part of this tree.

The loader looks for `\EFI\BOOT\kernel` and `\EFI\BOOT\boot-args.txt`, and for
`\ramdisk.img` at the root of the volume. If you boot it with U-Boot's `bootefi` from a
FAT partition, lay the files out like this:

```
mkdir -p /mnt/EFI/BOOT
cp result/BOOTAA64.EFI result/kernel result/boot-args.txt /mnt/EFI/BOOT/
cp result/ramdisk.img /mnt/
```

The loader for the TX1 in the xnu-loader repository is `kernel-arm64-tx1`, an arm64
Linux kernel image that prints marks on UARTA. `kernel-arm64-tx1-wdt` adds a watchdog
that resets the board into RCM if the boot hangs, so a RAM log can be read back.

For a serial console, connect a 3.3 V adapter to the J17 header.

## Known Issues

* **Disk numbers race.** The eMMC and a USB disk can come up in either order, so don't
  use `rd=diskN` for the root. For a root on a USB drive, use `ext4-uuid=` with the
  filesystem's UUID. This was found during bringup and hasn't been rechecked since.
* **The collection is full.** nouveau needs about 6.7 MB, so HFS+, APFS, msdosfs, NVMe,
  AHCI, virtio, the e1000 driver and FileVault are left out of the TX1 collection. If you
  add a kext and the kernel won't start, check whether the kexts still fit below the
  kernel.
