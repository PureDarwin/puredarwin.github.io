# Frameworks and Compatibility

PureDarwin aims to run unmodified macOS programs. A program built for macOS links
against Apple's frameworks by path, such as
`/System/Library/Frameworks/AppKit.framework/Versions/C/AppKit`, and calls them by name.
For it to run, the same path has to exist on PureDarwin, and the names it calls have to be
there. This section explains where each of those frameworks comes from in our tree, what
it does, and how far along it is.

* [Cocoa: AppKit, Foundation and the Graphics Stack](frameworks/cocoa.md) covers AppKit,
  Foundation, CoreFoundation, CoreGraphics with Onyx2D, CoreText and QuartzCore.
* [Swift, SwiftUI and Combine](frameworks/swift.md) covers the Swift runtime, the
  overlays, swift-foundation, and our own SwiftUI and Combine.
* [Windows, Surfaces and Metal](frameworks/display.md) covers the window server, Argon,
  IOSurface, OpenGL, and the Metal path through `airjitd` and `mslc`.
* [The System Layer](frameworks/system.md) covers libSystem, dyld, objc4, XPC and
  launchd, and Security.
* [Known Programs and Stubs](frameworks/apps.md) lists the programs the tree shows
  running, and explains what a stub framework is.

## Where Frameworks Live

| Directory | What's in it |
| --- | --- |
| `src/Frameworks` | One directory per framework: AppKit, Foundation, CoreFoundation, CoreGraphics, Onyx2D, CoreText, QuartzCore, SwiftUI, Combine, WindowServer and about a hundred smaller ones |
| `src/Libraries` | The libraries under the frameworks: `libSystem`, `dyld` and `dyld4`, `objc4`, `XPC`, `Security`, `IOKit`, `CoreServices`, and the Swift pieces `SwiftOverlays`, `SwiftFoundation`, `SwiftFrameworks` and `SwiftSupplemental` |
| `src/Tools` | Daemons and tools that frameworks lean on, such as `airjitd` and `mslc` for Metal |
| `nix/pkgs/apple` | The Nix packages for the Swift runtime and the Swift modules |
| `nix/pkgs/gpu` | The Nix packages for the Metal frontend, `airjitd`, `mslc` and the GPU tests |

## Where the Code Came From

Most of the Objective-C frameworks didn't start in PureDarwin. The `NOTICE` file at the
top of the repository says where each one came from, and the `ORIGIN` file in a framework
directory says which commits we compared against. In short:

* **Cocotron**, by way of **ravynOS**, is the base of AppKit, CoreGraphics, Onyx2D,
  CoreText (only partly, most of CoreText is now ours) and CoreData. MIT.
* **ravynOS** also gave us QuartzCore.
* **NeoDarwin** gave Foundation its first small version, with `NSObject`, `NSZone` and the
  CoreFoundation start-up hook. Foundation is MPL-2.0. Most of it is now our own work.
* **CoreFoundation** is the open source CoreFoundation that Apple and the Swift project
  publish under the Apache License 2.0 with the Runtime Library Exception.
* **Apple's open source releases** give us libSystem, objc4, Security, dyld and much of
  the rest of the system layer. `NOTICE` names the closest Apple release for each
  directory.
* **SwiftUI and Combine** are PureDarwin's own, written from Apple's public documentation
  and observed behaviour.

We never read Apple's closed SDK headers or `.swiftinterface` files to write these. See
[Licensing](licensing.md) and [Contributing](contributing.md) for the rules.

## How Big Each Framework Is

Line counts are a rough guide to how complete a framework is. These are the lines of C,
Objective-C, C++ and Swift in each `src/Frameworks` directory on `main` at the time of
writing:

| Framework | Lines | | Framework | Lines |
| --- | --- | --- | --- | --- |
| CoreFoundation | about 106,000 | | QuartzCore | about 6,200 |
| AppKit | about 102,000 | | CoreGraphics | about 6,000 |
| Foundation | about 41,000 | | CoreText | about 5,600 |
| Onyx2D | about 41,000 | | Combine | about 4,900 |
| SwiftUI | about 10,400 | | AudioToolbox | about 3,900 |
| WindowServer | about 9,100 | | CoreData | about 3,700 |

To count them yourself in a checkout:

```
cd src/Frameworks
for d in */; do
  printf '%s ' "${d%/}"
  find "$d" -type f \( -name '*.c' -o -name '*.m' -o -name '*.mm' -o -name '*.cpp' -o -name '*.swift' \) \
    -exec cat {} + | wc -l
done | sort -k2 -n
```

Many of the frameworks at the top of that sorted list have fewer than a hundred lines.
Those are stubs. [Known Programs and Stubs](frameworks/apps.md) explains why they exist.
