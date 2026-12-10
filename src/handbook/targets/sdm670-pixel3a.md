# Google Pixel 3a (Snapdragon 670)

The Pixel 3a (`sargo`) and Pixel 3a XL (`bonito`) have a Qualcomm Snapdragon 670
(SDM670). PureDarwin RAM-boots them over fastboot and draws on the screen the bootloader
leaves on.

This port is in early bringup. It uses the SC8280XP kernel, which hardcodes nothing past
the arm architecture's own timer interrupt, with its own collection. No drivers specific
to the phone are in the tree yet.

## Building

```
nix build .#bootimg-arm64-sdm670-sargo     # Pixel 3a
nix build .#bootimg-arm64-sdm670-bonito    # Pixel 3a XL
```

Each one leaves an Android boot image, `result/puredarwin-sdm670-<board>.img`. Inside is
the generic xnu-loader as a gzipped Linux kernel image with the phone's device tree
appended, and a cpio initrd with the kernel collection, the boot arguments and the root
as `ramdisk.img.gz`. The device trees are built from the upstream Linux trees at build
time and are never kept in this tree.

The root on its own is `.#ramdisk-arm64-sdm670`, and the collection is
`.#kc.arm64.sdm670.release`.

## Booting

The boot image only runs from RAM. Nothing is written to the phone.

1. Unlock the bootloader. This wipes the phone.
2. Start the phone in fastboot mode (hold Volume Down while it powers on).
3. Boot the image:

   ```
   fastboot boot result/puredarwin-sdm670-sargo.img
   ```

The boot arguments are `-v debug=0x218 -nogzalloc_mode keepsyms=1 rd=md0
hid-legacy-shim=1`. Kernel output goes to the screen the bootloader left on.

We haven't written down how far it gets on the phone.
