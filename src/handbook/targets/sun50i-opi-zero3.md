# Orange Pi Zero 3 (Allwinner H616 and H618)

The Orange Pi Zero 3 is a small board with an Allwinner H618, a 4-core Cortex-A53 SoC.
The H616 is the same chip family, and PureDarwin treats both as the `sun50i` board.

This port is in bringup. OpenGL runs on hardware: a spinning GL triangle ran. A desktop
hasn't been tested on it yet. Treat everything else on this page as untested unless it says
otherwise. Images are planned for 2026.12.1.

## What's There

| Part | State | Driver |
| --- | --- | --- |
| CPU | 4 cores started over PSCI, 4K pages | `PDArmPlatformExpert` |
| Interrupts | The GIC-400, a GICv2 | `PDArmPlatformExpert` (`PDArmGIC`) |
| Serial | The DesignWare UART | in the kernel |
| Watchdog | Yes | `PDArmPlatformExpert` (`PDSun50iWatchdog`) |
| SD card | SMHC0, polled | `PDSun50iSD` |
| USB | EHCI and OHCI | `PDArmPlatformExpert` (`PDSun50iUSB`), `AppleUSBEHCI`, `AppleUSBOHCI` |
| Ethernet | The EMAC, FreeBSD's `if_awg` | `PDFBSDawg` |
| GPU | Mali-G31, off by default | `PDDRMpanfrost`, `PDDRMDri` |
| Display | None. There is no display driver for this SoC | - |
| Wi-Fi | None | - |
| Audio | None | - |

**Ethernet.** The ramdisk carries configd, so the EMAC is named `en0` and gets an address
over DHCP.

**GPU.** `PDDRMpanfrost` matches `allwinner,sun50i-h616-mali`. It only attaches when you
add `pdpanfrost=1` to the boot arguments. It has GPU page tables and polled job
submission. The ramdisk carries Mesa's panfrost driver and two test programs:
`panfrostprobe` checks the GPU's DRM node from the console, and `pdglspin` draws a
spinning GLES triangle on the console framebuffer.

**Storage.** `PDSun50iSD` is a new, polled driver for the SD slot. The older `PDSun50iMMC`
driver was taken out of the tree until it's rewritten clean-room. Because the root comes
from a RAM disk, you don't need the SD card to boot.

**Wi-Fi and the GPU.** The board's Wi-Fi chip has no driver. The Mali needs panfrost,
which is the only GPU driver for it.

## Building

```
nix build .#ramdisk-arm64-sun50i
```

The kernel and collection on their own:

```
nix build .#kernel.arm64.sun50i.release    # or .debug
nix build .#kc.arm64.sun50i.release        # or .debug
```

`result/` then holds four files:

| File | What it is |
| --- | --- |
| `BOOTAA64.EFI` | xnu-loader, as a UEFI application |
| `kernel` | The kernel collection |
| `boot-args.txt` | The kernel's boot arguments |
| `ramdisk.img` | A 320 MB ext4 root, mounted as `md0` |

The boot arguments are `-v debug=0x218 -nogzalloc_mode keepsyms=1 serial=3
serial_video_mirror=1 no_interrupt_masked_debug=1 rd=md0`.

## Booting

The board needs a mainline U-Boot with UEFI support (`bootefi`). The vendor U-Boot in the
board's SPI flash is a 32-bit build without `bootefi`, so it can't start the loader. You
can load a mainline U-Boot over USB with `sunxi-fel`, or put one on the SD card. Building
U-Boot is outside this tree.

1. Format a USB stick or SD card with a FAT partition.
2. Copy the files onto it. `ramdisk.img` goes at the root of the volume, the rest in
   `EFI/BOOT`. The loader reads `\ramdisk.img`, not `\EFI\BOOT\ramdisk.img`.

   ```
   mkdir -p /mnt/EFI/BOOT
   cp result/BOOTAA64.EFI result/kernel result/boot-args.txt /mnt/EFI/BOOT/
   cp result/ramdisk.img /mnt/
   ```

3. Connect a 3.3 V serial adapter to the board's debug UART.
4. Start U-Boot and stop autoboot. Load and start the loader from the USB stick:

   ```
   usb start
   load usb 0:1 0x42000000 EFI/BOOT/BOOTAA64.EFI
   bootefi 0x42000000 ${fdtcontroladdr}
   ```

   From an SD card, use `mmc 0:1` instead of `usb 0:1`.

The loader prints its log on the serial port, then the kernel's verbose boot follows.
If the loader says `no ramdisk.img found`, the ramdisk isn't at the root of the volume.

To try the GPU, add `pdpanfrost=1` to `EFI/BOOT/boot-args.txt` before you boot.

## Notes

The sun50i kernel uses 4K pages and its own collection base. The `virt4k` board in QEMU
has the same page table layout, so you can single-step this kernel's code there first.

The sun50i collection also serves as the base for the Jetson TX1 and the MSM8916 stick
collections, with other drivers added and removed.

The LicheeRV Nano (Sophgo SG2002) runs on the sun50i kernel too, with its own platform
expert pieces and the `PDSg2002SD` and `PDSg2002Eth` drivers. It has no image in the flake.
