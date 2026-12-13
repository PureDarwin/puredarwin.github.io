# Windows, Surfaces and Metal

This page follows a pixel from a program to the screen. It covers the window server,
Argon, IOSurface, OpenGL and Metal.

## The Window Server

On macOS, programs talk to a closed window server through the private SkyLight framework.
PureDarwin has no such server. Instead, `WindowServer.framework` in
`src/Frameworks/WindowServer` is a library inside each program. AppKit calls it through
`rpc.h`, and it talks to an ordinary display server on the program's behalf.

It has three backends:

| Backend | File | Talks to |
| --- | --- | --- |
| Wayland | `rpc_wayland.c` | A Wayland compositor, normally Argon |
| X11 | `rpc_x11.c` | An X server |
| Web | `rpc_web.c` | A web page, with a canvas per window and DOM input as events |

`rpc_select.c` picks the backend when the program starts:

1. If `PD_WINDOWSERVER` is set, `x11` means X11 and any other value means Wayland.
2. Otherwise, if `WAYLAND_DISPLAY` is set, Wayland wins.
3. Otherwise, if `DISPLAY` is set, X11 is used.
4. With neither, the program stays on Wayland.

So if a program opens no window, check those variables first:

```
echo "$PD_WINDOWSERVER $WAYLAND_DISPLAY $DISPLAY"
```

`src/Frameworks/SkyLight` holds a few of SkyLight's private calls that programs reach
directly. They answer with nothing to report.

## Argon

Argon is PureDarwin's desktop. `src/Userspace/argon-session/argon-session` starts it. The
script:

1. Moves itself into the user's GUI launchd domain through `/usr/libexec/gui-session`,
   so the user's LaunchAgents run.
2. Creates `$XDG_RUNTIME_DIR` (by default `/var/run/user/0`), because launchd empties
   `/var/run` at boot.
3. Reads `/etc/neuswc.env` and the user's GPU and compositing choices from
   `/Library/Preferences/org.puredarwin.argon.conf`.
4. Starts the compositor, `/bin/neuswc`.
5. Waits up to 60 seconds for the socket `wayland-0` to appear. If it doesn't, it prints
   `argon-session: timed out waiting for wayland-0` and exits.
6. Runs `loginwindow` when the system has local accounts, then the Dock, the menu bar and
   the first program, which is `Terminal.app` unless you name another.

The compositor is **neuswc**, a small Wayland compositor library in `src/ThirdParty/neuswc`
(a fork of swc, MIT). `src/Userspace/pdwm` is the window manager half of it. The Dock and
the menu bar are `src/Userspace/Dock` and `src/Userspace/MenuBar`.

Argon sets `XDG_CURRENT_DESKTOP=Argon`, which is how toolkits and tools tell which desktop
they're in.

## IOSurface

An IOSurface is a buffer of pixels that several processes, and the GPU, can share.

* `src/Frameworks/IOSurface` is the framework. `iosurfaced` hands out global surface IDs
  and answers `IOSurfaceLookup` across processes. A surface's ID retires when its creator
  goes away. `IOSurfaceGPU.c` connects surfaces to the GPU.
* `src/Kernel/Extensions/PDIOSurface` is the kernel side. It provides `IOSurfaceRoot`,
  which WindowServer clients look up by name and spin on until it exists. Its client
  interface was learned by watching what clients call, and unknown external methods
  succeed.

`src/Frameworks/IOSurface/tests` has small tests for shared surfaces, YUV surfaces,
dma-buf import and OpenGL use.

## OpenGL

* **Where:** `src/Frameworks/OpenGL`

`OpenGL.framework` provides CGL, Apple's OpenGL context API, on top of Mesa. It has two
backends. The GLX one needs an X server. The EGL one uses Mesa's surfaceless platform, so
it needs no window system at all. That suits CGL, whose contexts are always offscreen
pbuffers. `CGL_web.c` serves the web backend.

## Metal

Metal has more moving parts than the other frameworks, because there's no open source
Metal driver to start from. Here's the path a Metal program takes:

```
Metal program
  |
Metal.framework           Darling's Metal, fetched and patched
  |
indium-pd                 Indium's interface, put on the GPU by us
  |
  |   shader source? --> mtlcompilerd --> mslc --> AIR (a .metallib)
  |
airjitd                   runs the AIR: Vulkan first, then the CPU
  |
Vulkan driver, or the CPU
```

### Metal.framework

The Metal frontend is **Darling Metal**, by the Darling developers. The Nix build fetches
it at a pinned commit and applies `nix/pkgs/gpu/darling-metal-pd.patch`. It's MPL-2.0,
per file. Under it is **Indium** (0BSD), whose interface headers and tests are also
fetched. `nix/pkgs/gpu/metal-objc-pd.nix` builds the framework together with our MetalKit
(`CAMetalLayer` and `MTKView`). In an AppKit window, an `MTKView` presents into a Wayland
subsurface from the window server.

### airjitd

* **Where:** `src/Tools/airjitd`
* **Nix package:** `nix/pkgs/gpu/airjitd.nix`

`airjitd` is our own clean-room shader executor. It takes AIR, the LLVM bitcode inside a
`.metallib`, and runs it. It uses Vulkan whenever Vulkan comes up, a software Vulkan
included, and the CPU otherwise. The OpenGL backend runs only when forced with
`AIRJITD_OPENGL=1` or `AIRJITD_BACKEND=gl`, because it isn't on par with Vulkan yet in
correctness, features or speed. `AIRJITD_BACKEND=vk`, `gl` or `cpu` forces one backend. The
backends:

* **CPU.** LLVM compiles the AIR to native code, which runs once per element for compute,
  with a rasteriser (`raster.c`), blending (`blend.c`) and textures (`texture.c`) for
  drawing.
* **Vulkan.** `vulkan/vk.c` turns the work into Vulkan, with shaders converted from AIR to
  SPIR-V by the decoders shared with `air2spv`.
* **OpenGL.** `opengl/` turns the shaders into GLSL. Only when forced, see above.
* **WebGPU.** `webgpu/` goes from SPIR-V to WGSL. It's built for the WebAssembly build only,
  not on PureDarwin.

On PureDarwin, `airjitd` gets its work from the kernel. It opens the `PDShaderBridge`
service that `PDIOSurface` publishes. The bridge is kept apart from the Metal GPU clients on
purpose, so the daemon is never counted as one of them.

`src/Tools/pdmtl` is a small Metal-shaped C API over the same executor, for running
metallibs on Linux. It's useful for testing `airjitd` away from PureDarwin.

### mslc and mtlcompilerd

* **Where:** `src/Tools/mslc`

Programs can hand Metal shader source to `newLibraryWithSource:` at run time. `mslc`
compiles it. It builds ANGLE's Metal shader library, which Firefox uses for WebGL and its
compositor. It's made of a clang plugin for the Metal Shading Language
attributes, our own `metal_stdlib`, and `airify`, which writes the AIR entry functions,
metadata and intrinsics.

A sandboxed process may not be allowed to start a compiler. `mtlcompilerd` does it for
them: it runs `mslc` on request and keeps the metallibs it builds, one directory per `mslc`
build. The desktop images keep clang installed for this reason. Firefox's sandboxed GPU process
compiles its shaders this way.

### Trying Metal

The Wayland desktop images carry the Metal demos: `pdmtl` and the Indium tests
(`metal-pd`), `Metal.framework` (`metal-objc`) and builds of Apple's Metal sample code. The
Apple samples have their shaders compiled by `mslc`.

`metal-pd` runs a named demo, for example:

```
metal-pd cube
metal-pd cube --cpu
```

`--cpu` forces the CPU executor, and `--opengl` the OpenGL one, which isn't on par yet.
`--copy` and `--lavapipe` pick other paths. If the
Vulkan run looks wrong but `--cpu` looks right, the bug is in the Vulkan translation, not
in the shader. That split is what `vkreplay`, built with `air2spv`, is for: it replays a
captured `airjitd` job through the Vulkan executor and compares the result with the CPU
path.

How fast or complete any of this is on a given GPU hasn't been measured in a way we can
document yet.
