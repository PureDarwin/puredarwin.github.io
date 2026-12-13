# Swift, SwiftUI and Combine

Swift programs need three things on top of the Objective-C frameworks: the Swift runtime
and standard library, the Swift modules that wrap the C and Objective-C frameworks, and
the Swift-only frameworks such as SwiftUI and Combine. PureDarwin builds all three from
source. Everything Swift is installed under `/usr/lib/swift`, as on macOS.

## The Swift Runtime

* **Nix package:** `nix/pkgs/apple/swift-runtime.nix`
* **Version:** Swift 6.3.3, from the `swift-6.3.3-RELEASE` tag on swift.org.

The runtime is the standard library, Concurrency and the `Onone` support library, built
with Objective-C interop turned on, so Swift classes and Objective-C classes can work
together as they do on macOS. For that to work, our objc4 uses the macOS arm64 `isa`
layout, so that the mask the Swift runtime applies to an `isa` still finds the class.

The same package builds the Darwin-platform overlays and our Combine (see below), because
`libswiftDispatch`'s `DispatchQueue` scheduler needs Combine.

Three more packages complete the set:

| Package | What it builds |
| --- | --- |
| `swift-supplemental.nix` | Observation, Synchronization, `os`, and the string processing modules `_RegexParser`, `_StringProcessing` and `RegexBuilder` |
| `swift-foundation.nix` | swift-foundation: `FoundationEssentials` and the collections it uses |
| `swift-sysroot.nix` | The SDK the Swift builds compile against: our dylibs, the Foundation and CoreFoundation headers, and the clang modules `Darwin`, `Foundation`, `CoreFoundation`, `ObjectiveC` and `dispatch` |

The `os` module here is a single Swift module. There's no `os.log` submodule.

## The Overlays and Framework Modules

* **Where:** `src/Libraries/SwiftOverlays`, `src/Libraries/SwiftFoundation`,
  `src/Libraries/SwiftFrameworks`, `src/Libraries/SwiftSupplemental`

An overlay is a Swift library that sits on top of a C or Objective-C framework and makes it
feel like Swift. The pieces are:

* `SwiftOverlays` holds `build-overlay.sh`, which builds one overlay as
  `libswiftNAME.dylib` plus its module, and the module maps for Foundation and
  ObjectiveC.
* `SwiftFoundation` is the Swift Foundation overlay. It makes `Date`, `Data`, `URL` and
  `UUID` the value types of `NSDate`, `NSData`, `NSURL` and `NSUUID`, and re-exports
  `FoundationEssentials` and `CoreFoundation`.
* `SwiftFrameworks` makes AppKit, CoreGraphics, CoreText and QuartzCore importable from
  Swift. It generates their headers with accessor methods declared as properties, a clang
  module map for each, and the AppKit and CoreGraphics Swift modules.
  `nix/pkgs/apple/swift-frameworks.nix` builds it.
* `SwiftSupplemental` holds the `os` module and `propertize.py`, the script that turns
  accessor methods into properties.

## SwiftUI

* **Where:** `src/Frameworks/SwiftUI`
* **Source:** PureDarwin's own, "written from the public documentation and observed
  behaviour", as `SwiftUI.swift` says. APSL-2.0.

Our SwiftUI is a fresh implementation. It works like this:

* `Node.swift` holds the layout tree. Each node sizes itself for a proposed size, then
  places itself and records what to draw.
* `Host.swift` provides `NSHostingView`, which draws a view tree into an ordinary AppKit
  view. `App` and `WindowGroup` open AppKit windows for it.
* `State.swift`, `Storage.swift` and the environment files hold state and bindings.
* The rest are the views and modifiers: `Controls.swift`, `Text.swift`, `Shapes.swift`,
  `Navigation.swift`, `TabView.swift`, `Picker.swift`, `Gestures.swift`, `Canvas.swift`
  and so on.

So a SwiftUI program on PureDarwin is an AppKit program underneath, and draws through
CoreGraphics and Onyx2D.

Known limits, from the source:

* **Animations don't animate.** `Animation.swift` takes them in, and the change happens
  at once. `withAnimation` just runs its body.

## Combine

* **Where:** `src/Frameworks/Combine`
* **Source:** PureDarwin's own. APSL-2.0.

Combine has the publisher and subscriber protocols, demand and completion, subjects,
operators, schedulers, timing and sharing operators, and `async` support. It's split by
area: `Core.swift`, `Operators.swift`, `Subjects.swift`, `Scheduler.swift` and so on.

## Testing Swift

Two sets of test programs live in the tree:

* `src/Tests/Swift` holds small programs, one per file, for Foundation, Combine, KVO,
  locales, formatting, Markdown, process spawning, CryptoKit, AppIntents and an AppKit
  app.
* `src/Tests/SwiftUI` holds sample SwiftUI apps: a counter, a form, navigation, notes and
  a to-do list, among others.

Build them on the build computer:

```
nix build .#pd.x86_64.swiftTests
nix build .#pd.x86_64.swiftuiSamples
```

Each program ends up in `result/usr/local/bin`, named after its source file. Neither set is
part of any image by default, so copy the programs onto a running system to try them. The
SwiftUI samples need a desktop session to open their windows.
