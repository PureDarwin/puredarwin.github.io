# Networking

Every network driver hands its interface to `IONetworkingFamily`, Apple's network family
(closest release: IONetworkingFamily-151.40.1). It provides `IOEthernetController` and
`IOEthernetInterface`, and connects them to the BSD network stack in XNU. From there on,
`ifconfig`, DHCP and everything else work the same whatever the driver.

## Ethernet

| Kext | Source | Matches | Notes |
| --- | --- | --- | --- |
| `PDE1000` | PureDarwin's own, from Intel's public 8254x documentation | `8086:100f` | Aimed at QEMU's `e1000-82545em` |
| `PDFBSDem` | FreeBSD `em` and `igb` on fbsdkpi | Intel `100e`, `100f`, `1004`, `1019`, `1010`, `1011`, `10d3`, `150c`, `1533`, `10c9` | Intel gigabit |
| `PDFBSDigc` | FreeBSD `igc` on fbsdkpi | 16 Intel IDs, including `15f2`, `15f3`, `125b` to `125f` | Intel I225 and I226 2.5 gigabit |
| `PDFBSDix` | FreeBSD `ix` on fbsdkpi | 56 Intel IDs | Intel 82598, 82599, X540, X550 and E610 10 gigabit. In the auxiliary collection |
| `PDFBSDrge` | FreeBSD `rge` on fbsdkpi | Realtek `8125`, `8126`, `8127`, `3000`, `5000` | Realtek RTL8125, RTL8126 and RTL8127 |
| `PDRealtek8111` | PureDarwin's own, register layout from NetBSD's `re(4)` | Realtek `8168`, `8161`, `8136`, `8167`, `8169` | Realtek RTL8111, RTL8168 and RTL8411 gigabit |
| `PDFBSDawg` | FreeBSD `if_awg` on fbsdkpi | `allwinner,sun50i-h616-emac0`, `allwinner,sun50i-h616-emac`, `allwinner,sun50i-a64-emac` | The Allwinner EMAC. Only in the sun50i collection |
| `IOVirtIONet` | PureDarwin's own, from the VIRTIO 1.1 spec | `1af4:1041`, `1af4:1000` | QEMU's virtio-net |
| `PDHyperV` | PureDarwin's own | The Hyper-V network channel | For WSL2 and Hyper-V |
| `PDUSBNCM` | PureDarwin's own | USB CDC ECM and NCM | See [USB, Input, Bluetooth and Audio](usb.md) |

The full ID lists are in each kext's `Info.plist`.

On the sun50i boards, a launchd job runs DHCP on the EMAC at boot once the interface has a
name.

## Wi-Fi

Wi-Fi on PureDarwin follows Apple's design. Each Wi-Fi driver is an `IO80211Controller`
from `IO80211Family`, and user space talks to it with Apple's 802.11 requests,
`SIOCGA80211` and `SIOCSA80211`. That's the same interface whatever the driver.

Behind that interface there are two different 802.11 stacks. Which one a driver uses
depends on where the driver came from.

### OpenBSD net80211, Inside IO80211Family

* **Where:** `src/Kernel/Extensions/IO80211Family`
* **Licence:** ISC and BSD, see `LICENSE` there.

`IO80211Family` implements `IO80211Controller` and `IO80211Interface` the way Apple's
family does. The 802.11 protocol engine underneath is OpenBSD's net80211, in `net80211/`,
on a small compatibility layer (`compat/`, `pd80211_glue.c`). OpenBSD's net80211 does the
WPA handshake itself.

The one driver on this stack is:

| Kext | Source | Matches | Notes |
| --- | --- | --- | --- |
| `PDQwx` | OpenBSD `qwx(4)` | `17cb:1103` | Qualcomm WCN6855 (QCNFA765), 802.11ax. Firmware isn't built in. It loads from `/Library/Firmware/qwx` |

### FreeBSD net80211, Inside fbsdkpi

The FreeBSD and Linux Wi-Fi drivers bring FreeBSD's net80211, which is built into
`PDLinuxKPI` together with LinuxKPI. See [The fbsdkpi Layer](fbsdkpi.md). Their IOKit
class is still an `IO80211Controller`, so Apple's 802.11 requests reach them.
`PDFBSDWlan.cpp` answers those requests from the driver's net80211 station.

FreeBSD's net80211 has no built-in supplicant, so fbsdkpi carries one: `pd_wpa.c`, an
in-kernel WPA2-PSK supplicant that does the 4-way and group key handshakes. It supports
CCMP pairwise keys with the access point's group cipher. Enterprise (802.1X) networks
aren't supported.

| Kext | Source | Matches | Notes |
| --- | --- | --- | --- |
| `PDFBSDiwn` | FreeBSD `iwn` | 42 Intel IDs | Intel Wi-Fi Link 1000 to 6000 series. Firmware from linux-firmware in `/Library/Firmware` |
| `PDFBSDiwlwifi` | Linux `iwlwifi` through LinuxKPI | Any Intel device of PCI class `0x0280` | Newer Intel Wi-Fi |
| `PDFBSDrtw89` | Linux `rtw89` through LinuxKPI | Realtek `c852`, `b852` | Firmware from linux-firmware in `/Library/Firmware/rtw89` |
| `PDFBSDrtwn` | FreeBSD `rtwn` | 112 USB devices | Realtek RTL8188E, 8192C, 8192E, 8723B, 8812A and 8821A USB adapters |
| `PDFBSDrun` | FreeBSD `run` | 224 USB devices | Ralink RT2700 to RT5592 USB adapters |
| `PDFBSDwcn36xx` | Linux `wcn36xx` through LinuxKPI | `PDQcomWCNSS` | The Qualcomm WCNSS radio on the MSM8916. `PDQcomWCNSS` loads its firmware first |

The USB Wi-Fi drivers are in the auxiliary collection.

### wifiutil and pdwifi

* **Where:** `src/Userspace/wifiutil`

`pdwifi.c` is the user-space Wi-Fi library. It drives the radio, scans, joins networks and
remembers them, all through `SIOCGA80211` and `SIOCSA80211`. The command line tool
`wifiutil`, the Settings app, the menu bar and the Installer all use it. `PDWiFiUI.m` is
the shared AppKit interface for the desktop.

`wifiutil` takes these commands:

```
wifiutil scan                      list the networks in range
wifiutil info                      show the current link
wifiutil join MyNetwork            join an open network
wifiutil join MyNetwork passphrase join a WPA2 network
wifiutil leave                     disconnect
wifiutil known                     list remembered networks
wifiutil forget MyNetwork          forget a network
wifiutil autojoin                  join the strongest remembered network in range
wifiutil band 2.4                  use only 2.4 GHz (or 5, or any)
wifiutil off                       turn the radio off (or on)
```

Two options go before the command:

* `-i interface` picks the interface. Without it, `wifiutil` finds one.
* `-n` joins without remembering the network.

Wrong arguments print the usage and exit with status 2.

Remembered networks are kept in
`/Library/Preferences/SystemConfiguration/org.puredarwin.wifi.known`, one network per line:
the SSID, a tab, and the derived key in hex. The passphrase itself isn't stored. Only root
can read the file.

At boot, the launchd job `org.puredarwin.wifi-autojoin` runs `wifiutil autojoin`. It logs to
`/var/log/wifi-autojoin.log`. After you disconnect with `wifiutil leave`, autojoin waits
until the next join or restart, so it doesn't reconnect you straight away.

### When Wi-Fi Doesn't Work

1. Check that the driver attached:

   ```
   ioreg -r -c IO80211Controller
   ```

   If nothing is listed, find your card with `ioreg -r -c IOPCIDevice` and compare its ID
   with the tables above. For a USB adapter, check that the auxiliary collection loaded.

2. Check for firmware messages:

   ```
   dmesg | grep -i firmware
   ```

   A driver that can't find its firmware attaches but never brings the radio up. Check that
   the file it names is in `/Library/Firmware`.

3. Scan:

   ```
   wifiutil scan
   ```

   An empty list with the radio on usually means the radio isn't up yet. Wait a few seconds
   and try again.

4. Join, then check the link with `wifiutil info`. If the join reports a bad password,
   check the passphrase. If it times out, move closer to the access point or try
   `wifiutil band 2.4`.

5. If autojoin misbehaves, read `/var/log/wifi-autojoin.log`.
