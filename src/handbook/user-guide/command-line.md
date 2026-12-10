# The Command Line

Open Terminal from the Dock, or choose **Terminal** in the system menu. On an image
without a desktop, the console gives you the same shell.

## Shells

Your login shell is `zsh`, as on macOS. `/bin/sh` is the other shell the system lists
in `/etc/shells`. The prompt shows your name, the computer's name and the current
folder:

```
user@puredarwin ~ %
```

The computer's name is `puredarwin`. zsh comes set up with completion (press Tab) and a
window title that follows the folder you're in. Your own settings go in `~/.zshrc`.

Useful commands to start with:

```
sw_vers              # the system's name, version and build
uname -a             # the kernel
ioreg -l | less      # the I/O Registry: every device and driver
ps aux               # running processes
dmesg                # the kernel's messages
fastfetch            # a summary of the system
nano notes.txt       # a simple text editor
```

## Root and sudo

Commands that change the system run as root through `sudo`:

```
sudo wifiutil on
```

Members of the `admin` group can use `sudo`. **On PureDarwin, sudo doesn't ask
administrators for a password.** The image sets it up that way in
`/etc/sudoers.d/admin`. Keep this in mind before you make someone an administrator. A
standard account can't use `sudo` at all.

The desktop asks differently. When Finder or Settings needs root, a dialog asks for an
administrator's name and password, and a system service checks it. The app that asked
never sees the password.

## launchd and launchctl

launchd is the first process the kernel starts. It starts every service on the system,
keeps the ones that should keep running alive, and restarts them when they stop. Each
service is a job, described by a property list:

| Folder | What's in it |
| --- | --- |
| `/System/Library/LaunchDaemons` | The system's own services, started at boot as root or a service account |
| `/System/Library/LaunchAgents` | The system's per-user agents |

`launchctl` talks to launchd. The common commands, the same as on macOS:

```
launchctl list                                   # jobs you can see, with PID and last exit status
sudo launchctl list                              # the system's jobs
sudo launchctl print system/org.puredarwin.wifi-autojoin   # everything about one job
sudo launchctl kickstart -k system/org.puredarwin.wifi-autojoin   # restart it
sudo launchctl blame system/org.puredarwin.wifi-autojoin   # why it's running
sudo launchctl disable system/org.puredarwin.wifi-autojoin # don't start it at boot
sudo launchctl enable system/org.puredarwin.wifi-autojoin
```

The name after `system/` is the job's `Label`, which is also its file name without
`.plist`. The older `launchctl load` and `launchctl unload` with a file path also work.

The **Services** pane in [Settings](settings.md#services) turns system jobs on and off
with switches. Its changes, like `disable`, apply at the next restart.

## Logs

Most services write to a file in `/var/log`. The ones you'll look at most:

| File | What writes it |
| --- | --- |
| `/var/log/dmesg-boot.0.txt`, `dmesg-boot.1.txt` | A copy of the kernel log, saved every 2 seconds |
| `/var/log/argon.log` | The desktop session |
| `/var/log/wifi-autojoin.log` | Wi-Fi auto-join |
| `/var/log/fingerprintd.log` | The fingerprint service |
| `/var/log/coreaudiod.log` | Sound |
| `/var/log/mdnsd.log` | Name lookups on the local network |
| `/var/log/crashreporterd.log` | The crash reporter |
| `/var/log/pdappinstall.log` | Apps copied into or removed from `/Applications` (root only) |

Not every file exists on every image; a log appears when its service first writes to it.

Read them with the Logs app, or from Terminal:

```
tail -f /var/log/argon.log
dmesg | tail -50
```

The two `dmesg-boot` files take turns, so after a hang or a power cut, one of them
holds the kernel log from a moment before. This saver can be turned off with the boot
argument `pdlogsave=0`, or by creating `/etc/no-dmesg-save`.

### Crash Reports

When a program crashes, the crash reporter writes a report ending in `.ips`, named after
the program and the time:

* for your own programs, in `~/Library/Logs/DiagnosticReports`,
* for root's programs, in `/Library/Logs/DiagnosticReports`.

## Where the System Keeps Things

PureDarwin keeps macOS's layout:

| Path | What's there |
| --- | --- |
| `/Applications` | Apps for everyone. Only root can change it |
| `/Applications/Utilities` | Terminal, Activity, Logs and other tools |
| `/System/Library/CoreServices` | Finder and the system's helper apps, `SystemVersion.plist` |
| `/System/Library/LaunchDaemons` | launchd jobs |
| `/Library/Preferences` | System-wide settings, such as `com.apple.loginwindow.plist` |
| `/Library/Preferences/SystemConfiguration` | Network settings and remembered Wi-Fi networks |
| `/Users/NAME` | Each person's home folder |
| `~/Library/Preferences` | Your own settings |
| `/var/db/dslocal/nodes/Default` | The account database |
| `/var/log` | Logs |
| `/etc` | Unix settings: `sudoers`, `shells`, `zshrc` |

Two things live outside the root disk, on the EFI partition: the boot loader and
`boot-args.txt`, the kernel's boot arguments. See [Boot Chain](../images/boot-chain.md).
