# The fbsdkpi Layer

Writing a driver for every network card and GPU from scratch isn't realistic. FreeBSD
already has good drivers for many of them, and FreeBSD can also run Linux's GPU and Wi-Fi
drivers through its LinuxKPI. fbsdkpi brings both to XNU, so those drivers build as kexts
with no changes to their own source.

* **Where:** `src/Kernel/fbsdkpi`
* **Build helpers:** `src/Kernel/fbsdkpi/fbsdkpi.cmake`

## What It's Made Of

fbsdkpi is a stack. Each layer is code from another project, with PureDarwin's glue
between them:

```
the driver (FreeBSD's if_em, if_iwn, ... or Linux's amdgpu, i915, iwlwifi, ...)
  |
FreeBSD's LinuxKPI (freebsd/linuxkpi)    Linux kernel API on FreeBSD's
FreeBSD's net80211 (freebsd/net80211)    802.11 stack, for Wi-Fi drivers
drm-kmod (drm/)                          the DRM core, for GPU drivers
  |
Haiku's FreeBSD compatibility layer      FreeBSD's kernel API: buses, mbufs,
(haiku/freebsd_network, freebsd_iflib)   interfaces, taskqueues, iflib
  |
pd/                                      PureDarwin's glue for the above
  |
xnu/                                     the seam: IOKit classes and XNU calls
  |
XNU and IOKit
```

| Directory | Contents | Licence |
| --- | --- | --- |
| `haiku/` | Haiku's FreeBSD network and iflib compatibility code and its kernel utilities | MIT for Haiku's files, BSD for the FreeBSD files inside, see `haiku/LICENSE` |
| `freebsd/` | FreeBSD's LinuxKPI, net80211, crypto and some arm and arm64 code | BSD, see `freebsd/COPYRIGHT` |
| `netbsd/` | A few NetBSD architecture files | BSD |
| `drm/` | The drm-kmod build lists and PureDarwin's patches to drm-kmod and nouveau | see below |
| `pd/` | PureDarwin's glue: driver records, firmware, LinuxKPI glue, Haiku API stand-ins | MIT |
| `xnu/` | The IOKit side | MIT |

Everything below `xnu/` is built as FreeBSD kernel code and never sees an XNU header. The
`xnu/` directory is the only place the two meet. `pd_fbsd_os.cpp` there is "the xnu side of
the fbsdkpi seam".

## The Library Kexts

The layer is built once and shared, as library kexts that drivers link against:

| Kext | Bundle ID | What it carries |
| --- | --- | --- |
| `PDFreeBSDKPI` | `org.puredarwin.kpi.freebsd` | The core layer and iflib |
| `PDFreeBSDKPIUSB` | `org.puredarwin.kpi.freebsd.usb` | Haiku's FreeBSD USB shim, for drivers on a USB interface |
| `PDLinuxKPI` | `org.puredarwin.kpi.linux` | LinuxKPI, net80211 and the Wi-Fi glue, for every LinuxKPI driver |
| `PDDRM` | `org.puredarwin.kpi.drm` | The DRM core, TTM, dma-buf and the DRM-only LinuxKPI pieces |
| `PDDRMDri` | `org.puredarwin.driver.PDDRMDri` | `/dev/dri`, shared by every DRM kext. It's in the boot collection, so DRM kexts in the auxiliary collection can link to it |

A driver built `SHARED` links these and builds only its own code. Every object is compiled
with hidden visibility unless it's meant to be shared, so that names such as `printf`,
`malloc` and `wakeup` from FreeBSD code don't leak into the kexts loaded after it. The
shared layer exports its own.

There are exceptions:

* `PDFBSDawg`, the Allwinner Ethernet driver, links the whole layer in, because the
  sun50i collection carries no `PDFreeBSDKPI`.
* On x86_64 the DRM drivers link the DRM core, LinuxKPI and fbsdkpi from `PDDRM` and the
  libraries under it. On arm64 each DRM driver still carries its own copy.

## The IOKit Side

Each wrapped driver gets an IOKit class from `xnu/`. Which one depends on the kind of
driver:

| File | IOKit class | Used by |
| --- | --- | --- |
| `PDFBSDEthernet.cpp` | An `IOEthernetController`, or an `IO80211Controller` when built with `PDFBSD_WLAN=1` | Every `PDFBSD*` network driver |
| `PDFBSDWlan.cpp` | Answers Apple's 802.11 requests from the driver's net80211 station | The Wi-Fi drivers |
| `pd_fbsd_usb.cpp` | Drives one `IOUSBInterface`, its pipes and its device's control pipe | The USB drivers |
| `PDDRMDevice.cpp` | Owns the `IOPCIDevice` and runs the Linux driver's probe and attach | PCI GPU drivers |
| `PDDRMPlatformDevice.cpp` | Matches a device tree node by `compatible` and runs the Linux probe | SoC GPU drivers |
| `PDDRMFramebuffer.cpp` | An `IOFramebuffer` per lit display, whose memory is that display's scanout buffer | Every DRM driver |
| `pd_dri_cdev.cpp` | `/dev/dri`: each open gets its own minor and Linux file | `PDDRMDri` |

`PDDRMFramebuffer` is why the console, neuswc and the window server can draw straight into
what the GPU shows: they all draw into the buffer that KMS scans out.

## Firmware

Many devices need firmware loaded before they work. fbsdkpi handles it two ways:

* **Linked into the kext.** `pd/pd_firmware.c` implements FreeBSD's `firmware(9)` from
  images linked into the driver kext, as FreeBSD modules do, so no user-space helper is
  needed at boot.
* **Read from disk.** Some drivers load firmware files from `/Library/Firmware`. The Nix
  build copies them there from linux-firmware under the names the driver asks for. For
  example, `PDFBSDiwn` uses `iwnFirmwareBuild` and `PDFBSDrtw89` uses
  `rtw89FirmwareBuild`, both in `nix/image-contents.nix`.

If a Wi-Fi or GPU driver attaches but the device never comes up, missing firmware is the
first thing to check. Look for the driver's firmware messages with `dmesg`, and check that
the file it names exists under `/Library/Firmware`.

## Wrapping a FreeBSD Driver: A Worked Example

`PDFBSDem` wraps FreeBSD's `em` and `igb` Intel Ethernet drivers. It's the simplest full
example in the tree. Its directory has three things of its own:

1. **`dev/e1000/`**, FreeBSD's driver source, unchanged.

2. **`glue.c`**, which names the FreeBSD drivers to start. It's Haiku's glue file for the
   same driver:

   ```
   extern driver_t* DRIVER_MODULE_NAME(em, pci);
   extern driver_t* DRIVER_MODULE_NAME(igb, pci);

   HAIKU_FBSD_DRIVERS_GLUE(ipro1000);
   HAIKU_DRIVER_REQUIREMENTS(0);
   NO_HAIKU_FBSD_MII_DRIVER();
   NO_HAIKU_CHECK_DISABLE_INTERRUPTS();
   NO_HAIKU_REENABLE_INTERRUPTS();

   void
   __haiku_init_hardware()
   {
       driver_t *drivers[] = {
           DRIVER_MODULE_NAME(em, pci),
           DRIVER_MODULE_NAME(igb, pci),
           NULL
       };
       _fbsd_init_hardware_pci(drivers);
   }
   ```

3. **`CMakeLists.txt`**, which lists the sources and calls `add_fbsdkpi_driver`:

   ```
   include("${CMAKE_CURRENT_SOURCE_DIR}/../../fbsdkpi/fbsdkpi.cmake")

   add_fbsdkpi_driver(PDFBSDem
       CLASS PDFBSDem
       BUNDLE_IDENTIFIER org.puredarwin.driver.PDFBSDem
       INFO_PLIST "${CMAKE_CURRENT_SOURCE_DIR}/Info.plist"
       IFLIB
       SHARED
       INCLUDES "${CMAKE_CURRENT_SOURCE_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}/dev/e1000"
       SOURCES ${PDFBSDEM_SOURCES})
   ```

   `IFLIB` is for drivers written on FreeBSD's iflib. `SHARED` links the library kexts
   instead of copying the layer in.

Plus an `Info.plist` with the PCI IDs to match, the same IDs the FreeBSD driver lists.

To add another FreeBSD network driver the same way:

1. Copy the driver's source from FreeBSD into `dev/` in a new `PDFBSD<name>` directory.
   Keep its licence headers, and add a `LICENSE` file.
2. Write `glue.c`. If Haiku already carries the driver, start from Haiku's glue file.
3. Write `CMakeLists.txt`. Use `IFLIB` if the driver uses iflib, `LINUXKPI` if it's a
   Linux driver, or neither for a plain `ifnet` driver such as `PDFBSDrge`.
4. For a Wi-Fi driver, add `XNU_SOURCES` with `PDFBSDEthernet.cpp` and `PDFBSDWlan.cpp`,
   define `PDFBSD_WLAN=1` and depend on `IO80211Family`. `PDFBSDiwn/CMakeLists.txt` shows
   how.
5. Write the `Info.plist` with the device IDs.
6. Add the kext to `nix/lib/kexts.nix` with the architectures that build it and the
   collections that carry it.
7. Build it, boot an image with it, and check it started as shown in
   [Drivers](../drivers.md).

If the driver calls FreeBSD functions the Haiku layer doesn't have, the existing drivers
keep those few calls local to the driver rather than in the shared layer. `PDFBSDigc`,
`PDFBSDix` and `PDFBSDrge` all do this.
