# USB, Input, Bluetooth and Audio

## USB Host Controllers

| Kext | Matches | Architectures | Notes |
| --- | --- | --- | --- |
| `IOUSBFamily` | | all | ravynOS's copy of Apple's USB family. Last Apple release: IOUSBFamily-630.4.5 |
| `AppleUSBEHCI`, `AppleUSBOHCI` | USB 2.0 and 1.1 controllers | x86_64, arm64 | Built from `IOUSBFamily` |
| `AppleUSBUHCI` | USB 1.1 UHCI controllers | x86_64 | Built from `IOUSBFamily` |
| `RavynXHCIPort` | Any xHCI controller (PCI class `0x0c0330`), `snps,dwc3`, `allwinner,sunxi-plat-dwc3`, and the Tegra210 XUSB host | x86_64, arm64 | From ravynOS, with our changes. Also has its own USB mass storage (bulk-only) driver, for booting from USB |
| `PDTegraXUSB` | `nvidia,tegra210-xhci`, `nvidia,tegra210-xusb` | arm64 | The Tegra210 XUSB partitions, clocks, pads and Falcon firmware. The xHCI itself is `RavynXHCIPort` |

`IOUSBFamily` also builds `IOUSBCompositeDriver` for devices with several interfaces,
`AppleUSBMergeNub`, `IOUSBHIDDriver` for USB keyboards and mice, and
`IOUSBMassStorageClass` for any interface of class 8.

### USB Device Mode

Some boards act as a USB device for a host computer, for example as a network adapter.
`PDGadgetFamily` is the framework for this. Its controller back ends are:

| Kext | Matches |
| --- | --- |
| `PDQcomUSB` | `qcom,ci-hdrc`, the MSM8916 ChipIdea controller |
| `PDTegraUSB` | `nvidia,tegra210-udc`, the Tegra210 ChipIdea controller |

### USB Class Drivers

| Kext | Matches | What it does |
| --- | --- | --- |
| `PDUSBNCM` | CDC ECM and NCM interfaces, plus ASIX AX88179A (`0b95:1790`), Realtek RTL8155, RTL8156 and RTL8156B (`0bda:8155`, `8156`, `815a`), NVIDIA Jetson RTL8153 (`0955:09ff`) and Linux gadget Ethernet (`0525:a4a2`) | USB Ethernet, from the USB-IF CDC 1.2, ECM 1.2 and NCM 1.0 specifications |
| `PDUSBAudio` | Interfaces of class 1 | USB Audio Class 1.0 output |
| `PDUSBVideo` | Interfaces of class 14 | USB Video Class cameras, from the UVC 1.5 specification |
| `PDUSBBluetooth` | Interfaces of class 224 | Bluetooth HCI over USB, handed to user space |
| `PDControlVault` | `0a5c:5801` | The command interface of a ControlVault fingerprint device, handed to `cvfpd` |
| `PDMS9133` | `345f:9133` | A USB to HDMI display adapter. See [Graphics](gpu.md) |

The USB Wi-Fi drivers are in [Networking](network.md).

## Input

| Kext | Matches | What it does |
| --- | --- | --- |
| `IOHIDFamily` | | Apple's HID stack, as ported by ravynOS. Every keyboard, mouse and touchpad ends up here |
| `ApplePS2Controller` | `ps2controller` | PS/2 keyboards and mice. x86_64 |
| `IOVirtIOInput` | virtio-input, `1af4:1052` | QEMU's virtio tablet, mouse and keyboard |
| `PDI2CFamily` | | The I2C framework |
| `PDDesignWareI2C` | ACPI `AMDI0010`, `AMDI0019`, `AMDI0510`, `INT33C2`, `INT33C3`, `INT3432`, `INT3433`, `80860F41`, `808622C1` | The DesignWare I2C controllers in Intel and AMD laptops. x86_64 |
| `PDQcomGeniI2C` | `qcom,geni-i2c` | The Qualcomm GENI I2C controller |
| `PDI2CHID` | `hid-over-i2c` | HID over I2C, the usual laptop touchpad connection |
| `PDSPIFamily` | | The SPI framework. x86_64 |
| `PDIntelLPSSSPI` | Intel `a129`, `a12a`, `9d29`, `9d2a` | Intel LPSS SPI controllers |
| `PDAppleSPITopcase` | ACPI `APP000D` | The SPI keyboard and trackpad in Intel MacBooks |
| `PDSerialHID` | | A keyboard and absolute pointer over the serial console, for boards with no USB input |

To see which input devices the system found:

```
ioreg -r -c IOHIDDevice
```

## Bluetooth

Bluetooth is split between a small kext and a user-space daemon:

```
Bluetooth USB adapter
  |
PDUSBBluetooth.kext      HCI over USB, through a user client
  |
pdbluetoothd             Apache NimBLE as the Bluetooth LE host
  |                      bonded HID devices become IOHIDUserDevices
btutil                   talks to pdbluetoothd over XPC
```

The Bluetooth host is **Apache NimBLE**, fetched by the Nix build at a pinned commit,
unmodified. It speaks Bluetooth LE. `pdbluetoothd` scans, pairs, and reconnects to bonded
HID devices whenever they advertise. Each connected keyboard or mouse becomes an
`IOHIDUserDevice`, so the rest of the system sees it as a normal HID device.

`btutil` is the command line tool:

```
btutil scan 10
btutil pair AA:BB:CC:DD:EE:FF
btutil pair AA:BB:CC:DD:EE:FF 123456
btutil list
btutil remove AA:BB:CC:DD:EE:FF
btutil status
```

`scan` takes the number of seconds to scan. `pair` takes a passkey when the device shows
one. Wrong arguments print the usage line and exit with status 64.

`tests/pdbluetoothd` holds the daemon's tests.

## Audio

```
program
  |
AudioToolbox, CoreAudio      AudioQueue, AudioUnit, the HAL client
  |
coreaudiod                   mixes every client into each output
  |
IOAudioFamily                Apple's audio family
  |
RavynHDAudio, PDUSBAudio     the hardware
```

| Kext | Matches | Notes |
| --- | --- | --- |
| `IOAudioFamily` | | Apple's audio family. Closest release: IOAudioFamily-700.2 |
| `RavynHDAudio` | Intel HD Audio `8086:2668`, ICH9 `8086:293e`, Gemini Lake `8086:3198` | From ravynOS. Playback only |
| `PDUSBAudio` | USB audio interfaces | USB Audio Class 1.0 output |

`IOAudioFamily` only lets a process with the `com.apple.private.audio.driver-host`
entitlement drive an audio engine. So programs never touch the hardware. `coreaudiod`
owns every output stream. Each client fills a shared ring, and one thread per engine mixes
the rings, one period at a time.

AudioToolbox's MIDI synthesiser plays a General MIDI SoundFont through TinySoundFont.

To test sound, play raw 16-bit little-endian 48 kHz stereo PCM with `pcmplay`:

```
pcmplay sound.pcm
some-command | pcmplay -
```

If nothing plays, check that the controller has a driver with
`ioreg -r -c IOAudioEngine`, then that `coreaudiod` is running with `launchctl list`.
Recording isn't supported by either driver.
