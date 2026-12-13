# The System Layer

Every program on PureDarwin, Mac program or not, sits on the same few libraries:
libSystem for the C library and system calls, dyld to load it, objc4 for Objective-C, and
launchd and XPC to start it and let it talk to other processes. Security sits beside them
for certificates, keychains and authorization.

`NOTICE` at the top of the repository names the Apple release each of these directories is
closest to. Those versions are given below. A low match count in `NOTICE` means we've
changed a lot, not that the code came from somewhere else.

## libSystem

* **Where:** `src/Libraries/libSystem`
* **Installed as:** `/usr/lib/libSystem.B.dylib`, as on macOS.

| Directory | What it is | Closest Apple release |
| --- | --- | --- |
| `libc` | The C library | Libc-1439.141.1 |
| `libmalloc` | `malloc` and its zones | libmalloc-317.140.5 |
| `libplatform` | Low-level atomics, locks and string routines | libplatform-254.40.4 |
| `pthread` | POSIX threads | libpthread-454.80.2 |
| `libdispatch` | Grand Central Dispatch | libdispatch-1271.40.12 |
| `libsystem_kernel` | The system call wrappers | xnu-7195.121.3 |
| `libdyld` | The program-side dyld API | not determined |
| `stub` | `libSystem.B.dylib` itself, the umbrella that re-exports the rest | |

The user-space copy of corecrypto comes from the external corecrypto tree, an MPL-2.0 fork
of NeoDarwin's corecrypto.

## dyld

dyld is the dynamic linker. The kernel starts it first, and it loads the program and every
library the program links.

* **x86_64 and arm64** run dyld4, built from dyld-1335 by `src/Libraries/dyld4`, without
  a shared cache. Each library is loaded from its own file.
* **The other targets** run `src/Libraries/dyld`, which is NeoDarwin's dyld4linux. Its
  Apple base is closest to dyld-852.2.

Because there's no shared cache, every framework a program links must exist as a real file
on disk, at the path the program names. When one doesn't, dyld stops and prints the missing
path. This is the most common reason a Mac program fails to start, and the fix is almost
always in the framework, not in dyld.

## objc4

* **Where:** `src/Libraries/objc4`
* **Closest Apple release:** objc4-818.2

This is Apple's Objective-C runtime. Our main changes are for Swift and for building it
outside Xcode:

* On arm64 it uses the macOS arm64 `isa` layout, so the Swift runtime's `isa` mask finds the
  class.
* On x86_64 it keeps the tagged pointer bit checks from being optimised away by alignment
  assumptions.
* It takes its private headers from the open source projects in our own tree.

## launchd and XPC

* **Where:** `src/Libraries/XPC`

| Directory | What it is |
| --- | --- |
| `launchd` | PID 1, which starts and supervises every daemon. Closest Apple release: launchd-842.92.1, with much of it now ours |
| `launchctl` | The tool to load, unload and inspect launchd jobs |
| `libxpc` | The XPC library, from NextBSD (iXsystems). BSD-2-Clause |
| `libnv` | FreeBSD's name-value list library, which libxpc uses |
| `libinfo` | User, group and host lookups. Closest Apple release: Libinfo-542.40.3 |
| `notify` | Darwin's notification library. Closest Apple release: Libnotify-279.40.4 |
| `libignition` | The boot volume setup that PID 1 runs before it starts any job |
| `logd` | A small stand-in for Apple's `logd` |

Job files are ordinary launchd property lists in `/System/Library/LaunchDaemons` and
`/System/Library/LaunchAgents`. To see what's running, use:

```
launchctl list
```

`tests/xpcrole` holds a root XPC service, a client, and attack tests against it, with
`vmtest.sh` to run them in a virtual machine.

## Security

* **Where:** `src/Libraries/Security`
* **Closest Apple release:** Security-59754.120.12

This is Apple's Security framework: certificates and trust, keychains, code signing checks,
and the CDSA layer under them. Our changes are around it rather than in it:

* `Security.h` and `Authorization.h` are our own. Apple's `Security.h` pulls in the CDSA
  headers, and Apple's authorization library isn't in the tree.
* `compat` holds the small headers Security expects from closed components, such as the
  keybag and access-control headers.
* Security links OpenSSL's `libcrypto` and `libssl` privately, for TLS, CMS and PKCS#12.
  Programs never see OpenSSL symbols.
* The keychain daemons open an `AppleKeyStore` service. `PDKeyStore.kext` stands in for
  it.

`tests/security-cli/run.sh` exercises the `security` command line tool.
