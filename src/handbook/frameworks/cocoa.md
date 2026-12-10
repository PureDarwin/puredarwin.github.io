# Cocoa: AppKit, Foundation and the Graphics Stack

These frameworks are what an ordinary Objective-C Mac program uses. They sit on top of each
other like this:

```
AppKit            windows, views, controls, menus, text, documents
  |
  +-- CoreText    fonts and text layout
  +-- QuartzCore  layers and animation
  +-- CoreGraphics  the public CG* API
  |     \-- Onyx2D  the renderer behind CoreGraphics
  |
Foundation        objects, strings, collections, run loops, files, URLs
  |
CoreFoundation    the C layer under Foundation
  |
objc4, libSystem
```

AppKit reaches the screen through the window server, which is covered in
[Windows, Surfaces and Metal](display.md).

## CoreFoundation

* **Where:** `src/Frameworks/CoreFoundation`
* **Source:** the open source CoreFoundation from Apple and the Swift project, Apache-2.0
  with the Runtime Library Exception.

CoreFoundation is the C library of basic types: `CFString`, `CFArray`, `CFDictionary`,
`CFRunLoop`, `CFURL`, `CFPreferences`, `CFBundle` and the rest. Foundation is built on it,
and many C programs use it directly. The directory keeps the upstream layout, one
`.subproj` directory per area, and builds with its own `CMakeLists.txt`.

Our changes are mostly about running real programs. The git history shows, for example,
URL, preferences, run loop and collection fixes made for Firefox.

## Foundation

* **Where:** `src/Frameworks/Foundation`
* **Source:** started from NeoDarwin's small Foundation, now mostly PureDarwin's own.
  MPL-2.0. `README.md` in the directory states the licence rules for new files.

Foundation is the Objective-C layer: `NSObject`, `NSString`, the collections, `NSRunLoop`,
`NSFileManager`, `NSURL`, `NSDate`, formatters, key-value coding, notifications, streams,
`NSUndoManager`, XML and the `NSXPCConnection` family. Each area has its own `.subproj`
directory, for example `String.subproj` or `RunLoop.subproj`.

Toll-free bridging works the way it does on macOS: an `NSString` and a `CFStringRef` are
the same object, and can be passed to either API.

## CoreGraphics and Onyx2D

* **Where:** `src/Frameworks/CoreGraphics` and `src/Frameworks/Onyx2D`
* **Source:** Cocotron through ravynOS, with our changes. MIT.

CoreGraphics is a thin layer. Its files, such as `CGContext.m` and `CGColorSpace.m`,
mostly hand each call to Onyx2D. Onyx2D does the work: paths, fills and strokes, images,
gradients and shadings, bitmap contexts, PDF contexts and font rendering.

Onyx2D draws on the CPU by default. It also has a GLES path in `O2Context_gles.m` and
`O2GLESDevice.m`, which draws `copyBits`, images and glyph runs on the GPU. Glyphs come
from FreeType through `O2Font_freetype.m`.

## CoreText

* **Where:** `src/Frameworks/CoreText`
* **Source:** mostly PureDarwin's own. The rest is from Cocotron through ravynOS. MIT.

CoreText covers fonts (`CTFont`, `CTFontDescriptor`, `CTFontCollection`,
`CTFontManager`) and text layout. AppKit's text system uses it, and so do programs that
lay out text themselves.

## QuartzCore

* **Where:** `src/Frameworks/QuartzCore`
* **Source:** ravynOS, with our changes.

QuartzCore provides `CALayer`, `CAAnimation` and its subclasses, `CATransaction` and
`CAMetalLayer`. `CAContext` exports a layer's contents as a surface, and `CALayerHost` shows
that surface as a Wayland subsurface where its view sits. That's how a layer drawn by one
process, or by the GPU, ends up in another program's window.

## AppKit

* **Where:** `src/Frameworks/AppKit`
* **Source:** Cocotron through ravynOS, with a lot of our own work. It's the second
  largest framework in the tree.

AppKit has the classes a Mac program expects: `NSApplication`, `NSWindow`, `NSView` and
the controls, menus, the text system, documents, pasteboard, drag and drop, and nib
loading (`nib.subproj`). Localised resources are in `en.lproj`, `de.lproj` and
`fr.lproj`.

AppKit doesn't draw windows on the screen itself. `NSApplication.m`, `NSWindow.m`,
`NSDisplay.m`, `NSPasteboard.m` and `NSDraggingManager.m` call the window server through
`WindowServer/rpc.h`. See [Windows, Surfaces and Metal](display.md).

The git history shows a lot of AppKit work driven by real programs: the classes and
behaviour the official Firefox build uses, TextKit 2 content storage and layout over
TextKit 1 for TextEdit, and the document calls TextEdit, Stickies and Grapher make.
Getting a program to link doesn't mean it works, so check
[Known Programs and Stubs](apps.md) before you assume one runs.

## Checking a Framework on a Running System

The frameworks are installed in `/System/Library/Frameworks`, as on macOS. To see which
frameworks a program links, run the in-tree `otool` on your build computer against the
program's binary:

```
otool -L SomeApp.app/Contents/MacOS/SomeApp
```

Every path in the output must exist on the PureDarwin system. Check each one with `ls`
on the running system. If one is missing, dyld stops
the program at launch and prints the path it couldn't find. If every framework is present
but a symbol is missing, dyld prints the symbol name instead. Either way, that name is
where to start: find the framework in `src/Frameworks` and add what's missing.
