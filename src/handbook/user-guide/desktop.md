# The Desktop

The desktop is made of a few separate programs: the compositor that puts windows on the
screen, the menu bar along the top, the Dock along the bottom, and Finder, which draws
the desktop icons and opens folder windows. They start together when you log in.

## The Keyboard

The Super key, the one with the Windows logo on most PC keyboards, is the **Command**
key. Where this guide writes Command-Q, press Super and Q. Alt is Option.

The compositor takes no keys for itself. Every shortcut belongs to the app whose window
is in front, so the shortcuts are the ones each app puts in its menus.

## The Menu Bar

From left to right the menu bar has:

* **The system menu**, at the far left. It holds **About PureDarwin**,
  **Settings...**, **Terminal**, **Sleep**, **Restart...**,
  **Shut Down...** and **Log Out** (named after your account). **Sleep** is greyed out:
  PureDarwin can't sleep yet.
* **The menus of the app in front.** The first one is named after the app and shown in
  bold, as on macOS. When you click another window, the menus change to its app's.
* **Status items** at the right: Wi-Fi, sound, search, and the clock.

### About PureDarwin

**About PureDarwin** in the system menu opens a small window with the system's version
and build, the kernel, the processor, the memory, the graphics, and the startup disk.
On x86 the processor line shows the CPU model. On arm boards it shows the chip's maker
and model and its core types, for example "2x Cortex-A76 + 6x Cortex-A55".

**More Info...** opens the full hardware report in System Information.

### Wi-Fi and Sound

Click the Wi-Fi icon to turn Wi-Fi on or off and join a network. See
[Networking](networking.md).

Click the speaker to set the volume and choose the output device. The speaker shows as
many waves as the level reaches, and is struck through when muted. More sound options
are in [Settings](settings.md#sound).

### Search

The icon just left of the clock opens **Lookout**, the search panel. Type part of a
name. It finds apps, folders in your home, and actions such as **New Terminal Window**
and **New Finder Window**. It also works as a calculator: type a sum such as
`12*(3+4)` and the answer shows as the top result. Press Return to copy it.

### The Clock

The **Date & Time** pane in Settings chooses a 24-hour clock, ISO 8601 dates, and
whether the date shows in the menu bar.

## The Dock

The Dock shows a fixed set of tiles, then any other app that is running, then the
Trash. Click a tile to open the app. Clicking the tile of an app that's already open doesn't
bring its window to the front yet, so click the window itself. The
fixed tiles are Files (Finder), Web, Calculator, Maps, Settings, Terminal, Text Editor,
Activity, Logs, Image Viewer, Screenshot and Disks.

The Web tile opens `/Applications/Web.app`, the built-in browser. The Maps tile opens
`/Applications/Maps.app`, which isn't built yet, so that tile does nothing.

The Dock's size and whether its icons grow under the pointer are set in
[Settings](settings.md#appearance).

## Finder

Finder shows your files. Open it from the Files tile in the Dock, or with
**New Finder Window** in Lookout.

The sidebar has your Home, Desktop, Documents, Downloads and Applications folders, and
the disks under Locations. Show or hide it with Command-Control-S.

### Shortcuts

| Keys | Action |
| --- | --- |
| Command-N | New Finder Window |
| Command-Shift-N | New Folder |
| Command-O | Open |
| Command-I | Get Info |
| Command-D | Duplicate |
| Command-Delete | Move to Trash |
| Command-Option-Delete | Delete Immediately |
| Command-E | Eject |
| Command-W | Close Window |
| Command-C, Command-V | Copy, Paste |
| Command-Option-V | Move Item Here (move what you copied) |
| Command-A | Select All |
| Command-[, Command-] | Back, Forward |
| Command-Up Arrow | Enclosing Folder |
| Command-Shift-H | Home |
| Command-Shift-D | Desktop |
| Command-Shift-O | Documents |
| Command-Option-L | Downloads |
| Command-Shift-A | Applications |
| Command-Shift-C | Computer |
| Command-Shift-Delete | Empty Trash |
| Command-M | Minimize |
| Command-Q | Quit Finder |

**Rename...**, **Make Alias** and **Put Back** (from the Trash) are in the menus without
a shortcut. The View menu switches between icons and a list.

### The Trash

**Move to Trash** keeps items in the Trash until you empty it, and **Put Back** returns
them where they came from. **Delete Immediately...** removes items for good after you
confirm. Items in `/Applications` can't go to the Trash. Finder deletes them for good,
after it asks for confirmation and an administrator's password.

### Desktop Icons

The desktop shows the files in your `Desktop` folder. Right-click the desktop for
**Change Desktop Background...**, **Clean Up** and **Sort By**. To choose whether disks
show on the desktop, open **Finder > Settings...** (Command-,) and tick the kinds you
want under "Show these items on the desktop": hard disks, external disks, removable
media and connected servers.

### Copying Apps into /Applications

`/Applications` belongs to root. You can't change it as yourself, even as an
administrator, so Finder asks for permission:

1. Drag an app into Applications, or paste it there.
2. A dialog asks for an administrator's name and password. Finder itself never sees
   the password. A separate system service shows the dialog and checks it.
3. A root helper copies the app in. A window with a progress bar shows while it copies.

The helper only copies `.app` bundles directly into `/Applications`, and only removes
them from there. It refuses bundles with links that point outside the bundle. The
copied app is owned by root with no setuid bits. A permission lasts a few minutes, so
several copies in a row ask once.

The helper writes one line for each job to `/var/log/pdappinstall.log`, which only root
can read.

## Windows

Apps draw their own window frames and title bars, as on macOS, and the compositor adds no
border of its own. Most apps have **Minimize** (Command-M) and **Zoom** in their
Window menu. The compositor starts with rounded, shadowed windows.

Full screen doesn't work yet, for the built-in apps or for others such as Firefox.

When you log in, a Terminal window opens by itself. That's on purpose in 2026.12, so there's
always a way in from the keyboard on machines where the mouse misbehaves. It goes away in
2027.1 at the latest.

To quit an app, use Command-Q or the Quit item in its app menu. An app that crashes or
is killed takes its menus with it.
