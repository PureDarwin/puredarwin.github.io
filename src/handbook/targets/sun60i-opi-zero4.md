# Orange Pi Zero 4 (Allwinner A733)

The Orange Pi Zero 4 (Z4) has an Allwinner A733: 2 Cortex-A76 cores, 6 Cortex-A55 cores
and a PowerVR BXM-4-64 GPU. PureDarwin calls this SoC `sun60i`.

This port is in bringup. It has booted to a desktop on hardware from a setup put together
by hand, and it isn't tested continuously. The drivers below are in the tree. Images are planned
for 2026.12.1. The flake builds a kernel
collection for it, but no image or ramdisk yet, so you put the boot files together by
hand.

## What's There

| Part | State | Driver |
| --- | --- | --- |
| CPU | 8 cores in 2 clusters, for the AMP scheduler | the `virtamp` kernel, `PDArmPlatformExpert` |
| Frequency and thermal | Per-cluster operating points stepped by temperature | `PDArmPlatformExpert` (`PDSun60iDVFS`) |
| Interrupts | GIC-600, a GICv3 | `PDArmPlatformExpert` |
| Serial | UART0, at 115200 | in the kernel |
| Watchdog | Yes. Drivers are quiesced before it resets the board | `PDArmPlatformExpert` (`PDSun50iWatchdog`) |
| Power off and reboot | Over PSCI | `PDArmPlatformExpert` |
| USB | The DWC3 xHCI controller | `RavynXHCIPort` |
| Display | Scanout on HDMI | `PDSun60iDisplay` |
| GPU | PowerVR Rogue, with Mesa | `PDPowerVR` |
| SD card | No driver in the tree at the moment | - |
| Wi-Fi | Not working. There's an SDIO probe for SMHC1 behind `pdsdio` | - |
| Ethernet | Not tested | - |
| Audio | None | - |

**Clock.** The board has no RTC that PureDarwin drives. The time comes from `pdtime`.

**Display.** `PDSun60iDisplay` drives the display engine. Xorg runs on it through the
PureDarwin GOP driver for Xorg, with the configuration in `nix/pkgs/x11/a733-xorg.conf`.

**GPU.** `PDPowerVR` runs the GPU's firmware and offers the PowerVR DRM interface to
Mesa through a libdrm shim. `pdpvr=0` turns it off. The firmware is Imagination's, and
its licence is listed in `NOTICE`.

**Storage.** The SD card driver that covered this board, `PDSun50iMMC`, was taken out of
the tree until it's rewritten clean-room. `PDSun50iSD` only covers the H616 and H618.
Until that changes, the root has to come from a RAM disk or a USB disk.

## Building

```
nix build .#kc.arm64.virtamp.release
```

That's the `virtamp` kernel collection: the virt kernel with an E cluster (the A55s) and a
P cluster (the A76s). The collection is the `kernel` file in `result/`.

The loader for this board is built from the xnu-loader repository, not from this tree:

```
nix build github:PureDarwin/xnu-loader/xnu-12377#kernel-arm64-a733
```

It's the loader as an arm64 Linux kernel image, for boards whose device tree describes
them. This build prints progress marks on UART0.

There's no ramdisk attribute for this board. A ramdisk from another arm64 target, such
as `.#ramdisk-arm64-sun50i`, has a root built for a different collection. It hasn't been
checked on this board.

## Booting

The vendor U-Boot on this board is a 32-bit build. It has no `booti` or `bootefi`, only
`bootm`. So the loader is wrapped as a uImage and started with `bootm`, with the kernel
collection inside the initrd. The initrd is a cpio archive holding `EFI/BOOT/kernel` and
`EFI/BOOT/boot-args.txt`, the same layout the other ramdisk targets use.

1. Make the initrd:

   ```
   mkdir -p rd/EFI/BOOT
   cp result/kernel rd/EFI/BOOT/kernel
   printf '%s' '-v debug=0x8 serial=3 keepsyms=1' > rd/EFI/BOOT/boot-args.txt
   (cd rd && find EFI | cpio -o -H newc) > initrd.cpio
   ```

2. Wrap the loader and the initrd as uImages with `mkimage`, with the load address of the
   loader at `0x41000000`.
3. Connect a serial adapter to UART0 (pins PB9 and PB10), at 115200.
4. In U-Boot, set `initrd_high` before you boot:

   ```
   setenv initrd_high 0xffffffff
   ```

   Without it, U-Boot moves a large initrd down onto the memory the secure firmware owns
   at `0x48000000`, and the board hangs with no output at all.

5. Load the loader, the initrd and the board's device tree, and start them with `bootm`.

These steps follow how the board was first booted during bringup. The tree has no script
for them yet, so check them against your U-Boot.

## Notes

The A733's cores report mixed A55 and A76 ID registers in one cluster in the device tree.
The `virtamp` kernel splits them into an E and a P cluster for the scheduler.
