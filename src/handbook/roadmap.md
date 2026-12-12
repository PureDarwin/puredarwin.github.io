# Roadmap

Where PureDarwin is going: what each upcoming release is planned to bring, what was
moved out of 2026.12, and the longer-term work grouped by theme with no dates. Plans
aren't promises: something ships in a release when it works, and otherwise it moves to
the next one.

## PureDarwin 2026.12

The first release in about 8 years is PureDarwin 2026.12, on Darwin 25.5. Its job is to
make what exists ready to hand to someone who isn't a developer: fix bugs, close the gaps
that make the system awkward to use, and get the main targets into a dependable state.
It ships as fully installed disk images, not an installer.

Where the targets stand:

* x86_64 boots to the Argon desktop on real hardware, with AMD, Intel and NVIDIA GPU
  drivers. It has the widest hardware support today. arm64 is a first-class target, not
  a port, it simply has fewer machines brought up so far.
* The Lenovo ThinkPad X13s (arm64) boots from USB with Wi-Fi and the Argon desktop.
* arm64 boots to a shell in QEMU, and that image is part of the release.
* The Orange Pi Zero 4 has booted to a desktop on hardware, set up by hand with no
  ready image, and it isn't tested continuously. The Zero 3 runs OpenGL on hardware, a spinning GL
  triangle, but a desktop
  hasn't been tested on it. Neither has release images yet. The Jetson TX1 has booted to the
  desktop, and
  more boards are being brought up.
* armv6 (the Raspberry Pi Zero) isn't part of the release.

See [Status](status.md) for the detail, and the
[2026.12 release notes](release-notes/2026.12.md) for what's on the images.

## After 2026.12

Releases come every month from now on, with maintenance releases in between. The next
monthly release is 2027.1, and until then maintenance releases (2026.12.1, 2026.12.2 and so
on) fix bugs in 2026.12 as they are needed.
[Releases](releases.md) explains the scheme.

### Planned for 2026.12.1

* Hardware video decode.
* Images for the Orange Pi Zero 3 and Zero 4.
* The MacroSilicon MS9133 USB display adapter on arm64, for boards with no display of
  their own.
* Shutdown and restart messages on screen. Once the desktop has started, the screen keeps
  its last frame during shutdown instead of handing the display back to the text console.
* Faster window resizing on older machines. On an Ivy Bridge laptop with HD 4000
  graphics, resizing a window is sluggish.
* Work that was in progress at the 2026.12 freeze and didn't make it, once it works:
  see Moved Out of 2026.12 below.

### Planned for 2027.1

* Keyboards that report each key on several USB interfaces typing it twice, and the empty
  menu bar on the Pentium Silver J5005. Either may land in a 2026.12 maintenance release
  first.
* Fingerprint login on real hardware. It's off by default in 2026.12: it worked in virtual
  machines, but on a Dell laptop the ControlVault reader never answered.
* Native ports of full browsers, Ladybird and Firefox. Until then, the built-in Web app
  is enough to browse and to download Firefox or Chrome for macOS.

### Moved Out of 2026.12

These were in progress at the 2026.12 freeze and come in later releases, in this order:

* Video in Web, decoded on the CPU through GStreamer and FFmpeg. It builds, but hasn't
  run on PureDarwin yet. It comes first, and hardware decode follows it.
* XWayland, to run X11 programs on the Wayland desktop. Most of it worked in test builds,
  and what's left is putting it on the images. It's planned for a maintenance release.
* The JavaScript JIT in Web. It should make pages faster, which still has to be measured.

Work for every release happens on `main`, like everything else.

## Longer Term

Each item says where it stands.

### Wi-Fi Through FreeBSD Drivers: In Progress

USB and PCIe Wi-Fi run on FreeBSD's drivers through PureDarwin's driver compatibility
layer. The Realtek RTL8192EU, RTL8852B and RTL8852C join WPA2 networks. On the
ThinkPad X13s, the Qualcomm WCN6855 works through its own driver. Fixes for the RTL8852
family are being prepared: its power states, and not joining open networks by itself.
Next are the Ralink RT3572 on FreeBSD's driver, the RTL8811AU, and MediaTek's MT7921 and
MT7922. The aim is one Wi-Fi stack for every adapter, so the older OpenBSD-based one can
go.

### Network Time: Done

Done in 2026.12: at boot `sntp` sets the clock as soon as a server answers, and `ntpd`
keeps it in step after that.

### GPUs on arm64 Boards: In Progress

The Adreno 690 on the X13s drives the panel and runs OpenGL through freedreno and
Vulkan through turnip. The
Orange Pi Zero 3 has a Mali-G31 driver that is off by default, and the Zero 4 has a
PowerVR driver.

### FreeBSD Drivers on Every Architecture: In Progress

The FreeBSD network drivers build for arm64, and the Intel e1000 driver gets a network
address on the arm64 virtual machine. The aim is the same drivers on the arm64 boards,
then on riscv64. What's left is the USB part of the shared driver layer, which was never
ported to arm64, so USB Wi-Fi adapters such as the Realtek ones work on x86_64 only for now.
USB Ethernet is not affected: PureDarwin's own USB network driver works on both.

### Multiple Displays: In Progress

A desktop stretched across several screens works in virtual machines, and the aim is the
same on real GPUs.

### A Bigger Boot Kernel Collection: Planned

The kernel collection the loader starts with is close to the 64 MiB the loader allows.
Drivers not needed to mount the root disk already go into a second collection, loaded
later. The aim is a loader that takes a larger collection, so this stops being a limit.

### Wine on Wayland: Planned

Wine uses its X11 driver on PureDarwin. Its Wayland driver runs, but the images are
built around X11. The aim is Wine as a full Wayland program, with X11 kept for
compatibility.

### Frameworks and Swift: In Progress

The built-in apps are AppKit apps, and the frameworks under them keep filling out. Swift
support has started and works in part. These frameworks are
what separate a Unix that boots from a Darwin that runs Darwin software.

### Newer Darwin Components: Planned

Move to newer versions of Apple's open source components where they work with the
project's own SDK.

### pdpkgs and Declarative Configuration: Planned

The long-term plan is to describe a PureDarwin system in one configuration file, the way
NixOS does, backed by a package collection called **pdpkgs**.

This can look like a detour. The other choice would be to invent a build system, which
means rebuilding cross-compilation from scratch. Cross-compilation is how the whole
system is produced, and we can't afford to break it. So we build on
Nix.

pdpkgs would be a package set that works like nixpkgs and falls back to nixpkgs wherever
it doesn't need to differ. Much of `nix/` would move into it over time.
`nix/image-contents.nix` is already a hand-made first draft of the idea.

This comes well after 2026.12. It's months of work, and doing it first would mean
rebuilding the build while trying to stabilise the system it builds.

### Application Packaging with Disk Images: In Progress

pdpkgs covers how the system is put together. Shipping an application to a user who
doesn't build from source is a separate question, and on Darwin the usual answer is a
disk image file, a DMG. The pieces are arriving: the images carry `hdiutil`,
`installer` and `pkgutil`, and `AppInstall` copies an app into `/Applications` once an
administrator approves. It also expands signed `.xip` archives and checks them.

### Updating an Installed System: Planned

Every image records the files it installed in `/var/db/pd-install`, with their owners,
modes and checksums. That list is what lets a future updater tell system files from your
own. There's no updater yet. Moving to a new release means writing the new image.

### Building on a Mac: In Progress

A full image has been built on an Intel Mac Pro, and PureDarwin has been built on Apple
silicon. Neither is tested regularly the way Linux builds are, so a Mac build may need
fixes along the way. The aim is a Mac that builds the whole system as reliably as Linux.
