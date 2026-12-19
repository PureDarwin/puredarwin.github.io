# Status

What works today. This page changes often, and it covers facts while the
[Roadmap](roadmap.md) covers plans. It describes `main` at the time of
[PureDarwin 2026.12](release-notes/2026.12.md). The release notes say what's on the
release images.

In the tables, **yes** means it works and **partial** means it works with limits or known
bugs. **no** means it's not there yet, and **-** means it doesn't apply to this target.

## Core System

| | x86_64 | arm64 virt | ThinkPad X13s |
| --- | --- | --- | --- |
| Kernel builds | yes | yes | yes |
| Boots to a shell | yes | yes | yes |
| ext4 root | yes | yes | yes |
| launchd and XPC | yes | yes | yes |
| Desktop | yes | yes, built locally | partial, Argon is in the image, apps get OpenGL and Vulkan on the GPU |
| Release image | yes | `arm64-virt-minimal` | yes, not built by Hydra yet |
| Runs on real hardware | yes | - | yes |

The kernel is Darwin 25.5.0, built from Apple's XNU 12377 sources.

On other arm64 hardware, the Jetson TX1 has booted to the desktop. The Orange Pi Zero 4 has booted to a
desktop on hardware, though it isn't tested continuously. The Zero 3 runs OpenGL on hardware, a
spinning GL triangle, but a desktop hasn't been tested on it.
Neither has release images yet, those come in 2026.12.1. Other boards are being brought up. See
[Targets](targets.md). The Raspberry Pi 3 and the iPad 6 booted on PureDarwin's older Darwin 20.5
tree only.

The Raspberry Pi Zero (armv6) builds a kernel, but isn't part of the release. Its SD card
driver was taken out of the tree until the origin of its code is confirmed.

## Booting

| | Status |
| --- | --- |
| UEFI, 64-bit | yes, through xnu-loader |
| UEFI, 32-bit | partial, reaches the root mount in QEMU. The full image carries `BOOTIA32.EFI` next to `BOOTX64.EFI` |
| BIOS | yes, with the full `image` |
| Secure Boot | boots, with `image-sb`: a shim signed by Microsoft, then a loader signed with the PureDarwin key, which you enroll once. The loader does not check the kernel or its other files yet, see [Secure Boot](images/secure-boot.md#what-secure-boot-checks-today) |
| Started by another bootloader | yes, the loader also starts from GRUB and from QEMU's `-kernel` |

## Filesystems

| | Status |
| --- | --- |
| ext4 | yes, with a journal. PureDarwin's own code, and in the past the source of subtle bugs |
| HFS+ | yes. `image-hfs` uses it to narrow down filesystem bugs, and so Mac users can open the image |
| APFS | partial, `image-apfs` boots with an APFS root. Not feature complete, and its tools are missing |
| msdosfs | yes |

## Networking

| | Status |
| --- | --- |
| DHCP, DNS, TCP clients | yes, end to end through configd and IPConfiguration |
| sshd | yes |
| virtio-net | yes |
| Intel e1000 family (FreeBSD `em`) | yes, also on arm64 virt |
| Intel I225 and I226 (FreeBSD `igc`) | builds, not yet tested on hardware |
| Realtek RTL8111/8168 | yes |
| Realtek RTL8125 and RTL8126 (FreeBSD `rge`) | builds, not yet tested on hardware |
| Wi-Fi, Realtek RTL8852B and RTL8852C (FreeBSD `rtw89`) | yes. Fixes for power states and for joining open networks by itself are not on `main` yet |
| Wi-Fi, Qualcomm WCN6855 (`PDQwx`, ThinkPad X13s) | yes |
| Wi-Fi, Realtek RTL8192EU USB (FreeBSD `rtwn`) | yes, joins WPA2 networks with DHCP |
| Wi-Fi, Ralink RT3572 USB | yes with the OpenBSD `run` driver. The FreeBSD `run` driver attaches and scans, joining is in progress |
| USB Ethernet, CDC NCM and ECM (`PDUSBNCM`) | yes, including the ASIX AX88179A |
| Network time (ntpd, sntp) | yes: sntp steps the clock at boot, ntpd keeps it in step |
| LAN78xx (Pi 3, older Darwin 20.5 tree) | partial |

The FreeBSD drivers run on `fbsdkpi`, PureDarwin's driver compatibility layer, which is
built on Haiku's FreeBSD compatibility code.
Wi-Fi is managed with `wifiutil` and from the menu bar. `pd_wlan_debug` turns on the
Wi-Fi stack's tracing, see [Debugging](debugging.md#wi-fi).

## Graphics and Desktop (x86_64)

| | Status |
| --- | --- |
| Argon desktop | yes. The `neuswc` Wayland compositor with the menu bar, Dock, Files, Terminal, Settings and other built-in apps |
| AMD GPUs (amdgpu through drm-kmod) | yes on the RX 7800 XT and RX 7900 XTX, with `radeonsi` OpenGL. Polaris (RX 400 and 500) starts without the PSP, confirmed on an RX 550 (Polaris 12) passed through to a Proxmox VM, see [#283](https://github.com/PureDarwin/PureDarwin/issues/283) |
| Intel GPUs (i915 through drm-kmod) | partial. Gen9 and Gemini Lake work, newer generations vary |
| NVIDIA GPUs (nouveau through drm-kmod) | yes on the Quadro 410, Quadro K620, GeForce 9500 GT and GeForce 7900 GS, with OpenGL |
| NVIDIA GPUs (NVIDIA's 580 driver) | yes on a Quadro K620 (Maxwell) and a Tesla P100 (Pascal), with `image-nvidia`. GeForce cards need retesting, see [#241](https://github.com/PureDarwin/PureDarwin/issues/241) |
| Firmware framebuffer | yes, the fallback on every machine |
| virgl and Venus in VMs | yes |
| Mesa llvmpipe | yes |
| Multiple displays | partial, extended desktop in VMs, real GPUs in progress |
| USB display adapters (MacroSilicon MS9133) | driver in the tree, not yet tested |
| Adreno 690 (ThinkPad X13s) | yes, the panel through the display controller, OpenGL through freedreno and Vulkan through turnip |
| Xorg | not on the desktop images. XWayland is planned for a maintenance release |
| GTK3 | yes |
| WebKitGTK | yes |

## Applications and Toolchains (x86_64)

| | Status |
| --- | --- |
| zsh, toybox, core userland | yes |
| Wine, GUI applications | yes |
| In-guest clang, cmake, ninja, meson | yes |
| In-guest rustc | yes |
| Nix inside PureDarwin | partial, a port builds derivations in the guest |
| Audio (Intel HDA) | yes, on Intel controllers only. AMD and other HD Audio controllers have no sound yet, planned for 2026.12.1 |
| Input (PS/2, USB) | yes |
| MacBook SPI keyboard and trackpad (`PDAppleSPITopcase`) | driver in the tree, not yet tested on hardware |
| USB cameras (`PDUSBVideo`) | in the tree, not yet tested for the release |
| Bluetooth LE keyboards and mice (`pdbluetoothd`) | experimental, not yet tested for the release |
| Fingerprint login (Broadcom ControlVault) | in the tree, not yet tested for the release |
| sudo | yes, for members of `admin` |
| Crash reports | yes, `.ips` files in `Library/Logs/DiagnosticReports` |
| Installing apps into `/Applications` | yes, with an administrator's approval |

## Frameworks

| | Status |
| --- | --- |
| CoreFoundation | yes, Apple's portable CoreFoundation from its Swift releases |
| objc4 and libobjc | yes |
| libc++, libc++abi, libunwind | yes, LLVM 21 |
| Foundation | partial, grown from NeoDarwin's small first Foundation |
| AppKit | partial, started from Cocotron. The built-in apps are AppKit apps |
| Unmodified macOS apps | partial, a select few run, including Firefox |
| Security | yes, including `trustd` |
| SystemConfiguration | yes, configd runs and drives DHCP |
| DiskArbitration | yes |
| IOKit | yes, the real IOKit.framework built from IOKitUser |
| CoreGraphics, Onyx2D, CoreText | partial, started from Cocotron |
| Swift | partial, with swift-foundation and the AppKit overlay |
| Sandbox | yes, profiles are enforced |
| Metal | partial, through `airjitd`: on Vulkan, or on the CPU when there's no Vulkan. OpenGL only when forced with `AIRJITD_OPENGL` |

Per-machine detail, including which Intel and AMD platforms have been tried, is in
[Running on Real Hardware](images/hardware.md).

## Known Issues

* The boot kernel collection is close to the 64 MiB limit the loader allows. New drivers
  that aren't needed to mount root go into the auxiliary kernel collection.
* Building on a Mac works, and a full image has been built on an Intel Mac Pro, but it's very
  slow and isn't tested regularly. Linux is the build host every release is tested on.
* No sound on AMD machines or other HD Audio controllers that aren't Intel's.
* Full screen doesn't work, and clicking a running app in the Dock doesn't bring it forward.
* Sleep isn't there yet, and the power button does nothing on the IdeaPad.
* Terminal opens at every login, on purpose, until 2027.1 at the latest.
* The full list for the release is in the
  [2026.12 release notes](release-notes/2026.12.md#known-issues).
