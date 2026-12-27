# Getting Started

This page takes you from a Linux machine to PureDarwin running in a virtual machine.

There are two ways in. **Try a release** if you want to use or test PureDarwin: you download
a signed, prebuilt image and boot it, with nothing to build. **Build from source** if you want
to work on PureDarwin or need something newer than the last release.

## Try a Release

This is the recommended way to start. Release images are built and tested by a maintainer
and signed with a hardware key, see [How Releases Are Signed](releases.md#how-releases-are-signed).

### What You Need

* **A Linux computer with Nix**, with flakes turned on
  (`experimental-features = nix-command flakes` in your Nix configuration). Nix only runs the
  virtual machine here, so you don't need a checkout of the repository or any disk space for
  a build.
* **KVM**, on an x86 computer. Check that `/dev/kvm` exists. Without it the machine is
  emulated, and a desktop boot takes many minutes instead of seconds.
* **zstd**, to unpack the image.

### Download and Check the Image

Take the newest release from the
[releases page](https://github.com/PureDarwin/PureDarwin/releases). For a first try, take the
**wayland** image, the desktop: `puredarwin-wayland-<release>-x86_64.img.zst`. Also download
`SHA256SUMS`, `SHA256SUMS.sig` and `allowed_signers`. The release notes of each release, such
as [2026.12](release-notes/2026.12.md#verifying-the-images), walk through checking them. In short:

```
ssh-keygen -Y verify -n puredarwin-release -f allowed_signers -I release@puredarwin.org -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

The first command must print `Good "puredarwin-release" signature`, the second `OK` for the
image.

Then unpack it, and keep the unpacked file as a clean copy. The virtual machine writes to the
image it boots, so boot a copy:

```
zstd -d puredarwin-wayland-*-x86_64.img.zst -o puredarwin.img
cp puredarwin.img pd.img
```

### Boot It

Run the virtual machine straight from the release's tag, here `v2026.12`. Nix fetches the
runner and QEMU, nothing is built:

```
PUREDARWIN_IMAGE=$PWD/pd.img nix run github:PureDarwin/PureDarwin/v2026.12#kvm
```

That gives a window with the desktop and the serial console in your terminal. For GPU
acceleration in the guest, through Venus on your own GPU, and the faster virtio disk:

```
PUREDARWIN_IMAGE=$PWD/pd.img PUREDARWIN_VM_VENUS=1 PUREDARWIN_VM_DISPLAY="sdl,gl=on" \
  PUREDARWIN_VM_DISK=virtio PUREDARWIN_VM_AUDIODEV=pipewire PUREDARWIN_VM_MEMORY=8192 \
  nix run github:PureDarwin/PureDarwin/v2026.12#kvm
```

The runner brings its own Mesa for QEMU, so this works the same on NixOS and on other
distributions. Drop `PUREDARWIN_VM_AUDIODEV=pipewire` if your computer doesn't use PipeWire.
[Running in QEMU](images/running.md) lists every setting.

On the first boot the system asks you to set the password of its user,
[First Boot](user-guide/first-boot.md) walks through it. To reset the machine, copy
`puredarwin.img` over `pd.img` again.

To run it on a real computer instead, write the unpacked image to a USB stick, as
[Writing and Booting an Image](release-notes/2026.12.md#writing-and-booting-an-image)
describes.

## Build From Source

### What You Need

* **A Linux computer with Nix.** Nix is the package manager PureDarwin's build is
  written in. PureDarwin is developed on NixOS, but any Linux distribution with Nix
  works. Turn on flakes by setting
  `experimental-features = nix-command flakes` in your Nix configuration.
* **Disk space.** A full image build pulls in a cross compiler, LLVM, Mesa and a
  desktop. Plan for 60 GB or more.

You won't need any files from Apple. The build makes its own SDK, the set
of headers programs are compiled against, from open source headers. See
[The SDK](building/apple-sdk.md).

Linux is the build host we test every release on. Macs work too: a full image has been
built on an Intel Mac Pro, and PureDarwin has been built on Apple silicon, but Mac builds
aren't tested as regularly and may need fixes along the way.

### Build an Image

Get the code and build the wayland image. It's not the quickest way to a prompt, but  it
will give you the closest to a full operating system.

```
git clone --recurse-submodules https://github.com/PureDarwin/PureDarwin
cd PureDarwin
nix build .#image-wayland
```

The result is a raw disk image under `result/`. The other images, such as the desktop,
are listed in [Image Flavours](images/flavours.md).

One thing to know before your first build. Nix reads the repository through git, so
**a file you haven't added to git doesn't exist for the build**. If a change seems to
have no effect, run `git status` first.

### Boot It

```
nix run .#kvm
```

This starts QEMU, a machine emulator, with KVM, UEFI firmware, 4 GB of memory and the serial
console in your terminal, and forwards port 2222 on your computer to the guest's SSH port. It
finds the image in `result/` by itself, and boots it without changing it, because files in
the Nix store are read-only. To keep changes, copy the image out and make it writable.

Use KVM whenever your computer has it. Only if it doesn't, use `nix run .#vm`, which
emulates the CPU and is much slower.

A good boot prints kernel messages, starts every CPU, mounts the root filesystem, starts
launchd and leaves you at a `#` prompt. [What a Healthy Boot Looks
Like](images/hardware.md#what-a-healthy-boot-looks-like) lists each step and what it
means if a boot stops there. Once you've a prompt, try:

```
uname -a
sw_vers
ioreg -l | head
fastfetch
```

If it doesn't get that far, [Debugging](debugging.md) explains how to read the boot.

## Building One Part

You don't need to build a whole image to work on one part of the system. Disk images are the flake's
packages, and everything else is grouped by kind:

```
nix build .#kernel.kernel          # the x86_64 kernel
nix build .#kernel.kexts           # its kernel extensions
nix build .#kc.default             # the kernel and extensions linked together
nix build .#pd.x86_64.libSystem    # one library
nix build .#pd.x86_64.zsh          # one ported program
nix build .#pd.arm64.zsh           # the same program for arm64
```

`nix flake show` lists everything. [The Nix Flake](building/flake.md) explains the
names.
