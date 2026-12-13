# PureDarwin 2026.12: A Fresh Start

December 13, 2026 - [Vali](https://github.com/Vali0004)

![PureDarwin 2026.12 on a ThinkPad X13s running SuperTuxKart, with an Intel ThinkCentre on an
ultrawide monitor behind it](/img/news/2026/news-cover-2026-12-fresh-start.jpg)

In August, [The Road to 20.5.0](/news/The-Road-to-20-5-0.md) described a system getting ready for
its first release in eight years. A lot has changed since then, starting with the version number.
PureDarwin's kernel is now based on Apple's current XNU release, and the system reports itself as
Darwin 25.5, the kernel behind macOS 26.5. This post covers how we got here, who helped, and what
comes next.

## What Happened to 20.5

20.5.0 never shipped. It stayed a development image, and here's why.

26.5 started as a proof of concept. Its job was to show that the open source SDK could
build a current Darwin from Apple's newest XNU release. The plan was to keep 20.5 as the
release while 26.5 proved the idea.

26.5 ended up doing a lot more than that. It grew fbsdkpi, our layer for running
FreeBSD drivers on XNU. It's built on Haiku's FreeBSD network compatibility code, with
our own changes, and that code in turn provides FreeBSD's kernel interfaces to the
drivers. To make Haiku's code run, PureDarwin emulates the parts of Haiku's kernel API
it uses, such as its locks, threads, condition variables and areas. Together with
FreeBSD's LinuxKPI, this is how the Wi-Fi drivers and the drm-kmod GPU drivers run today.
NVIDIA's closed-source driver followed. The most recent addition is elftrans, which
runs x86_64 Linux programs on the Darwin kernel. It converts their system calls ahead of
time, then loads them with their own interpreter.

None of that would exist without other people's work. Thank you to the Haiku project,
whose MIT-licensed FreeBSD compatibility code fbsdkpi is built on, to the FreeBSD
project for LinuxKPI, libnv and the drivers themselves, to the drm-kmod maintainers for
their port of the Linux GPU drivers, and to Daniil Tatianin for uACPI, which our ACPI
platform driver is built on. [Name anyone else involved, for example people who helped
directly or answered questions.]

Meanwhile, small things kept stacking up on 20.5, and each one had to be done twice. Once 26.5
reached parity with 20.5, maintaining both stopped being worthwhile, so the work moved to
26.5 and 20.5 stayed where it was.

A lot of people helped get 26.5 there by testing it, and a lot of people helped in ways
they don't even know.

You can find a copy of 20.5 with the OSS SDK and changes to work with the XNU-12377 bootloader,
it's still the only version with "proper" arm32 support, and RPi3 + iPad 6.
It holds some ports I'm proud of, but don't have the time to do again.

You can find it in the main repo at this
[branch](https://github.com/PureDarwin/PureDarwin/tree/20-5-oss)

## What Happens to 26.5

So what even happens to 26.5, and why the scheme change?

This release is called PureDarwin 2026.12 (Darwin 25.5). The first number is the year and
month it ships, and the second is the Darwin kernel underneath it. 26.5 is the macOS
version that kernel belongs to, which is what we have been calling the work all along, and
what this post keeps calling it.

At the time of writing, it has been roughly three months since Apple released macOS 27,
and there is still no source code drop. If our version number is Apple's, then we can't
release until they do, and we don't know when or whether that happens.

I also want to be able to release hotfixes, as 2026.12.1 and so on, and not be tied to
Apple for that either.

Programs still see macOS 26.5 when they ask what they are running on, so nothing changes
for compatibility.

## New Contributors

PureDarwin isn't a one-person project anymore. Since the last post, several people have
landed work on `main`, and two of them have shaped the last four months.

**Tristan Ross** ([RossComputerGuy](https://github.com/RossComputerGuy)) did the
compatibility work that got Steam drawing its sign-in window, and Electron apps along
with it. That reached into AppKit, Foundation, CoreServices, SystemConfiguration and
libSystem. It also brought Metal and WindowServer work, remote layers presented through
dma-buf, OpenAL Soft with a CoreAudio backend, and a lot of Nix packaging. Thank you,
truly, for all the work you've done. I appreciate your time and effort.

**Joseph Diragi** ([TheNightmanCodeth](https://github.com/TheNightmanCodeth)) maintains
PureDarwin's Qualcomm ports. He brought PureDarwin up on the Lenovo ThinkPad X13s, a
Snapdragon 8cx Gen 3 laptop, and is now working on Snapdragon X Elite machines. On the
X13s that has meant USB on its DesignWare dwc3 controllers, Qualcomm GENI I2C, DesignWare
PCIe, nested buses in the arm64 platform expert, and most recently Wi-Fi, which now works.
He also took the Adreno driver I first designed for the MSM8916 and extended it to the X13s's
Adreno 690, so the X13s now runs OpenGL through freedreno and Vulkan through turnip, enough
for SuperTuxKart on its Vulkan renderer.
On the X Elite, the kernel now starts and gets through its early memory setup, and the
interrupt controller is next. Thanks man, I know you're really busy with work, and
I really appreciate all the help.

**Luiz Ribeiro** ([luizribeiro](https://github.com/luizribeiro)) filled in libSystem
exports that real software kept tripping over, such as the exc MIG routines, the ttyent
calls, vis and unvis, timingsafe_bcmp and the bootstrap lookups.

**Ariel Hartung** ([hariel1985](https://github.com/hariel1985)) added the keyboard layout
chooser in Settings, fixed ISO keys and keymaps in neuswc and the HD Audio command
rings, and added more libSystem exports. Good luck to RefyOS, and I hope our recent work
helps you out.

Thanks as well to [995qa](https://github.com/995qa), who set up the first GitHub CI
workflow.

And thanks to the people from PureDarwin's earlier years who answered when I came looking:
Simon Peter (probonopd), Ferdinand Klinzer (bart, hideout), Kevin Doyle (kevdoy) and Tyson Key
(vmlemon). Ferdinand handed over the Twitter account, Kevin the Discord, and all of them made sure
this release didn't forget where the project came from.

## What Landed

The short version of four months, by area. [Trim this later]

### No More Apple SDK

The last post called the SDK requirement a real barrier to contribution. Building
PureDarwin used to need a copy of Apple's macOS 11.3 SDK, which we can't redistribute and
you had to supply yourself. That requirement is gone. The build now assembles its own SDK
from the open source headers in the tree, plus a few reconstructed headers and stubs of
our own, so a clean Linux machine needs nothing but the repository and Nix. See
[The SDK](/handbook/building/apple-sdk.md) for how it's put together.

### The Desktop

Finder has context menus, ejects disks, copies in the background with a progress
window, and shows icons on the desktop. Settings, Disks and the other built-in apps have
filled out. Images now log in as a normal user instead of root, and the first boot asks
for a password.

### Themes

The whole interface can be themed from a bundle. A theme can change colours, fonts,
control artwork, effects such as gradients and shadows, window chrome, the Dock and the
menu bar, and it can include a small drawing plugin. PureDarwin's own look stays the
default.

### Graphics

Argon, the desktop, runs on the `neuswc` Wayland compositor. AMD cards work through
amdgpu on the RX 7800 XT and RX 7900 XTX, Intel works on Gen9 and Gemini Lake, and
nouveau drives a handful of older NVIDIA cards, all of them through drm-kmod and with
OpenGL. NVIDIA's own 580 driver now runs too, on Maxwell, Pascal and Volta cards, with
the `image-nvidia` image. In virtual machines, virgl and Venus both work, and an
extended desktop across several displays works there as well.

Metal is in progress. airjitd translates Metal to Vulkan, and IOSurface and OpenGL write
results back so that layers drawn on the GPU show up where the compositor expects them.
That last part is what got Steam's sign-in window drawing.

### Networking

Wi-Fi runs on FreeBSD's drivers through fbsdkpi, PureDarwin's driver compatibility layer,
which is built on Haiku's FreeBSD compatibility code. DNS now follows DHCP on real
hardware.

### pdlinux

pdlinux, or PDL for short, runs the whole of PureDarwin on a Linux kernel. It loads
Mach-O programs, translates Darwin system calls to Linux ones, and runs machd, its own
Mach daemon, so that ports, rights and messages behave the way they do under XNU.
Programs start through PureDarwin's dyld and use PureDarwin's frameworks, and GUI apps
get a real desktop on Wayland or X.

It started as a way to test PureDarwin faster, with more running at once, than booting
a virtual machine for every change. Then it grew. Along the way, while scrolling X, I came
across Tristan's project, [Brackish](https://github.com/LilithSemi/brackish).
Brackish is written in Zig, replaces launchd and
does a lot of things differently. We ended up working together, and each
runtime has improved the other.

Each project takes its own approach. pdlinux is closer to Waydroid: the whole system, launchd and
all, runs on the host's kernel, the way Waydroid runs a whole Android system. Brackish is closer to
Wine. Darling handles it differently again, by running XNU's code in userspace instead of in the
kernel. None of them work like xnulinux, which bolts XNU onto Linux. In my opinion that isn't really
running a Mac system on Linux, it's attaching one kernel to another.

### Running Darwin Software

Steam signs in, and Microsoft Word opens its window and menus, both on pdlinux. Word is
the demo milestone, so getting its content to draw is where much of the framework work
is going now. That includes a rewrite of Combine to match the original's binary
interface.

### Booting and Images

The full `image` boots from 64-bit UEFI, BIOS, and, in QEMU so far, 32-bit UEFI, all
from one disk. `image-sb` boots with Secure Boot turned on, through a shim signed by
Microsoft and a loader signed with the PureDarwin key, which you enroll once. It's built
locally for now, until the build server has a signing service. Besides ext4, the root can
be HFS+ or APFS, with `image-hfs` and `image-apfs`.

There are now two ways to get images. Releases are signed and published on GitHub, heavily
compressed, with a signed `SHA256SUMS`. Unstable builds come from Hydra, the build server:
every push to `main` gets built, and a while later Hydra publishes the new images, each with
Hydra's own checksum. Those are always close to the tree, but they aren't signed or put through
the full release testing.

### Boards

The NVIDIA Jetson TX1 has booted to the desktop, and its GPU work continues. The Orange
Pi Zero 4 has booted to a desktop on hardware from a hand-built setup, and the Zero 3 runs OpenGL
on hardware, though
a desktop hasn't been tested on it yet. The
Google Pixel 3a is in bring-up. The Snapdragon 410 (MSM8916) USB stick has working
Wi-Fi, among other things. riscv64 builds and is being brought up in QEMU.

The Lenovo ThinkPad X13s now has its own port, maintained by Joseph Diragi, with Wi-Fi working and
GPU acceleration on its Adreno 690: OpenGL through freedreno and Vulkan through turnip. The driver
grew out of the MSM8916 one, and Snapdragon X Elite machines are next: the
kernel starts on one and gets through its early memory setup. The Qualcomm QCM2290 is the newest port and boots to a serial shell.

## What's Next

The [Roadmap](/handbook/roadmap.md) says the next release is about making what exists
ready to hand to someone who isn't a developer, with x86_64 as the release target. Before
2026.12 ships:

* Everything that makes the system work lives in the repository and builds from it, with
  no hand-made overlays and no binaries we can't rebuild.
* Screenshot tests cover the desktop and the built-in apps, so a change that breaks how
  something looks is caught before it lands.
* A new user can get through the first boot on their own.
* There's a list of which programs work, which work in part and which don't, and each
  entry has a test behind it.
* The licensing and clean-room audit is finished, and every component's origin is
  written down.

2026.12 will ship as fully installed disk images rather than an installer. Until hardware
drivers are sorted out across more machines, an image you write to a disk or boot in a
virtual machine is the most reliable way to get a working system.

After that comes a request for comments on the release. [Say what it asks for and where
to answer.]

## How to Help

Grab an image and boot it. On a Linux machine with Nix, `nix build .#image-wayland` builds the
desktop, and `nix run .#kvm` boots it with KVM, which is much faster than plain emulation. [Getting
Started](/handbook/getting-started.md) has the full version. If it doesn't boot on your hardware,
that's worth a bug report. Real machines are where the interesting problems still live.

If your skills aren't in kernels, that's fine. Packaging is still the most useful thing a
new contributor can do, and [Contributing](/handbook/contributing.md) explains where to
start. Testing on hardware we don't own, reports about programs that do or don't run, and
artwork are all wide open, that last one especially.

Come and say hello on [Discord](https://discord.gg/9kz8XXRRcT).
