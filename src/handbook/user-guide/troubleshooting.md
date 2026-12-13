# Troubleshooting

This page is for things that go wrong while you use the system. For a system that
doesn't boot at all, see [Debugging](../debugging.md) and [What a Healthy Boot Looks
Like](../images/hardware.md#what-a-healthy-boot-looks-like).

## An App Crashes or Won't Start

1. Start it from Terminal, so you see what it prints. For an app in `/Applications`:
   ```
   "/Applications/Text Editor.app/Contents/MacOS/Text Editor"
   ```
2. Look for a crash report. Reports end in `.ips`:
   ```
   ls -t ~/Library/Logs/DiagnosticReports | head
   ```
   Reports for programs that run as root are in `/Library/Logs/DiagnosticReports`.
3. Open the Logs app and look at the kernel buffer and `argon.log` around the time of the
   crash.

## The Desktop Doesn't Come Back

If the screen stays empty after login, or the menu bar or Dock is missing:

1. Open **Settings > Session**. It shows whether the compositor, the menu bar and the
   Dock are running. **Restart Session** restarts the compositor, and open windows close.
2. If you have a console, a serial port or SSH, read the session's log:
   ```
   tail -100 /var/log/argon.log
   ```
3. If you changed **Render with** in the Session pane just before, the GPU you chose may
   not work. Choose **Automatic** or **Software (llvmpipe)** and restart the session.

## Wi-Fi Doesn't Join by Itself

* Check that the network is remembered: `wifiutil known`. Only remembered networks are
  joined automatically.
* If you left a network with **Disconnect** or `wifiutil leave`, auto-join waits until
  you join a network or restart.
* Check `/var/log/wifi-autojoin.log` for errors.
* If the password changed, forget the network and join it again:
  ```
  sudo wifiutil forget MyNetwork
  sudo wifiutil join MyNetwork 'new passphrase'
  ```

## The System Doesn't Start After Changing Boot Arguments

The boot arguments are in `\EFI\BOOT\boot-args.txt` on the EFI partition. Mount that
partition on another computer and fix or empty the file. Save it under its long name,
`boot-args.txt`. See [Boot Chain](../images/boot-chain.md#2-loader-work) for why that
matters.

## Kernel Panics

A panic is the kernel stopping because something went wrong that it can't recover from.
The screen or the serial console shows "panic" and a backtrace, and the computer stops.

### The Panic Log in PDPanicLog

On x86_64, when the kernel panics it saves the end of the panic log, up to 16 KiB, in an
EFI firmware variable named **PDPanicLog**, under PureDarwin's vendor GUID
`0f1e4b6a-7c3d-4e2f-9a5b-504450414e49`. It needs nothing but the firmware, so it works
even for panics early in boot, before any disk is mounted. On success the console shows:

```
panic log: 16384 bytes saved to EFI variable PDPanicLog
```

The variable survives a restart. The kernel's comment says the loader is meant to save
it as a file on the next boot, but no such code is in the tree yet, so today you read it
from another operating system. From Linux on the same computer:

```
sudo tail -c +5 /sys/firmware/efi/efivars/PDPanicLog-0f1e4b6a-7c3d-4e2f-9a5b-504450414e49 > panic.txt
```

The first 4 bytes Linux shows are the variable's attributes, which `tail -c +5` skips.
The rest is plain text. This hasn't been tested as a step-by-step recipe. If it fails,
check that the file exists with `ls /sys/firmware/efi/efivars | grep PDPanicLog`.

The kernel writes the variable only once per panic. It isn't written on arm64 boards.

### The Kernel Log on Disk

The last kernel messages before a panic or a hang are usually in
`/var/log/dmesg-boot.0.txt` or `/var/log/dmesg-boot.1.txt`. The saver writes them every
2 seconds, taking turns. After the crash, start PureDarwin again and read them, or mount
the root partition from another computer. On most images it's ext4, which Linux reads.

### A Serial Console

If you can, connect a serial console. It shows the whole panic, not only its end. See
[Getting Output](../images/hardware.md#getting-output).

## Collecting Logs for a Bug Report

Gather these:

```
sw_vers > report.txt
uname -a >> report.txt
dmesg > dmesg.txt
cp /var/log/argon.log .
```

Add whichever other `/var/log` file belongs to the part that failed, and the `.ips`
crash report if there is one.

Before you send anything, read it. Logs can hold your account name, host names,
network names and file paths. Remove what you don't want public. Never send:

* `/Library/Preferences/SystemConfiguration/org.puredarwin.wifi.known`, or anything from
  it. It holds the keys to your Wi-Fi networks.
* anything from `/var/db/dslocal`, `/var/db/fingerprintd` or `/etc/sudoers.d`.
* passwords or Wi-Fi passphrases, including commands copied from your shell history
  with a passphrase in them.

## Reporting a Bug

Report bugs as issues on [GitHub](https://github.com/PureDarwin/PureDarwin/issues), or
ask on [Discord](https://discord.gg/9kz8XXRRcT) first if you're not sure it's a bug.
Say:

* which image you used and where it came from (a download, or the commit you built),
* the machine, or the virtual machine and how you started it,
* what you did, what you expected and what happened instead,
* the logs and crash reports from above.

A short report with the exact steps is worth more than a long one without them. For a
problem with hardware, also see [Reporting a Hardware
Bug](../images/hardware.md#reporting-a-hardware-bug).
