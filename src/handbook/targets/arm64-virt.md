# arm64 QEMU virt

This is our arm64 development target. It boots to a shell, and the Wayland image boots
to a desktop.

## Building

```
nix build .#kernel.arm64.virt.release      # or .debug
nix build .#kernel.kexts-arm64
nix build .#kc.arm64.virt.release          # or .debug
nix build .#image-arm64-virt-minimal
nix run .#arm64-virt
```

`.#pd.arm64` holds the arm64 userland and ported software.

These images are built for the virt machine:

| Attribute | What it is |
| --- | --- |
| `.#image-arm64-virt-minimal` | A small root with zsh and toybox, debug kernel |
| `.#image-arm64-virt-minimal-release` | The same with the release kernel |
| `.#image-arm64-virt` | A normal disk image |
| `.#image-arm64-virt-debug` | The same with the debug kernel |
| `.#image-arm64-virt-wayland` | The Wayland session |
| `.#image-arm64-virt-wayland-debug` | The same with the debug kernel |
| `.#netboot-arm64-virt-minimal` | The loader, kernel collection and a RAM disk, for netboot |

## Running

`nix run .#arm64-virt` starts the image in QEMU with AAVMF, the arm64 UEFI firmware. It
looks for `puredarwin-arm64-virt.img` in the current directory, then in `result/`. Set
`PUREDARWIN_IMAGE` to boot another file:

```
nix build .#image-arm64-virt-minimal
PUREDARWIN_IMAGE=result/puredarwin-arm64-virt-minimal.img nix run .#arm64-virt
```

The serial console is on your terminal. Press `Ctrl-a x` to leave QEMU.

The runner gives the guest 4 CPUs and 4096 MB. It reads these variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PUREDARWIN_ARM64_VM_CPU` | `neoverse-n2` | The CPU model |
| `PUREDARWIN_VM_SMP` | `4` | The number of CPUs |
| `PUREDARWIN_VM_MEMORY` | `4096` | Memory in MB |
| `PUREDARWIN_VM_VGA` | `ramfb` | The display device, or `none` |
| `PUREDARWIN_VM_DISPLAY` | - | QEMU's `-display`, for example `none` |
| `PUREDARWIN_VM_VENUS` | - | Set to `1` for a virtio GPU with Venus (Vulkan) |
| `PUREDARWIN_ARM64_RESET_VARS` | `0` | Set to `1` to start from fresh UEFI variables |

It adds virtio-net with port 2223 on the host forwarded to port 22 in the guest, and an
xHCI controller with a USB keyboard and mouse. Anything after the command goes to QEMU.

`nix run .#arm64-uboot` boots the same image through U-Boot instead of UEFI firmware.
`nix run .#arm64-uefi` is a second UEFI runner.

## State

Boots to a shell from an ext4 root, with the platform expert, the GIC, the virtio devices
and xHCI input working. DHCP works on virtio-net. FreeBSD's e1000 driver (`PDFBSDem`) runs
here too and gets a DHCP lease.

## Machine Notes

**Use `-cpu neoverse-n2` or `cortex-a710`.** With `-cpu max`, the EDK2 firmware crashes
before printing anything. That looks like a silent serial port and a loader problem, and
it's neither. The `arm64-virt` runner already uses `neoverse-n2`.

**Use `-M virt,gic-version=3`.** The platform expects a GICv3.

**16K page granule.** The virt target uses 16K pages. That touches L2 block congruence,
the trustcache, `segLOWEST` handling and the TSD layout, all of which had to be fixed to
get here. A 4K page variant exists as the `virt4k` board (`.#kernel.arm64.virt4k.debug`,
`.#kc.arm64.virt4k.debug`), because Wine and FEX need 4K pages. It also has the same page
table layout as the Allwinner boards, so their kernel code can be single-stepped in QEMU.

**Display is ramfb.** The loader fills a 64-bit Video structure, and the kernel wants
`v_display == 0`. The virt machine also needs the xHCI keyboard for input.

**Timer interrupts.** The timer interrupt has to be routed as Group 0, delivered as an
FIQ. Routed any other way, the system stalls before reaching a shell.

## Root Filesystem Options

`image-arm64-virt` is a normal disk image with an ext4 root. `image-arm64-virt-minimal`
is a disk image too. The loader finds the ext4 root on the boot disk and publishes it.
`netboot-arm64-virt-minimal` is the one that really boots from a 512 MB RAM disk, with
`rd=md0` in its boot arguments. It's the same shape the board ramdisks use.

## Other Things Proven Here

JIT works. `MAP_JIT`, live code rewriting and cross-thread patching all pass, and asmjit
runs. Plain RWX mappings are refused by `vm_map_enter`, as they should be. Nothing on
the JIT side stands in the way of running an emulator on this target.

The `virtamp` board (`.#kc.arm64.virtamp.release`) is the virt kernel with an E cluster
and a P cluster, for the AMP scheduler. The Orange Pi Zero 4 uses it.
