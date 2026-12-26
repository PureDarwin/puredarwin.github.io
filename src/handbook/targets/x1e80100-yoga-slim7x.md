# Lenovo Yoga Slim 7x (Qualcomm X1E80100)

The Yoga Slim 7x has a Qualcomm Snapdragon X Elite (X1E80100): 12 Oryon cores in three
clusters and an Adreno X1-85 GPU. PureDarwin boots it through the laptop's UEFI firmware
and reaches the Argon desktop on the internal panel at its native 2944x1840, drawn on the
Adreno GPU. All twelve cores come up, and it joins Wi-Fi networks.

## What's There

| Part | State | Driver |
| --- | --- | --- |
| CPU | Its own kernel config, `X1E80100`. All 12 cores boot | `PDArmPlatformExpert` |
| Keyboard and touchpad | I2C HID over the GENI I2C controller | `PDQcomGeniI2C`, `PDI2CHID`, `PDQcomTLMM` |
| USB | The DWC3 xHCI controllers | `RavynXHCIPort` |
| Storage | A USB disk or SD card reader. The internal NVMe shows up and reads, but PureDarwin does not install to it yet | `PDDesignWarePCI`, `IONVMEFamily` |
| PCIe | Both host controllers, with MSI | `PDDesignWarePCI` |
| ADSP | Boots from firmware the loader puts in memory | `PDQcomPAS`, `PDQcomGlink`, `PDQcomQRTR`, `PDQcomPDR` |
| Battery | Charge and state in Settings > Power | `PDQcomBattMgr` |
| USB-C | Connector and power delivery state over UCSI | `PDQcomUCSI` |
| CPU clocks | SCMI performance levels, throttled by the on-die temperatures | `PDQcomSCMI`, `PDQcomTsens` |
| CPU idle | PSCI retention and cluster idle | xnu |
| PMIC | Voltages and temperatures from the PMIC ADC | `PDQcomSPMI` |
| Display | Native scanout at 2944x1840, 60 or 90 Hz. Brightness in Settings, panel power with `displaymode` | `PDDRMmsm`, `PDQcomSPMI` |
| GPU | The Adreno X1-85. Argon composites on it, and apps get OpenGL ES through Mesa's freedreno driver | `PDDRMmsm` |
| Wi-Fi | The WCN7850. Scan, WPA2, DHCP | `PDQwx` (OpenBSD qwz) |
| Audio | None | - |
| Bluetooth | None | - |

**ADSP.** The ADSP is the DSP that runs the battery, USB-C and audio services. When it
boots, it takes over the USB-C ports and every USB device drops for a few seconds. So the
ADSP has to start before the root disk is in use, and its firmware can't come from the
root. xnu-loader loads the files in `\EFI\BOOT\firmware` into memory and gives them to the
kernel, and `PDQcomPAS` boots the ADSP from there.

**Wi-Fi.** `PDQwx` carries OpenBSD's qwz(4) driver for the WCN7850. The chip's firmware
is in the image at `/Library/Firmware/qwz`. Pick a network in Settings.

**GPU.** `PDDRMmsm` powers up the Adreno X1-85, boots its GMU and loads the zap shader,
then gives Mesa the same `msm` DRM interface that Linux has. The GPU firmware comes from
linux-firmware, under its Qualcomm license, and is in the image at `/Library/Firmware/qcom`:
the gen70500 SQE and GMU images and Lenovo's zap shader for this laptop.

**Power.** The desktop idles at about 11 to 12 W on battery. `PDQcomSCMI` sets the core
clocks and the cores go into PSCI retention when idle. With only the firmware clocks and
wfi, idle was about 20 W.

## Building

```
nix build .#image-arm64-yoga-slim7x-desktop
```

That's a disk image, `result/puredarwin-arm64-yoga-slim7x-desktop.img`, with a 256 MB EFI
system partition and a 4096 MB ext4 root. It carries configd, sudo, Mesa and the Argon
desktop. The Yoga's device tree is on the ESP as `EFI/BOOT/board.dtb`, built from Linux
6.14's `qcom/x1e80100-lenovo-yoga-slim7x.dts`.

There's also a RAM disk build:

```
nix build .#image-arm64-yoga-slim7x
```

The loader on its own:

```
nix build .#loader-arm64-yoga-slim7x
```

## Booting

0. Disable Secure Boot in the firmware setup.

1. Write the image to a USB stick or an SD card. Replace `/dev/sdX` with your disk, and
   check it twice: this wipes it.

   ```
   sudo dd if=result/puredarwin-arm64-yoga-slim7x-desktop.img of=/dev/sdX bs=4M conv=fsync status=progress
   ```

2. Plug it in and pick it in the firmware's boot menu (F12 while booting).

The firmware starts `\EFI\BOOT\BOOTAA64.EFI`, the Yoga build of xnu-loader, which hands the
kernel `\EFI\BOOT\board.dtb` as the device tree. The image's boot arguments are:

```
debug=0x218 -nogzalloc_mode keepsyms=1 serial=0 hid-legacy-shim=1 msgbuf=1048576
boot-uuid=<root UUID> gopconsole=1 vm_compression_limit=65536 use_contiguous_hint=0
```

You can change them in `EFI/BOOT/boot-args.txt`. Add `-v` to see the kernel log while it
boots.

The default account is an admin. There's no root password, so use `sudo`.

## Known Issues

* **The ADSP stays on.** Once it boots, PureDarwin never stops it. Stopping it or taking
  back its memory resets the whole laptop, on Linux too.
* **SD readers behind a dock.** If the card reader is in a USB-C dock with its own power,
  the firmware can miss it at boot and start the next entry. Power the dock from the
  laptop, or pick the disk with F12.
* **Root on the disk.** The root is found by `boot-uuid`, so don't change the root
  partition's UUID.
