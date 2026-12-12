# Secure Boot

The `image-sb` image boots with Secure Boot turned on. It starts through a shim signed by
Microsoft's third-party UEFI CA. The shim then checks the PureDarwin loader against the
PureDarwin certificate, which you enroll once per machine. After that, the machine boots
signed PureDarwin images like any other operating system.

If you would rather turn Secure Boot off, the ordinary images work too. Nothing on this
page is needed in that case.

## What Secure Boot Checks Today

Read this before you rely on Secure Boot for security. In 2026.12 the chain stops at the loader:

* **Checked:** the shim (by your firmware, against Microsoft's CA) and the PureDarwin loader
  (by the shim, against the PureDarwin certificate you enroll).
* **Not checked yet:** everything the loader reads after that. The kernel, the ramdisk,
  `trustcache.bin`, `board.dtb` and `boot-args.txt` are loaded without a signature or hash check.

What that means in practice:

* Someone who can write to the EFI partition can replace the kernel or turn System Integrity
  Protection off with `csr-active-config` in `boot-args.txt`, and the machine still boots with
  Secure Boot showing as on.
* The loader also looks for `boot-args.txt` and the kernel on other disks. A USB stick with
  `EFI/BOOT/boot-args.txt` on it changes the kernel command line of the next boot.
* Holding **S** at power-on starts single-user mode, which is a root shell without a password.

So in 2026.12, Secure Boot lets PureDarwin boot on machines where Secure Boot has to stay on,
for example next to Windows, without turning it off. It does not yet protect the system from
someone with physical access or write access to the EFI partition.

The fix is planned, but not scheduled for a release yet: a list of the files' SHA-256 hashes,
signed with the same key as the loader and checked by the loader through the shim, and under
Secure Boot no lookups on other disks, no network fallback and no single-user key.

## What You Need

* A Secure Boot image: the `puredarwin-sb` download, or one you build yourself with
  `nix build .#image-sb` and your own key (see `nix/secureboot/no-key/README`). An image you
  build with your own key needs your certificate enrolled, not the PureDarwin one.
* Firmware that trusts Microsoft's third-party UEFI CA. Most PCs do by default, but some laptops
  ship with it turned off. The setting is usually called "Allow Microsoft 3rd Party UEFI CA" or
  similar, under the Secure Boot menu. Turn it on.
* A USB keyboard or the built-in keyboard. MokManager runs before any PureDarwin driver.

## Enroll the PureDarwin Certificate

You do this once. The certificate stays in the firmware's MOK list across reboots and
across new images.

1. Write the Secure Boot image to a USB stick, and run `sync` before you unplug it.
2. Boot from the stick with Secure Boot on.
3. The shim reports that it can't verify the loader, usually as `Verification failed: (0x1A)
   Security Violation`. That's expected on the first boot. Press Enter and MokManager opens.
4. Choose **Enroll key from disk**.
5. Pick the stick's EFI partition, then `EFI`, then `BOOT`, then `PUREDARWIN.cer`.
6. Choose **Continue**, then **Yes** to enroll it.
7. Choose **Reboot**.

From the next boot on, the shim accepts the loader and PureDarwin starts without stopping
in MokManager.

## What Is on the EFI Partition

| File | Role |
| --- | --- |
| `EFI/BOOT/BOOTX64.EFI` | The shim, signed by Microsoft |
| `EFI/BOOT/grubx64.efi` | The PureDarwin loader, signed with the PureDarwin key. The shim loads it by this name |
| `EFI/BOOT/mmx64.efi` | MokManager |
| `EFI/BOOT/PUREDARWIN.cer` | The certificate you enroll |
| `EFI/BOOT/BOOTIA32.EFI`, `grubia32.efi`, `mmia32.efi` | The same chain for 32-bit UEFI firmware |

The 32-bit chain uses Debian's signed shim, which is new and has had less testing than the
64-bit one.

## Removing the Certificate

From MokManager, choose **Delete MOK** and select the PureDarwin certificate. From Linux,
`mokutil --list-enrolled` shows it, and `mokutil --delete` with the certificate file removes
it on the next reboot.

## When It Does Not Work

**The Security Violation screen comes back after enrolling.** The certificate wasn't
enrolled. Repeat the steps and make sure to confirm with **Yes**. Some firmware also clears
the MOK list when Secure Boot settings are reset.

**The firmware refuses the stick before the shim runs.** The firmware doesn't trust
Microsoft's third-party CA. Turn on the setting described above, or turn Secure Boot off.

**It boots, then stops early.** That's no longer a Secure Boot problem. See
[What a Healthy Boot Looks Like](hardware.md#what-a-healthy-boot-looks-like).
