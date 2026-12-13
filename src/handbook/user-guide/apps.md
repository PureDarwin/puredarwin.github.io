# Apps

## Apps That Come with the System

These are in the desktop image (`image-wayland`). All of them are PureDarwin's own.

| App | Where | What it does |
| --- | --- | --- |
| Finder | `/System/Library/CoreServices/Finder.app` | Files, folders, disks and the desktop. See [The Desktop](desktop.md#finder) |
| Settings | `/Applications/Settings.app` | See [Settings](settings.md) |
| Calculator | `/Applications/Calculator.app` | A calculator |
| Text Editor | `/Applications/Text Editor.app` | Plain text documents |
| Image Viewer | `/Applications/Image Viewer.app` | Shows pictures |
| Terminal | `/Applications/Utilities/Terminal.app` | The command line, with tabs |
| Activity | `/Applications/Utilities/Activity.app` | Processes, CPU cores and memory |
| Logs | `/Applications/Utilities/Logs.app` | The kernel log, `/var/log` and crash reports, followed live |
| Screenshot | `/Applications/Utilities/Screenshot.app` | Captures the screen or a part of it |
| Disks | `/Applications/Utilities/Disks.app` | Drives, partitions and volumes |
| System Information | `/Applications/Utilities/System Information.app` | The full hardware report |
| Archive Utility | `/System/Library/CoreServices/Applications/Archive Utility.app` | Expands zip, tar and xip archives |
| DiskImageMounter | `/System/Library/CoreServices/DiskImageMounter.app` | Opens disk images |
| Installer | `/System/Library/CoreServices/Installer.app` | Installs `.pkg` packages |

The last three start by themselves when you open an archive, a disk image or a package.

PureDarwin's apps are not Apple's. Calculator, Text Editor and the rest have the names
and the habits of the macOS apps, but are written from scratch. TextEdit and Activity
Monitor, for example, are Text Editor and Activity here.

The install drive image (see [Image Flavours](../images/flavours.md)) also has **Install
PureDarwin**, which installs the system onto another disk.

### Terminal

Terminal runs your login shell, `zsh`. Its shortcuts:

| Keys | Action |
| --- | --- |
| Command-N | New Window |
| Command-T | New Tab |
| Command-W | Close Tab |
| Command-Shift-W | Close Window |
| Command-Shift-[, Command-Shift-] | Previous Tab, Next Tab |
| Command-C, Command-V | Copy, Paste |
| Command-K | Clear to Start (clears the scrollback) |
| Command-+, Command--, Command-0 | Bigger, Smaller, Default Size |
| Command-F | Enter Full Screen (doesn't work yet) |
| Command-Q | Quit Terminal |

### Logs

Logs shows the system's logs in one window, and adds new lines as they arrive. The
sidebar lists the kernel buffer, each file in `/var/log`, and crash reports. Warnings and
errors are highlighted. It's the easiest way to see what a service is doing. See
[Troubleshooting](troubleshooting.md).

## Installing Apps

An app is a folder whose name ends in `.app`. Installing one means putting it in
`/Applications`. Only root can change `/Applications`, so every way of installing asks
an administrator first.

### Copying an App

Drag the app onto Applications in Finder and give an administrator's name and password
when asked. See [Copying Apps into
/Applications](desktop.md#copying-apps-into-applications).

From Terminal:

```
sudo cp -R MyApp.app /Applications/
```

### Disk Images (.dmg)

Double-click a `.dmg` file. DiskImageMounter attaches it and opens its volume in a
Finder window. Drag the app from there onto Applications. Eject the volume when you're
done (Command-E in Finder).

From Terminal, `hdiutil` does the same:

```
hdiutil attach MyApp.dmg
hdiutil info
hdiutil detach /Volumes/MyApp
```

`hdiutil attach` prints the device and the mount point. `-readwrite` attaches the image
for writing, and `-nomount` attaches it without mounting.

### Archives (.zip, .tar, .xip)

Double-click the archive. Archive Utility expands it next to itself. If the name is
taken, it adds a number: "MyApp 2".

`.xip` is Apple's signed archive format. From Terminal:

```
xip --check MyApp.xip
xip --expand MyApp.xip
```

`--check` checks the archive's signature and its certificate chain to Apple's root
certificate. `--expand` expands into the current folder, and refuses an archive whose
signature isn't valid unless you add `--no-verify`. Run it in `/Applications` and it
asks for an administrator and expands through the install helper:

```
cd /Applications
xip --expand ~/Downloads/MyApp.xip
```

`--progress` shows how far it has got. The signature check doesn't look at expiry dates
or revocation.

### Packages (.pkg)

Double-click a `.pkg`. Installer opens and installs it. From Terminal:

```
sudo installer -pkg MyPackage.pkg -target /
pkgutil --pkgs
pkgutil --files com.example.mypackage
pkgutil --forget com.example.mypackage
```

`pkgutil --pkgs` lists installed packages, `--files` the files one installed. `--forget`
drops the record but leaves the files.

### Opening Files and Apps from Terminal

```
open /Applications/Calculator.app
open ~/Documents/notes.txt
open .
```

`open` opens an app, a file in its app, a folder in Finder, or a URL.

## Running Mac Apps

PureDarwin runs programs built for macOS on the same CPU type. An app built for Intel
Macs needs an x86_64 PureDarwin, and one built for Apple silicon needs an arm64
PureDarwin. A universal app runs on both.

Whether a given app works depends on the frameworks it uses. Many of macOS's frameworks
are present, some only in part, so a larger app may start and then fail, or not start at
all. When an app fails:

1. Run it from Terminal to see what it prints:
   ```
   /Applications/MyApp.app/Contents/MacOS/MyApp
   ```
2. Look for a crash report in `~/Library/Logs/DiagnosticReports`.
3. Report it, as below.

Xcode and other large Apple apps haven't been tested in this guide.

### Which Apps Work

The [compatibility site](https://cdn.lab004.dev/compat/) lists the apps we test automatically on each build, with
their status, a screenshot and the log of every run, plus which macOS frameworks PureDarwin
covers. Check it before you report an app, it may be known already.

### Reporting an App That Doesn't Work

App compatibility problems go to
[GitHub Issues](https://github.com/PureDarwin/PureDarwin/issues/new?labels=app-compat&template=app-compat.yml)
with the `app-compat` label. The link opens a form with the label already set. One issue
per app, please. Search the open `app-compat` issues first, someone may have reported it
already, and a comment there with your details helps just as much.

A good report has:

* **The app:** its name, version and where you got it (a download link is best).
* **The architecture:** Intel, Apple silicon or universal, and which PureDarwin you ran it on,
  x86_64 or arm64.
* **The release:** the PureDarwin version and the full image file name, and whether it ran in
  a virtual machine or on hardware.
* **What happens:** it doesn't start, it starts and crashes, or it runs but something is wrong.
  A screenshot helps for anything you can see.
* **What it printed** when run from Terminal, as text.
* **The crash report**, if there is one: the `.ips` file from
  `~/Library/Logs/DiagnosticReports`.

Apps that work are worth reporting too. Use the same form and say it works, so the list of
known-good apps grows.
