# Settings

Settings is the app for changing how the system works. Open it from the Settings tile in
the Dock, or with **Settings...** in the system menu. Its file is
`/Applications/Settings.app`.

The first window lists the panes in four groups. Click one to open it. **Back** and the
"Settings" crumb in the toolbar take you back to the list. The search field at the top
right finds a setting by name.

Some panes change things only an administrator may change. Those ask for an
administrator's name and password when you make the change.

## You

### Appearance

* **Theme**: Light, Dark or Auto, and an accent colour. Dark mode is saved, but apps
  draw it only once their toolkit supports a dark appearance, so many apps stay light.
  To change more of the look, see [Themes](theming.md).
* **Wallpaper**: Sunset, Lagoon, Dusk or Graphite.
* **Dock**: its size, and **Magnify on hover**.

### Users & Groups

Your account, the other accounts and the groups. Here you change your password and
your picture, and, after **Unlock...**, add, delete and change other accounts. See
[Accounts](first-boot.md#accounts) for the details.

A picture can be one of the system's pictures, or a PNG, JPEG or TIFF file from your
`Pictures` or `Desktop` folder. It shows on the login screen.

## System

### Startup & Boot

**Boot arguments** are the options passed to the kernel at the next start. They are kept
in `boot-args.txt` on the EFI partition. Edit them and click **Save**. The line under
the field tells you whether the saved arguments match the running system or apply at
the next start.

Be careful here. Wrong boot arguments can stop the system from starting. If that happens, see
[Troubleshooting](troubleshooting.md#the-system-doesnt-start-after-changing-boot-arguments).

The pane also shows the startup disk and the firmware type.

### Services

The daemons launchd starts at boot, each with a switch. Turning one off writes
`Disabled` into its launchd job file. Changes apply after a restart. The desktop session
itself can't be turned off from here.

### Kernel Extensions

The kernel extensions on the system, their family, and whether a driver of theirs is
running. This pane only shows. It doesn't load or unload anything.

### Session

What runs the desktop: the compositor, the window server, the menu bar and the Dock, and
whether each is running.

* **Render with**: which GPU the compositor draws with: **Automatic**, **Software
  (llvmpipe)** or **Virtio GPU (virgl)** in a virtual machine, or a GPU found in the
  computer. The choice applies when the session restarts.
* **Restart Session** restarts the compositor. Open windows close, so save your work
  first.
* **Font smoothing**: grayscale, RGB subpixel or BGR subpixel antialiasing. It applies to
  apps opened from now on.

## Hardware

### Displays

The screen's resolution and refresh rate. The resolutions run from **Larger Text** (a lower
resolution) to **More Space** (a higher one). If the compositor doesn't accept the resolution, the
pane says so and nothing changes.

### Network

Wi-Fi and Ethernet. See [Networking](networking.md).

### Sound

The output device, the output volume and mute, and the input device. The same output
controls are in the sound menu of the menu bar.

Sound works on Intel HD Audio. AMD machines, and any other HD Audio controller that isn't
Intel's, have no sound yet. That's planned for 2026.12.1.

### Power

The battery's charge, if there is a battery. **Sleep after** always shows **Never** for now:
PureDarwin can't sleep yet. Laptop sleep is planned for 2027.1.

### Mouse & Keyboard

**Keyboard layout** chooses the layout for every app and for the compositor. The list
depends on the layouts installed, for example U.S., German and French.

## Region

### Date & Time

* **ISO 8601**: dates as 2026-10-10 and times as 14:05.
* **24-hour clock**.
* **Date in the menu bar**.

It also shows the time zone and the current time. The time zone can't be changed here
yet.

### About

The system's name, version and build, the kernel and its xnu version, the processor,
the memory and the graphics. **System Report...** opens System Information, and
**Licences...** shows the licences of the software in the system.
