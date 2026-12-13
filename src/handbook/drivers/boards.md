# Board and SoC Drivers

On a PC, ACPI and PCI describe the hardware, and generic drivers find it. On an arm64 board
the hardware is described by a device tree, and many parts are particular to one family of
chips. This page lists the platform drivers and the drivers for each SoC family.

Every driver here matches a device tree `compatible` string through `IONameMatch`. To see
which nodes the kernel found, and whether a driver is attached to each, list the platform
devices:

```
ioreg -r -c IOPlatformDevice
```

## Platform Drivers

The platform driver describes the machine to the kernel: its interrupt controller, timers
and buses.

| Kext | Matches | What it is |
| --- | --- | --- |
| `PDACPIPlatform` | An `ACPI` platform | x86_64 machines. Built on uACPI, with the AML interpreter, SCI, events and sleep states |
| `AppleI386GenericPlatform`, `AppleAPIC`, `AppleI386PCI` | | Apple's x86 platform pieces |
| `PDArmPlatformExpert` | `AppleARM`, `ACPI`, `raspberrypi,3-model-b`, `raspberrypi,model-zero` | arm64 and arm machines: Apple devices, ACPI machines and the Raspberry Pis |
| `PDArmPCI` | `pci-host-ecam-generic` | Generic ECAM PCI host on arm64 |
| `PDEcamPCI` | `pci-host-ecam-generic`, `qcom,pcie-sc8280xp` | ECAM PCI host, and the DesignWare PCIe host on the Qualcomm SC8280XP |
| `PDRiscvPlatformExpert` | `riscv-virtio`, `qemu,virt`, `sophgo,sg2002` | QEMU's RISC-V virt machine and the Sophgo SG2002 |

`nix/boards.nix` lists the arm64 kernels that are built, one per board: `virt`, `virtamp`,
`virt4k`, `bcm2837`, `sun50i`, `t8010`, `s8000`, `t8103` and `sc8280xp`. The Pixel 3a (SDM670) uses the `sc8280xp` kernel. The
[Targets](../targets.md) section covers the boards themselves.

## Allwinner sun50i: H616 and H618

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDSun50iSD` | `allwinner,sun50i-h616-mmc` | The SD card controller. Register layout and command sequences follow FreeBSD's `aw_mmc`. Clock, gate and pin values came from a register dump of the board |
| `PDFBSDawg` | `allwinner,sun50i-h616-emac0`, `allwinner,sun50i-h616-emac`, `allwinner,sun50i-a64-emac` | Ethernet, FreeBSD's `if_awg` on fbsdkpi |
| `PDDRMpanfrost` | `allwinner,sun50i-h616-mali` | The Mali-G31 GPU, for Mesa's panfrost |

The sun50i build carries a launchd job that runs DHCP on the EMAC at boot, and a RAM disk
with Mesa's panfrost and `panfrostprobe` for testing the GPU.

## Allwinner sun60i: A733

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDSun60iDisplay` | `allwinner,tcon-tv` | Scanout through the TV TCON. Flips frames at the TCON's vertical blank |
| `PDPowerVR` | `allwinner,sun60i-a733-gpu`, `img,gpu`, `img,img-rogue` | The PowerVR BXM-4-64 GPU, for Mesa's PowerVR Vulkan driver. Firmware `rogue_36.56.104.183_v1.fw` is linked into the kext |
| `RavynXHCIPort` | `allwinner,sunxi-plat-dwc3`, `snps,dwc3` | USB through the DWC3 controller |

The PowerVR firmware comes from linux-firmware under Imagination's own redistribution
licence, `LICENSE.powervr`, beside the file.

## Qualcomm

### MSM8916 (the UZ801 USB stick)

The UZ801 is a 4G USB stick built on the MSM8916. Its board files are in
`src/Boards/msm8916-uz801` (`config`, `dt`, `firmware`, `lk2nd`, `tools`), and
`nix/msm8916-uz801.nix` builds its boot images and the runner that boots it from RAM
through lk2nd.

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDQcomSDHCI` | `qcom,sdhci-msm-v4` | The eMMC: set-up, card identification, block transfers |
| `PDQcomUSB` | `qcom,ci-hdrc` | The ChipIdea USB device controller, a `PDGadgetFamily` back end |
| `PDAdreno` | `qcom,adreno` | The Adreno GPU core: firmware load, A3xx register set-up, command processor, ring and fences |
| `PDQcomWCNSS` | | Loads the WCNSS (Pronto) Wi-Fi firmware, and provides SMD and SMEM for it |
| `PDFBSDwcn36xx` | `PDQcomWCNSS` | The Wi-Fi radio, Linux's `wcn36xx` (ISC) on LinuxKPI |
| `PDUZ801LED` | | The stick's status LEDs, as the sysctl `hw.pdled` |

Mesa's freedreno runs on the stick's Adreno through `PDDRMmsm` and `/dev/dri`. There's no
X11 on the stick.

### SC8280XP

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDQcomTLMM` | `qcom,sc8280xp-tlmm` | GPIO interrupts, as an `IOInterruptController` |
| `PDQcomGeniI2C` | `qcom,geni-i2c` | I2C on a GENI serial engine |
| `PDEcamPCI` | `qcom,pcie-sc8280xp` | The DesignWare PCIe host |
| `PDDRMmsm` | `qcom,adreno` | The Adreno GPU and the DPU display, for Mesa's freedreno |

## NVIDIA Tegra210 (Jetson TX1)

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDTegraSDMMC` | `nvidia,tegra210-sdhci` | The eMMC and SD slot. Read-only unless you boot with `pdtegrammcrw=1` |
| `PDTegraXUSB` | `nvidia,tegra210-xhci`, `nvidia,tegra210-xusb` | Power partitions, clocks, pads and Falcon firmware for the USB host. The xHCI itself is `RavynXHCIPort` |
| `PDTegraUSB` | `nvidia,tegra210-udc` | The ChipIdea USB device controller, a `PDGadgetFamily` back end |
| `PDTegraDisplay` | `nvidia,tegra210-dc` | The display controller |
| `PDDRMnouveau` | `nvidia,gm20b` | The GM20B GPU, through nouveau |

The Tegra drivers share excerpts of FreeBSD's Tegra210 clock, power management, xHCI and
pad control code, and NetBSD's polled I2C.

`PDTegraSDMMC` is read-only by default. Only boot with `pdtegrammcrw=1` when you mean to
write to the eMMC or SD card.

## When a Board Driver Doesn't Start

1. List the platform devices with `ioreg -r -c IOPlatformDevice`, and find the node by
   its name.
2. Compare the node's `compatible` property with the driver's `IONameMatch`. A device tree
   from a different kernel version can use a different string.
3. Check that the kext is in the collection the board boots. `nix/arm64.nix` holds the
   arm64 collection lists, and `nix/lib/kexts.nix` says which kexts are left out of the
   default collection (an empty `kc` list).
4. Read `dmesg` for the driver's messages.
