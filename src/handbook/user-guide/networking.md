# Networking

## Ethernet

Plug in a cable. The system asks the network for an address with DHCP, and the DNS
servers it gets go into `/var/run/resolv.conf` (`/etc/resolv.conf` points there, as on
macOS). There's nothing to set up.

To check the connection from Terminal:

```
netstat -in
netstat -rn
ping -c 3 example.com
```

`netstat -in` lists the interfaces and their addresses, and `netstat -rn` the routes,
including the default gateway. The desktop image has no `ifconfig`.

The **Network** pane in [Settings](settings.md) shows the Ethernet link under
**Ethernet**, or "No cable connected".

### A Fixed Address

If your network has no DHCP server, set the address by hand with `netsetup`. Give it the
interface, the address, the netmask, the gateway and, if you like, a DNS server:

```
sudo netsetup en0 192.168.1.50 255.255.255.0 192.168.1.1 192.168.1.1
```

Replace the addresses with your network's. The setting lasts until the next restart.

## Wi-Fi from the Menu Bar

Click the Wi-Fi icon in the menu bar. The menu shows:

* the Wi-Fi switch,
* the network you are joined to,
* **Known Networks** in range, the ones this computer remembers,
* **Other Networks** in range, while the scan runs "Looking for networks...",
* **Other Network...**, to join a network that doesn't broadcast its name,
* **Wi-Fi Settings...**, which opens the Network pane.

To join a network:

1. Click its name.
2. If it needs a password, a window asks for it. Tick **Show password** to check what you
   typed.
3. Leave **Remember this network** ticked if you want the computer to join it again by
   itself. Untick it for a network you use once.
4. Click **Join**. The icon spins while the computer joins.

If joining fails, the window tells you why:

| Message | What to do |
| --- | --- |
| Couldn't join. Check the password and try again. | The password is wrong. |
| The network wasn't found. Move closer and try again. | The network is out of range or its name is wrong. |
| The network didn't accept the connection. | The access point gave no answer in time. Try again. |
| Wi-Fi is turned off. | Turn Wi-Fi on first. |
| No Wi-Fi hardware was found. | PureDarwin has no driver for this computer's Wi-Fi, or there is none. |

The **Network** pane in Settings does the same, and shows the joined network's details:
IP address, security, channel, signal, the Wi-Fi address and the interface. It has
**Disconnect** and **Forget** buttons, and lists known networks whether in range or not.

## Wi-Fi from the Command Line

`wifiutil` does everything the menu does. Commands that change the connection need root,
so run them with `sudo`. A change made here shows in the menu bar and in Settings at
once.

```
wifiutil [-i interface] [-n] scan | info | join ssid [passphrase] | leave | known | forget ssid
         autojoin | band 2.4|5|any | off | on
```

### Look Around

```
sudo wifiutil scan
```

lists the networks in range, one per name with its strongest access point, strongest
first:

```
SSID                             BSSID             RSSI   CH  SECURITY
MyNetwork                        aa:bb:cc:dd:ee:ff  -48   36  WPA2  known
```

`known` at the end marks a network the computer remembers.

```
wifiutil info
```

shows the interface, whether Wi-Fi is on, its hardware address, its state, and, when
joined, the network's name, access point, channel and signal.

### Join and Leave

```
sudo wifiutil join MyNetwork 'my passphrase'
```

joins a network with a password and remembers it. Put the passphrase in single quotes
if it has spaces or symbols. Leave the passphrase out for an open network, or for a
network the computer already remembers:

```
sudo wifiutil join MyNetwork
```

`-n` joins without remembering the network:

```
sudo wifiutil -n join CafeNetwork 'cafe passphrase'
```

A passphrase typed on the command line stays in your shell history. Use the menu bar if
you'd rather it didn't.

```
sudo wifiutil leave
```

leaves the current network. After `leave` the computer doesn't join anything by itself
again until you join a network or restart.

### Remembered Networks

```
wifiutil known
sudo wifiutil forget MyNetwork
```

`known` lists the remembered networks, the most recently joined first. Open networks are
marked `(open)`. `forget` removes one.

### Power and Band

```
sudo wifiutil off
sudo wifiutil on
sudo wifiutil band 5
```

`band` limits the radio to 2.4 GHz (`2.4`), 5 GHz (`5`), or lets it use either (`any`).

`-i en1` picks the interface if the computer has more than one Wi-Fi interface. By
default `wifiutil` uses the first one.

## How Remembered Networks Work

When you join a network and remember it, the computer saves its name and the key derived
from the password, not the password itself, in

```
/Library/Preferences/SystemConfiguration/org.puredarwin.wifi.known
```

Only root can read this file. Don't copy it or post it anywhere: the saved key is
enough to join your network.

A launchd job, `org.puredarwin.wifi-autojoin`, runs `wifiutil autojoin` at startup and
then every 30 seconds. Each time it:

1. does nothing if Wi-Fi is off, already joined, a join is under way, or you left a
   network with `leave` or **Disconnect**,
2. otherwise scans, and joins the strongest network in range **that it remembers**.

**Only remembered networks are joined by themselves.** The computer never joins an
unknown network, open or not, without you asking. To stop it joining a network, forget
that network.

Errors from this job go to `/var/log/wifi-autojoin.log`.
