# Targets

A target is a kind of machine PureDarwin is built for. PureDarwin builds for x86_64,
arm64, armv6 and riscv64. x86_64 is the main target. The others are at different stages
of bringup, which means getting a system to start on a new machine for the first time.

## Main Targets

| Target | Boots to a shell | Display | Page |
| --- | --- | --- | --- |
| x86_64 PCs and laptops | Yes | The Argon desktop, with AMD, Intel and NVIDIA GPU drivers | [x86_64](targets/x86_64.md) |
| arm64, QEMU virt | Yes | ramfb, and a Wayland image | [arm64 virt](targets/arm64-virt.md) |
| armv6, Raspberry Pi Zero | Not yet, it reaches `dyld` | - | [Pi Zero](targets/armv6-bcm2835.md) |

## arm64 Hardware

| Machine | SoC | State | What you build | Page |
| --- | --- | --- | --- | --- |
| NVIDIA Jetson TX1 | Tegra X1 (tegra210) | Has booted to the desktop on HDMI with nouveau. No Ethernet or Wi-Fi | `.#ramdisk-arm64-tegra210` | [Jetson TX1](targets/tegra210-tx1.md) |
| Lenovo ThinkPad X13s | Snapdragon 8cx Gen 3 (SC8280XP) | Boots from a USB stick. Wi-Fi works. The GPU is in progress | `.#image-arm64-sc8280xp` | [ThinkPad X13s](targets/sc8280xp-x13s.md) |
| Lenovo Yoga Slim 7x | Snapdragon X Elite (X1E80100) | Boots to the Argon desktop on the internal panel, all 12 cores. ADSP, battery, USB-C, NVMe, Wi-Fi and the GPU work. No audio yet | `.#image-arm64-yoga-slim7x-desktop` | [Yoga Slim 7x](targets/x1e80100-yoga-slim7x.md) |
| UZ801 USB stick | Snapdragon 410 (MSM8916) | RAM boots over fastboot. Wi-Fi and the Adreno 306 work. No screen, the display goes over USB | `.#bootimg-msm8916-uz801-ram` | [MSM8916 stick](targets/msm8916-uz801.md) |
| Orange Pi Zero 3 | Allwinner H618 (sun50i) | In bringup. OpenGL runs on hardware, a desktop isn't tested yet. No display or Wi-Fi | `.#ramdisk-arm64-sun50i` | [Orange Pi Zero 3](targets/sun50i-opi-zero3.md) |
| Orange Pi Zero 4 | Allwinner A733 (sun60i) | In bringup. Has booted to a desktop, not tested continuously. Display, PowerVR GPU and USB drivers are in. No SD card driver at the moment | `.#kc.arm64.virtamp.release` | [Orange Pi Zero 4](targets/sun60i-opi-zero4.md) |
| Google Pixel 3a | Snapdragon 670 (SDM670) | Early bringup. RAM boots over fastboot | `.#bootimg-arm64-sdm670-sargo` | [Pixel 3a](targets/sdm670-pixel3a.md) |
| Apple M1 | T8103 | Only run in an emulator. Not tested on hardware | `.#image-arm64-t8103` | [Apple M1](targets/t8103-m1.md) |
| Apple A9 (iPhone 6s) | S8000 | Runs under the Inferno emulator | `.#ramdisk-arm64-s8000` | - |
| Apple A10 (iPad 6) | T8010 | Being brought over from the older tree. pongoOS loads it | `.#ramdisk-arm64-t8010` | [iPad 6](targets/arm64-t8010.md) |
| Raspberry Pi 3 | BCM2837 | See the Earlier Targets section | `.#image-arm64-bcm2837` | [Pi 3](targets/arm64-bcm2837.md) |

## Other Targets

| Machine | State | What you build |
| --- | --- | --- |
| riscv64, QEMU virt | Last tested a few months ago, when it booted to a shell in QEMU. It hasn't been checked since, and a build check is in progress | `.#image-riscv64-virt-minimal`, run with `nix run .#runners.riscv64-virt-runner` |

## Earlier Targets

The Raspberry Pi 3 and the iPad 6 booted to a shell on PureDarwin's older Darwin 20.5
tree. Their pages, [Pi 3](targets/arm64-bcm2837.md) and [iPad 6](targets/arm64-t8010.md),
describe that work. Support for the iPad 6 is being brought over to the current tree.

## How the Boards Boot

The arm64 boards start xnu-loader, our own boot loader. Depending on the board, it runs
as a UEFI application (`BOOTAA64.EFI`), or as a Linux kernel image from the board's own
bootloader, sometimes inside an Android boot image. The loader reads the device tree, the
description of the hardware the board passes in. Board-specific code is only needed
where the device tree can't describe the hardware.

Most boards boot from a RAM disk. A `ramdisk-arm64-*` build leaves four files:

| File | Where the loader looks for it |
| --- | --- |
| `BOOTAA64.EFI` | `\EFI\BOOT\BOOTAA64.EFI`, when started from UEFI |
| `kernel` | `\EFI\BOOT\kernel` |
| `boot-args.txt` | `\EFI\BOOT\boot-args.txt` |
| `ramdisk.img` | `\ramdisk.img`, at the root of the volume. `ramdisk.img.gz` and `ramdisk.img.xz` work too |

When the loader runs as a Linux kernel image, the same files come from a cpio initrd
instead of a FAT volume.

If `\EFI\BOOT\board.dtb` is there, the loader uses it in place of the device tree the
firmware hands over. Builds that ship one put its source note and licences in a
`board-dtb` folder next to it. Keep the two together.

The arm64 kernels for each board are listed in `nix/boards.nix`. You can build them as
`.#kernel.arm64.<board>.release` or `.debug`, and their collections as
`.#kc.arm64.<board>.release` or `.debug`.

## What All Targets Share

Every target uses the same launchd and userland. All of them except armv6 boot through a
kernel collection, a single file that holds the kernel and its drivers. armv6 uses the
older prelinked kernel format. What differs is the platform driver, the list of kexts
and how the kernel is loaded.

Most of the kernel and kext code is shared between architectures. ARM work can break
x86_64 without anyone noticing until an image fails to boot. **After you touch shared
kernel or kext code, build and boot an x86_64 image.** This is the most common way a
working tree stops working.
