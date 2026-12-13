# Storage and Filesystems

A disk reaches a mounted filesystem through three layers of kexts:

```
controller driver      AHCI, NVMe, IDE, virtio, SD, USB mass storage
  |
IOStorageFamily        block storage, partitions, the /dev/disk nodes
  |
filesystem             ext4, APFS, HFS+, FAT, ISO 9660
```

## Controllers

| Kext | Matches | Architectures | Notes |
| --- | --- | --- | --- |
| `RavynAHCIPort` | Any AHCI controller (PCI class `0x010601`) | x86_64, arm64 | From ravynOS. Its build file describes it as polling-based and using slot 0 only |
| `IONVMEFamily` | Any NVMe controller (PCI class `0x010802`) | x86_64, arm64 | PureDarwin's own |
| `IOATAFamily`, `IOATABlockStorage` | | x86_64 | Apple's ATA family. Closest release: IOATAFamily-256.40.1 |
| `AppleIntelPIIXATA` | Intel PIIX3 IDE (`8086:7010`), ICH7, ICH7-M, ICH8 and ESB2 ATA and SATA | x86_64 | Apple's driver. Re-scans drives ignoring a stale error bit after reset, which QEMU's IDE needs |
| `IOVirtIOBlock` | virtio-blk, `1af4:1042` and `1af4:1001` | all | QEMU's virtio disk. Written from the VIRTIO 1.1 spec |
| `PDHyperV` | Hyper-V VMBus storage and network channels | x86_64 | For WSL2 and Hyper-V virtual machines |
| `IOSCSIArchitectureModelFamily` | | | Apple's SCSI family. It's in the tree but not in `nix/lib/kexts.nix`, so the Nix build doesn't build it |
| `IOCDStorageFamily`, `IODVDStorageFamily`, `IOBDStorageFamily` | | | Apple's optical disc families |
| `PDSun50iSD` | `allwinner,sun50i-h616-mmc` | arm64 | The Allwinner H616 SD and eMMC controller |
| `PDTegraSDMMC` | `nvidia,tegra210-sdhci` | arm64 | The Tegra210 SD controller |
| `PDQcomSDHCI` | `qcom,sdhci-msm-v4` | arm64 | The MSM8916 eMMC |
| `PDDiskImages2` | | | RAM-backed disk images, the way `diskimagescontroller` and `diskimagesiod` use them. Setup Assistant goes through it |

USB sticks and disks use `IOUSBMassStorageClass` in `IOUSBFamily`, which matches any USB
interface of class 8. `RavynXHCIPort` also has its own bulk-only mass storage driver, for
booting from USB when there's no SATA disk. See [USB, Input, Bluetooth and Audio](usb.md).

## Partitions

`IOStorageFamily` reads these partition schemes:

* GUID partition tables (`IOGUIDPartitionScheme`)
* MBR (`IOFDiskPartitionScheme`)
* Apple partition maps (`IOApplePartitionScheme`), also on CDs
* Apple labels (`IOAppleLabelScheme`)

Each partition becomes an `IOMedia` object and a `/dev/diskNsM` node. `apfs` adds its own
scheme on top, for the volumes inside an APFS container.

## Filesystems

| Kext | Filesystem | Source | Notes |
| --- | --- | --- | --- |
| `ext4` | ext2, ext3, ext4 | PureDarwin's own | Read-write. Extents, 32 and 64-bit block numbers, metadata checksums, and a JBD2 journal with replay on mount. The default root filesystem |
| `apfs` | APFS | PureDarwin's own, on `libapfsrw` | Read-write on 4096-byte-block, unencrypted, single-volume containers. Experimental, not feature complete |
| `hfs`, `HFSEncodings` | HFS+ | Apple's. Closest release: hfs-556.100.11 | |
| `msdosfs` | FAT12, FAT16, FAT32 | Apple's. Closest release: msdosfs-411.0.5 | The EFI system partition |
| `cd9660` | ISO 9660 | Ported from xnu-1228 | x86_64 only |
| `PDLifs` | | PureDarwin's own | The kernel half of FSKit, as `fskitd` and FSKit extensions open it, without the LiveFS VFS |

Each of `ext4` and `apfs` has a companion kext, `Ext4FileSystemDriver` and
`ApfsFileSystemDriver`, that ties the filesystem to the storage stack.
`AppleFileSystemDriver` finds the volume whose UUID matches the boot UUID, so the kernel
can mount root. See [Boot Chain](../images/boot-chain.md).

### ext4

The ext4 driver was written for PureDarwin. A filesystem made by a stock `mkfs.ext4` mounts
read-write. Writes go through the journal first, so a journaled filesystem survives a hard
power-off in the middle of an operation.

The source is in `src/Kernel/Extensions/ext4`:

| File | What it does |
| --- | --- |
| `ext4_vfsops.c` | Mount, unmount and the kext entry |
| `ext4_vnops.c` | File and directory operations |
| `ext4_subr.c` | Inodes, extents and block allocation |
| `ext4_csum.c` | Metadata checksums (crc32c) and lazy group initialisation |
| `ext4_jbd.c` | The JBD2 journal: replay on mount, write-ahead commit |
| `ext4_xattr.c` | Extended attributes |

`ext4tool` and `ext4util` in `src/Userspace` are the user-space tools.

### APFS

`apfs.kext` uses `libapfsrw`, in `projects/libapfsrw`. It's a small APFS library written
against Apple's public APFS reference. The same `src/apfsrw.c` builds twice: inside the kext,
and as a user-space library for the image builder and the `apfsrw` tool. So the kernel and
the image builder share one write path, which is checked against `fsck_apfs`.

On your build computer you can look inside an APFS image with the `apfsrw` tool:

```
apfsrw info image.apfs
apfsrw ls image.apfs
apfsrw cat image.apfs /hello.txt
```

Encrypted containers and containers with more than one volume aren't supported.

## When a Disk Doesn't Show Up

1. Check that the controller has a driver:

   ```
   ioreg -r -c IOPCIDevice
   ```

   Find the controller by its class or ID, and check that a driver is attached below it.

2. Check that the disk got an `IOMedia` object:

   ```
   ioreg -r -c IOMedia
   ```

3. Check for device nodes:

   ```
   ls /dev/disk*
   ```

4. If the disk and its partitions are there but DiskArbitration ignores them, run
   `iomediacheck` with the disk's BSD name. It replays the checks `diskarbitrationd`
   makes on an `IOMedia` and reports which one fails. Without a name it checks `disk0`:

   ```
   iomediacheck disk1s2
   ```
