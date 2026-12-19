# Running in QEMU

The flake ships runners so you don't have to remember QEMU invocations. Each is a `nix
run` app.

On x86, use `nix run .#kvm` whenever your computer has KVM (`/dev/kvm` exists). `nix run
.#vm` emulates the CPU with TCG. It works anywhere, but it's many times slower, so keep it
for computers without KVM and for testing TCG itself.

To run a release image you downloaded, see [Try a Release](../getting-started.md#try-a-release).
The runners also run straight from a tag, without a checkout:
`nix run github:PureDarwin/PureDarwin/v2026.12#kvm`.

## nix run .#kvm

The recommended runner on x86: the same system, accelerated, and set up for day-to-day use.

```
-machine q35,accel=kvm -cpu host -vga std
virtio-net with hostfwd tcp::2222-:22
```

The disk controller is selectable with `PUREDARWIN_VM_DISK`: the default is AHCI
(ich9-ahci with an ide-hd), or `virtio-blk-pci`. Being able to switch matters, because
the two exercise completely different driver paths.

With the network forward in place you can `ssh -p 2222 user@localhost` into the guest
once sshd is running. The images log in as `user`, not root, with the password set on the
first boot. `PUREDARWIN_VM_SSH_PORT` picks another port for a second machine.

The CPU model is `host`. Set `PUREDARWIN_VM_CPU`, or `PUREDARWIN_KVM_CPU`, which wins when
both are set, to change it, for example `host,-avx512f` to hide a CPU feature from the guest.

### GPU Acceleration

`PUREDARWIN_VM_VENUS=1` replaces the VGA device with a virtio-gpu that runs the guest's
Vulkan, and through it Metal and OpenGL, on your own GPU with Venus:

```
PUREDARWIN_VM_VENUS=1 PUREDARWIN_VM_DISPLAY="sdl,gl=on" PUREDARWIN_VM_DISK=virtio nix run .#kvm
```

Without `PUREDARWIN_VM_DISPLAY` it renders headless (`egl-headless`), which is what automated
tests use. The runner uses the Mesa from the flake for QEMU, so it doesn't depend on the
host's drivers. `PUREDARWIN_VM_SYSTEMGL=1` uses the host's instead.

## nix run .#vm

The runner for computers without KVM. It emulates the CPU, so it's slow.

```
qemu-system-x86_64 -M q35 -m 4096 -smp 4 -vga std \
  -cpu IvyBridge,vendor=GenuineIntel \
  -fw_cfg name=opt/ovmf/X-PciMmio64Mb,string=2048 \
  OVMF code and vars as pflash \
  -drive id=root,format=raw,file=<image> \
  qemu-xhci with USB keyboard and mouse \
  intel-hda with hda-duplex \
  -serial mon:stdio -no-reboot -no-shutdown
```

Notes on the choices:

* `IvyBridge`, because TCG works on some CPU models and fails on others, and this one is
  confirmed good (see [Running on Real Hardware](hardware.md)).
* `-vga std`, because virtio-gpu in Blt-only mode gives no early framebuffer.
* The extra PCI MMIO window, because the default is too small for what the firmware
  wants to map.
* `-no-reboot -no-shutdown`, so a panic leaves the machine on screen for you to read.

## nix run .#arm64-virt

```
qemu-system-aarch64 -machine virt,gic-version=3 -cpu neoverse-n2 \
  -smp 4 -m 4096 -boot order=c,strict=on \
  AAVMF code and vars as pflash \
  -device virtio-blk-pci,bootindex=1 \
  -device ramfb \
  virtio-net-pci with hostfwd tcp::2223-:22 \
  qemu-xhci keyboard and mouse \
  -display none
```

`neoverse-n2` is deliberate. `-cpu max` crashes the EDK2 firmware before it prints
anything, which looks exactly like a dead serial port and once wasted a lot of time.
`ramfb` is the display that works, and the virt machine also needs the xHCI keyboard for
input.

## nix run .#arm64-uefi and .#arm64-uboot

Two more arm64 runners kept for bringup work. One uses `virtio-gpu-pci` with a GTK
window, the other boots through U-Boot.

## Environment Variables

| Variable | Effect |
| --- | --- |
| `PUREDARWIN_IMAGE` | Image to boot. Otherwise the x86 runners look in `.` and then `./result/` for `puredarwin.img`, `puredarwin-minimal.img`, `puredarwin-wayland.img`, `puredarwin-wayland-minimal.img` and `puredarwin-wayland-dev.img`, in that order |
| `PUREDARWIN_VM_MEMORY` | Guest RAM in MB |
| `PUREDARWIN_VM_SMP` | CPU count |
| `PUREDARWIN_VM_VGA` | VGA device |
| `PUREDARWIN_VM_DISK` | `ahci` or `virtio` (kvm runner) |
| `PUREDARWIN_VM_CPU`, `PUREDARWIN_KVM_CPU` | CPU model and features, `host` by default under KVM |
| `PUREDARWIN_VM_VENUS` | `1` for the Venus virtio-gpu on the host GPU |
| `PUREDARWIN_VM_DISPLAY` | QEMU display, such as `sdl,gl=on`, `gtk` or `none` |
| `PUREDARWIN_VM_HOSTMEM` | Venus host memory window, `1G` by default |
| `PUREDARWIN_VM_RENDERNODE` | Host GPU for headless Venus, `/dev/dri/renderD128` by default |
| `PUREDARWIN_VM_SYSTEMGL` | `1` to use the host's GL and Vulkan drivers instead of the flake's Mesa |
| `PUREDARWIN_VM_AUDIODEV` | QEMU audio backend for the HD Audio device, such as `pipewire` or `pa`, `none` by default |
| `PUREDARWIN_VM_SSH_PORT` | Host port forwarded to the guest's SSH, `2222` by default |
| `PUREDARWIN_VM_QEMU` | The QEMU binary to run |
| `PUREDARWIN_VM_STATE_DIR` | Where OVMF variables are kept, default `./.puredarwin-vm` |
| `PUREDARWIN_OVMF_CODE`, `PUREDARWIN_OVMF_VARS`, `PUREDARWIN_OVMF_VARS_TEMPLATE` | Override the firmware |

A read-only image (a `result` symlink into the Nix store) is opened with `snapshot=on`
automatically, so you can boot a store path without copying it first.

## bhyve on a Host with an Unreliable TSC

PureDarwin's clock on x86 is the TSC, the CPU's own cycle counter, and both the kernel and
`mach_absolute_time()` in apps read it directly. That needs every CPU's TSC to agree. Most
machines keep them in step, but some don't, and bhyve passes the host's TSC straight through to
the guest, so on such a host a vCPU that moves to another host core reads that core's TSC and
time can jump backwards. 2026.12.1 and older then panic with `Non-monotonic time` in
`sched_prim.c` a few seconds into boot.

On FreeBSD, check the host first:

```
sysctl kern.timecounter.smp_tsc kern.timecounter.choice
```

`smp_tsc: 0`, or a negative quality next to `TSC` in the choice list, means the host doesn't trust
its own TSC. On such a host, pin each vCPU to its own host CPU, so the TSC each one reads never
changes under it:

```
bhyve -c 4 -p 0:0 -p 1:1 -p 2:2 -p 3:3 ...
```

A single vCPU pinned with `-c 1 -p 0:0` also works. Without pinning, newer kernels keep kernel time
moving forward in software, but apps can still see time step back, which audio and other
timing-sensitive programs notice. QEMU with KVM keeps the TSC in step itself, and PureDarwin lines
up Hyper-V's vCPUs at boot, so neither needs anything here.

## Working with a Writable Image

For anything that needs to persist, copy the image out of the store, or drive a qcow2
overlay on top of it. An overlay is the better default when you're iterating: it keeps
the pristine image intact and throwing away the overlay is a clean reset.
