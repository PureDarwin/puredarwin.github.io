# Graphics

Graphics drivers come in three kinds on PureDarwin:

* **Framebuffers.** They show the picture the firmware set up, or a simple virtual one.
  No acceleration. Every machine with a display has one of these.
* **DRM drivers.** Full GPU drivers from Linux, run through fbsdkpi, or our own drivers
  written against a Linux DRM interface. They give `/dev/dri`, so Mesa can use the GPU.
* **SoC display and GPU drivers.** Our own drivers for the display engines of the arm64
  boards.

## Framebuffers

| Kext | Matches | What it does |
| --- | --- | --- |
| `IOGraphicsFamily`, `IONDRVSupport` | | Apple's graphics family. Closest release: IOGraphics-576.1 |
| `IOGOPFramebuffer` | A PCI device named `display`, or a platform `framebuffer` node | Shows the framebuffer the bootloader set up through UEFI GOP. From ravynOS |
| `PDVirtualFramebuffer` | Nothing. Opt in with the boot argument `pdvfb=` | A framebuffer in RAM, for machines with no display |
| `IOVirtIOGPU` | virtio-gpu, PCI `1af4:1050` and `1af4:1010` | QEMU's virtio-gpu, 2D scanout. Written from the VIRTIO 1.1 spec |
| `PDMS9133` | USB `345f:9133` | The MacroSilicon MS9133 USB 3.0 to HDMI adapter. Not in any boot collection |

`IOGOPFramebuffer` is the fallback everywhere. If a DRM driver fails to start, the system
keeps the GOP framebuffer, and the desktop still comes up, only slower.

## The DRM Layer

The PCI GPU drivers are Linux drivers from FreeBSD's **drm-kmod**, which is the Linux 6.14
DRM core and drivers on LinuxKPI. The Nix build fetches drm-kmod at a pinned commit, removes
the files we leave out, and applies the small patches in `src/Kernel/fbsdkpi/drm`:
`drm-kmod-pd.patch`, `drm-kmod-i915-pd.patch`, `drm-kmod-radeon-pd.patch` and
`linux-nouveau-pd.patch`. The `*-sources.cmake` files there list which of drm-kmod's files
each driver builds. For example, amdgpu leaves out SI and CIK display, RDNA4, vkms and HDCP.

`src/Kernel/fbsdkpi/drm/src` holds PureDarwin's own pieces of the DRM layer, such as the
`/dev/dri` character device, dma-buf and the GEM helpers.

Every DRM driver gives you:

* `/dev/dri/card0` and `/dev/dri/renderD128`, through `PDDRMDri`.
* A `PDDRMFramebuffer` for each lit display, which the console, neuswc and the window
  server draw into.

## GPU Drivers

| Kext | Source | Matches | Notes |
| --- | --- | --- | --- |
| `PDDRMamdgpu` | drm-kmod amdgpu | Any AMD (`1002`) display-class PCI device | Polaris starts without a PSP, with its VBIOS from the ACPI VFCT table. Boot argument `pdamdgpu_intr_off=1` leaves the interrupt off, to tell interrupt problems from other freezes |
| `PDDRMradeon` | drm-kmod radeon | AMD `6720` to `677f` (three masked ranges) | Older AMD GPUs. The module is named `radeonkms`, as in drm-kmod |
| `PDDRMi915` | drm-kmod i915 | 295 Intel device IDs | Attaches by default. Boot argument `pdi915=0` leaves the GPU to the GOP framebuffer, for debugging |
| `PDDRMnouveau` | Linux nouveau | Any NVIDIA (`10de`) or `12d2` display-class device, and the Tegra `nvidia,gm20b` | On arm64 it brings nouveau up on the Tegra X1 as a device tree device |
| `PDNVLoader` | NVIDIA's closed resource manager from the 580 driver package | Any NVIDIA display-class device, as `PDNVGPU` | Links NVIDIA's binary object into the kernel unmodified, through our ELF loader `pd_elf_rel`. Builds against NVIDIA's MIT interface headers |
| `PDDRMnvidia` | NVIDIA's `nvidia-drm` from the 580 package, unmodified | `PDNVGPU` | The DRM side of the NVIDIA driver, over drm-kmod and `PDNVLoader` |
| `PDNVUVM` | NVIDIA's `nvidia-uvm` from the 580 package, MIT files only | `PDNVGPU` | The package's one GPL file, `uvm_common.c`, is replaced by our own |
| `PDDRMvirtio` | PureDarwin's own | `IOVirtIOGPU` | The Linux virtgpu interface over `IOVirtIOGPU`, so Mesa's virgl and Venus drivers work in QEMU |
| `PDDRMmsm` | PureDarwin's own, clean room | `qcom,adreno` | Qualcomm Adreno over the Linux msm interface, for Mesa's freedreno. Includes display on the SC8280XP |
| `PDAdreno` | PureDarwin's own | `qcom,adreno` | The Adreno core on the MSM8916: firmware load, A3xx register setup, command processor, ring and fences |
| `PDDRMpanfrost` | PureDarwin's own, clean room | `allwinner,sun50i-h616-mali` | Mali Bifrost over the Linux panfrost interface, for Mesa's panfrost on the H616 and H618 |
| `PDPowerVR` | PureDarwin's own, with Imagination's interface headers unmodified | `img,gpu`, `img,img-rogue`, `allwinner,sun60i-a733-gpu` | The PowerVR BXM-4-64 on the Allwinner A733, for Mesa's PowerVR Vulkan driver. Its firmware is linked into the kext |

NVIDIA cards match both `PDDRMnouveau` and `PDNVLoader`. Only the `kc.nvidia` collection
carries NVIDIA's driver: it adds `PDNVLoader` to the boot collection, and `PDDRMnvidia` and
`PDNVUVM` to the auxiliary collection. `PDNVUVM` is what CUDA opens as `/dev/nvidia-uvm`.

### The Intel ID List

`PDDRMi915/Info.plist` lists 295 device IDs, all with vendor `8086`. Their device IDs
begin with one of these two-digit prefixes:

`01`, `04`, `0a`, `0c`, `0d`, `0f`, `16`, `19`, `1a`, `22`, `31`, `3e`, `45`, `46`, `4c`,
`4e`, `59`, `5a`, `7d`, `87`, `8a`, `9a`, `9b`, `a7`, `b6`.

A matching prefix isn't enough, because not every ID under a prefix is listed. For an exact answer,
search the file for your device ID. Find your device ID with `ioreg -r -c IOPCIDevice`, then build
the match string device first, vendor second:

```
grep -i 0x9a498086 src/Kernel/Extensions/PDDRMi915/Info.plist
```

## SoC Display Drivers

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDSun60iDisplay` | `allwinner,tcon-tv` | The A733 TV TCON. Flips the frames PowerVR's Vulkan display output draws |
| `PDTegraDisplay` | `nvidia,tegra210-dc` | The Tegra210 display controller. Shares FreeBSD's Tegra210 clock and power code and NetBSD's polled I2C with `PDTegraXUSB` and `PDDRMnouveau` |

## IOSurface and the GPU

`PDIOSurface` provides `IOSurfaceRoot`, an `IOAccelerator` named `PDAccelerator`, and the
`PDShaderBridge` that `airjitd` uses to run Metal shaders. It's described in
[Windows, Surfaces and Metal](../frameworks/display.md).

## Checking a GPU Driver

1. Check that the driver attached:

   ```
   ioreg -r -c PDDRMamdgpu
   ```

   Use the driver's own class name: `PDDRMi915`, `PDDRMnouveau` and so on.

2. Check that `/dev/dri` exists:

   ```
   ls -l /dev/dri
   ```

3. Run `drmprobe`. It checks `/dev/dri` end to end without libdrm: version, GPU info, a
   mapped GEM buffer, then PRIME, syncobj and sync_file passing. It uses
   `/dev/dri/renderD128` unless you name another node:

   ```
   drmprobe
   drmprobe /dev/dri/renderD129
   ```

   Every failed step prints a line starting with `drmprobe:` and the step that failed,
   such as `drmprobe: ... gem create failed: ...`.

4. Draw something. `pdgltri` draws a GLES2 triangle offscreen with Mesa and reads it back
   to check the GPU's result. `pdglspin` draws a spinning triangle on the GPU and shows each
   frame on the console framebuffer.

If step 1 fails, the driver didn't match or its probe failed. Look in `dmesg` for the
driver's name. If the GPU driver is in the auxiliary collection, also check that the
auxiliary collection loaded, as described in [Kernel Collections](../images/kernel-collections.md).
