# Building

PureDarwin is built with Nix. Everything we make, from one library to a
bootable disk image, is an output of the Nix flake in the repository. The short version,
on a Linux computer:

```
nix build .#image-minimal
nix run .#vm
```

There are two layers. Nix decides what to build, with which compiler, and how the pieces fit into an
image. Under it, the Darwin sources are compiled with CMake. Apple ships these sources as Xcode
projects, which only build on a Mac, so they had to be moved to some other build system, and CMake
is the one chosen. Nix drives CMake, and running CMake by hand isn't supported.

Both layers use cross compilers we build ourselves, and an SDK we put together
from open source headers. Each of these has its own page:

* [The Nix Flake](building/flake.md) explains the outputs and how they are named.
* [The CMake Tree](building/cmake.md) explains what CMake does here, and why it's not
  an entry point of its own.
* [Host Tools and Toolchains](building/toolchains.md) explains the cross compilers, the
  Mach-O linker and the order they are built in.
* [The SDK](building/apple-sdk.md) explains how the build gets its headers without
  Apple's SDK.

## Two Things That Catch People Out

**Files you haven't added to git are invisible.** Nix reads the repository through git.
The build quietly uses the last state git knows about, so a change in a file you've
not added with `git add` seems to do nothing. Add your files before you build.

**Run CMake only through Nix.** The development shell from `nix develop` is for working
on one component at a time. Read
[The CMake Tree](building/cmake.md) before you reach for it.

## Using the Binary Cache

Hydra, PureDarwin's build server, builds every push to `main` and serves the results as a
Nix binary cache at `https://hydra.lab004.dev`. With the cache turned on, Nix downloads
whatever Hydra has already built instead of building it again. A first build that would
take hours can then take minutes.

To turn it on, add the cache and its public key to your Nix configuration as an extra
substituter. The current key is in the repository, in `.github/workflows/build.yml`,
on the `extra-trusted-public-keys` line. Copy it from there, so that you always have the
one the project uses:

```
extra-substituters = https://hydra.lab004.dev
extra-trusted-public-keys = <the key from .github/workflows/build.yml>
```

On NixOS these go in `nix.settings`. On other systems they go in `/etc/nix/nix.conf`,
and you restart the Nix daemon afterwards.

The cache only helps for a tree Hydra has built. If you build a commit that isn't on
`main`, or one with changes of your own, Nix builds what changed and everything that
depends on it.

## Building a Release

The release files are outputs of the flake like everything else, under `hydraJobs`. To
build the release file for the desktop image:

```
nix build .#hydraJobs.release.wayland
ls result/
```

You should see three files, for example:

```
name
puredarwin-wayland-2026.12.20261118.0629.591d1f137-x86_64.img.zst
puredarwin-wayland-2026.12.20261118.0629.591d1f137-x86_64.img.zst.sha256
```

The release targets are `full`, `minimal`, `wayland`, `nvidia-580`, `arm64-virt-minimal` and
`arm64-x13s`. Two more jobs go with them:

```
nix build .#hydraJobs.sources-tarball   # the GPL and LGPL sources of all release images
nix build .#hydraJobs.release-gate      # succeeds only when all of the above build
```

If the file name ends in `-dirty` after the commit, your tree has uncommitted changes.
Such a file is fine for testing, but it's never a release. Commit or stash your changes
and build again.

The release version is set in `nix/version.nix`. It's the only place to change it.
[Releases](releases.md) explains what the three numbers in it mean.

## When a Build Fails

* **A change has no effect.** The file isn't added to git. Run `git status`.
* **Nix says a file you just created doesn't exist.** Same cause. Run `git add` on it.
* **The build runs out of disk space.** A full image build needs 60 GB or more. Run
  `nix-collect-garbage` to remove old builds, and keep the `result` links you still
  want.
* **The build is killed, or the machine stops responding.** Some steps, such as LLVM and
  Mesa, use a lot of memory per job. Build with fewer jobs at once, for example
  `nix build .#image-minimal --max-jobs 2 --cores 8`.
* **Something fails deep inside a package you didn't touch.** Build that package alone,
  with its log, to see the real error:
  `nix build .#pd.x86_64.<name> -L`.

If you're stuck, ask on [Discord](https://discord.gg/9kz8XXRRcT) and include the last 50
lines of the log.
