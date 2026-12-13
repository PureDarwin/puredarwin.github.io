# Drivers

Drivers on Darwin are kernel extensions, or kexts. A kext is a bundle with an `Info.plist`
that says which hardware it wants, and a binary that IOKit starts when that hardware shows
up. This section explains how PureDarwin's kexts are laid out, where they came from, and
which hardware each one claims.

* [The fbsdkpi Layer](drivers/fbsdkpi.md) explains how FreeBSD and Linux drivers run on
  XNU unchanged, and how one is wrapped as a kext.
* [Graphics](drivers/gpu.md) covers the framebuffers, the DRM layer and the GPU drivers.
* [Storage and Filesystems](drivers/storage.md) covers AHCI, NVMe, SD cards and the
  ext4, APFS and HFS+ drivers.
* [USB, Input, Bluetooth and Audio](drivers/usb.md) covers xHCI, HID, Bluetooth and
  sound.
* [Networking](drivers/network.md) covers Ethernet and Wi-Fi, with both 802.11 stacks
  and the `wifiutil` tool.
* [Board and SoC Drivers](drivers/boards.md) covers the Allwinner, Qualcomm and NVIDIA
  Tegra drivers.

## Where Kexts Live

All kexts are in `src/Kernel/Extensions`, one directory each. The directory name is the
kext's name. A typical directory holds:

```
src/Kernel/Extensions/PDFBSDiwn/
  CMakeLists.txt    how to build it
  Info.plist        what it matches, and what it depends on
  glue.c            PureDarwin's glue, if it wraps another project's driver
  dev/              the other project's driver source, if any
  LICENSE           that project's licence, if any
```

`nix/lib/kexts.nix` is the master list. For each kext it says which architectures build
it (`x86_64`, `arm64`, `riscv64`) and which boot kernel collections include it. Each kext is
its own Nix derivation, so changing one rebuilds only that kext and the collections that
contain it. See [Kernel Collections](images/kernel-collections.md).

## How Kexts Are Named

The prefix tells you where a kext came from:

| Prefix | Meaning | Examples |
| --- | --- | --- |
| `IO...Family`, `Apple...` | Apple's open source families and drivers, from Apple's releases or through ravynOS | `IOStorageFamily`, `IOUSBFamily`, `AppleAPIC` |
| `Ravyn...` | From ravynOS, with our changes | `RavynAHCIPort`, `RavynXHCIPort`, `RavynHDAudio` |
| `PD...` | PureDarwin's own kexts | `PDACPIPlatform`, `PDE1000`, `PDUSBAudio` |
| `PDFBSD...` | A FreeBSD (or Linux) network driver on fbsdkpi | `PDFBSDem`, `PDFBSDiwn` |
| `PDDRM...` | A DRM GPU driver on fbsdkpi | `PDDRMamdgpu`, `PDDRMi915` |
| `PDQcom...`, `PDSun...`, `PDTegra...` | Drivers for one SoC family | `PDQcomSDHCI`, `PDSun50iSD`, `PDTegraXUSB` |

Lowercase names such as `ext4`, `apfs`, `hfs` and `msdosfs` are filesystems.

## How a Kext Finds Its Hardware

IOKit compares each new device with the `IOKitPersonalities` in every kext's `Info.plist`.
The keys that matter are:

* `IOProviderClass`, the kind of device: `IOPCIDevice`, `IOUSBInterface`,
  `IOPlatformDevice` for a device tree node, or `IOResources` for a kext that starts
  without any device.
* `IOPCIPrimaryMatch` or `IOPCIMatch`, a list of PCI IDs. Each ID is written device first,
  then vendor: `0x100E8086` is device `0x100E` from vendor `0x8086` (Intel). A mask after
  `&` says which bits count, so `0x00001002&0x0000ffff` means "any device from AMD".
* `IOPCIClassMatch`, a PCI class, such as `0x01080200` for NVMe.
* `idVendor` and `idProduct`, or `bInterfaceClass`, for USB. These are decimal in the
  `Info.plist`.
* `IONameMatch`, the `compatible` string of a device tree node, such as
  `allwinner,sun50i-h616-mmc`.

The tables in this section are taken from those keys. A device listed in an `Info.plist` is
one the driver will try to start on. It isn't a promise that the device works. Where the
tree records that something works on real hardware, the page says so.

## The Boot and Auxiliary Collections

Most kexts are linked into the boot kernel collection. The large ones, the DRM GPU drivers,
the Intel 10 gigabit driver and the USB Wi-Fi drivers, go into the auxiliary collection,
`/Library/KernelCollections/AuxiliaryKernelExtensions.kc`, instead.

After root is mounted, launchd runs `pdkext boot` from
`/System/Library/LaunchDaemons/org.puredarwin.pdkext.plist`. That loads the auxiliary
collection and starts each bundle ID listed, one per line, in `/etc/pdkext.load`. You can do
the same by hand:

```
pdkext load-aux /Library/KernelCollections/AuxiliaryKernelExtensions.kc
pdkext load org.puredarwin.driver.PDFBSDrun
```

`pdkext` prints the kernel's log and result for each request.

## Checking That a Driver Started

1. Find the device. `ioreg` lists the IOKit registry. To see every PCI device and the
   driver attached to it:

   ```
   ioreg -r -c IOPCIDevice
   ```

   Each device shows its `vendor-id` and `device-id`. Compare them with the driver's
   `Info.plist`.

2. Look for the driver's class:

   ```
   ioreg -r -c PDFBSDem
   ```

   No output means the driver never matched or never started.

3. Read the kernel log for its messages:

   ```
   dmesg | grep -i PDFBSDem
   ```

If the device is listed but no driver matched, check that the kext is in a collection for
your architecture in `nix/lib/kexts.nix`, and that the device's ID is in the `Info.plist`.
If the kext is in the collection but never matches anything, see the `Info.plist` trap in
[Kernel Collections](images/kernel-collections.md): an XML comment inside a `<dict>` can
silently cut properties off.
