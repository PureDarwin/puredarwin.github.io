# Known Programs and Stubs

This page lists third-party programs the tree shows running or being worked on. A program
is only listed as running if the repository says so: the README, a test, or a commit. If a
program you care about isn't here, assume it hasn't been tested.

## Programs

| Program | State | Where that's recorded |
| --- | --- | --- |
| Firefox (the stock macOS build) | Runs unmodified since October 2026 | `README.md`. Commits such as "AppKit: the classes and behaviour the official Firefox build uses" |
| Wine | The command line works, built against our frameworks with `winemac.drv` and `winecoreaudio.drv`. arm64 builds exist in the virt Wayland image | Commits "Wine works and we have gnutls", "wine: winemac.drv and winecoreaudio.drv built against PD frameworks", "arm64 wine: wine in the virt wayland image" |
| TextEdit, Stickies, Grapher | AppKit gained the document and TextKit calls they make. Whether each one runs isn't recorded | Commits in `src/Frameworks/AppKit` |
| Steam, Electron | Compatibility work has been merged. Whether they run isn't recorded | Commit "Merge Tristan Ross's compatibility work for Steam and Electron" |
| Chrome, Discord | SafariServices has what they link against. Not yet tested beyond linking | Commit "SafariServices: what Chrome and Discord link against" |

PureDarwin's own programs, such as Finder, Terminal, TextEditor, Calculator, Settings,
the Dock and the menu bar, live in `src/Userspace` and are built with the system.

## Tests That Check Real Programs' Needs

Some tests exist only to check that what a real program imports is there and behaves.
They run at boot on the images that include them.

* `tests/frameworks-ff` covers the frameworks Firefox links: CoreGraphics drawing, fonts
  and glyphs, audio, HID, IOKit, JavaScriptCore and more. `run.sh` runs the whole set.
* `tests/appkit-ff` and `tests/cg-ff` cover the AppKit and CoreGraphics calls Firefox
  makes.

If a program that used to start stops starting, run these tests first. They're faster than
the program and they name the call that broke.

## Stub Frameworks

A program built on macOS links every framework it might use, even ones it never calls on
your machine. If one of them is missing, dyld refuses to start the program at all. So
PureDarwin carries many small frameworks that exist mainly to be found.

A stub does one of three things:

* **Nothing.** The framework only has to exist. `GLKit` is an example: its whole source is
  a comment saying nothing is exported yet.
* **Answers that mean "no".** `CloudKit` has containers that report no iCloud account,
  and databases that hold nothing. A program that checks before it uses iCloud then
  carries on without it.
* **The subset programs actually call.** For example `SkyLight` returns "nothing to
  report" for the private window server calls programs make directly.

In `src/Frameworks`, the frameworks with fewer than about a hundred lines of code are stubs
of one of these kinds. Among them are `GLKit`, `QTKit`, `SkyLight`, `CryptoTokenKit`,
`Cocoa` (which only gathers AppKit, Foundation and CoreData), `CallKit`, `PDFKit`, `AVKit`,
`WidgetKit`, `CloudKit`, `Contacts` and `CoreML`.

### Adding What a Program Needs

When a program fails to start because a framework or a symbol is missing:

1. Run `otool -L` on the program on your build computer, and check that every framework it
   lists exists on PureDarwin.
2. Start the program on PureDarwin from a terminal and read dyld's message. It names the
   missing framework or symbol.
3. Find the framework in `src/Frameworks` and add the missing name. Return the answer a
   Mac with nothing configured would give: no account, no devices, an empty list.
4. Rebuild and try again. Programs often need several rounds, one missing symbol at a time.

Write the code from Apple's public documentation and from watching what the program does.
Don't read Apple's SDK headers or `.swiftinterface` files to do it. See
[Contributing](../contributing.md).
