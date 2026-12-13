# Releases

This page explains how PureDarwin is released: how often, what each kind of release
contains, and what the version numbers mean.

## Version Numbers

A release is named after the year and month it ships, as `YYYY.MM`. The first release
under this scheme is **PureDarwin 2026.12**.

| Kind | Example | What it is |
| --- | --- | --- |
| Monthly release | `2026.12`, `2027.1` | A new release, built from `main` |
| Maintenance release | `2026.12.1`, `2026.12.2`, ... | Mostly fixes on top of a monthly release |
| Emergency release | `2026.12.N` | A maintenance release made out of turn, for a critical fix |
| Unstable | no number | Whatever `main` is today, built by Hydra |

The month is written without a leading zero, so January 2027 is `2027.1`, not `2027.01`.

### How It Relates to Darwin and macOS

PureDarwin carries three numbers. They are set in one file, `nix/version.nix`:

```
{
  release = "2026.12";
  version = "26.5";
  build = "25F74";
}
```

* **release** is PureDarwin's own version, the one in this handbook, on the downloads and
  in the About window.
* **version** is the macOS version the system is compatible with. Programs that ask which
  system they run on get this number, so software that checks for macOS 26.5 keeps
  working.
* **build** is the macOS build that goes with that version.

The kernel reports its own Darwin version. For 2026.12 that is Darwin 25.5.0, the kernel
behind macOS 26.5.

You can see all of them on a running system:

```
$ sw_vers -productName
PureDarwin
$ sw_vers -productVersion
26.5
$ sw_vers -buildVersion
25F74
$ uname -r
25.5.0
$ grep -A1 ProductUserVisibleVersion /System/Library/CoreServices/SystemVersion.plist
	<key>ProductUserVisibleVersion</key>
	<string>2026.12</string>
```

`sw_vers` prints the macOS version on purpose. The PureDarwin release is in
`ProductUserVisibleVersion`, which the About window, Settings and the login window show.

Why a date and not Apple's number? If PureDarwin's version were Apple's, a release would
have to wait for Apple to publish the matching source, and nobody knows when that
happens. A date also leaves room for fixes, such as 2026.12.1, that have nothing to do
with Apple.

When PureDarwin moves to a newer Darwin, the next monthly release says so in its notes.
The release number keeps counting months either way.

## Kinds of Release

### Monthly Releases

A monthly release is built from `main` once a month. It pins a commit on `main`, and
cherry-picks whatever else makes sense onto it. The next one after 2026.12 is
2027.1. It contains everything that landed on `main` since the last one: new drivers,
framework work, new programs and fixes.

A monthly release is made only when the release images and their sources all build. In
the flake this is the `release-gate` job, which is green only when every release image
and the sources tarball are built.

### Maintenance Releases

Between monthly releases come maintenance releases, usually every 1 to 2 weeks, when there
are fixes to ship. They are numbered in order, 2026.12.1, then 2026.12.2 and so on, and
there is no set number of them. They are mostly fixes for bugs found in the monthly release,
and sometimes carry small features, such as work that just missed the monthly release.

Older releases get no backported fixes. There aren't enough maintainers to keep several
releases patched, so to get a fix, move to the newest release.

### Emergency Releases

An emergency release is a maintenance release made out of turn. It's for a critical
security fix, or for a regression bad enough that waiting for the next maintenance
release isn't reasonable, such as a system that no longer boots on common hardware. It
takes the next maintenance number.

### Unstable

Hydra, PureDarwin's build server at `hydra.lab004.dev`, builds every push to `main`. Its
newest builds are the unstable channel. They have the newest work and the newest bugs.
Use them to test a fix before it reaches a release, or to see whether a bug is already
fixed. Don't use them for a machine you depend on.

To get one, download it from Hydra. The newest successful build of each release target is
always at the same address:

```
https://hydra.lab004.dev/job/puredarwin/ci-hydra/release.<target>/latest/download/1
```

`download/1` is the image and `download/2` its `.sha256`. For example,
[`release.wayland`](https://hydra.lab004.dev/job/puredarwin/ci-hydra/release.wayland/latest/download/1)
is the desktop. The build's page,
[`release.wayland/latest`](https://hydra.lab004.dev/job/puredarwin/ci-hydra/release.wayland/latest),
shows the commit it was built from.

With Nix, you can build its release file from `main` instead. Hydra has already built it, so Nix
downloads it from Hydra's binary cache rather than building it:

```
nix build github:PureDarwin/PureDarwin#hydraJobs.release.wayland
```

The other targets work the same way, see the table under
[What a Release Contains](#what-a-release-contains). The file lands in `result/`, named like a
release file, with the commit it was built from.

Unstable builds are not signed. Pull requests are reviewed before they're merged, but an unstable
build doesn't go through what a full release does: the automated tests, and fuzzing of the
security-sensitive paths. A release signature means the maintainer ran all of that and stands behind
the release. So there's no `SHA256SUMS.sig` and no signed Secure Boot image for them, and
`allowed_signers` never vouches for one. If a file claims to be a signed release, check it as [How
Releases Are Signed](#how-releases-are-signed) describes. Hydra's binary cache still signs what it
serves with its own key, `hydra.lab004.dev-1`, so Nix checks that a download came from Hydra, but
that says where it came from, not that anyone reviewed it.

## What a Release Contains

Every release ships the same set of files.

**Fully installed disk images.** A release is not an installer. Each image is a complete
system, compressed with zstd. You write it to a disk or boot it in a virtual machine. The
file names follow one pattern:

```
puredarwin-<target>-<release>.<YYYYMMDD>.<HHMM>.<commit>-<arch>.img.zst
```

For example:

```
puredarwin-wayland-2026.12.20261118.0629.591d1f137-x86_64.img.zst
```

The date, time and commit are those of the commit the image was built from, so the same
commit always gives the same name, wherever it's built. A tree with uncommitted changes
gets `-dirty` after the commit, and is never a release.

**A checksum for each image**, in a file with the same name plus `.sha256`.

**`SHA256SUMS` and `SHA256SUMS.sig`.** One file listing every checksum of the release, and its
signature. See [How Releases Are Signed](#how-releases-are-signed).

**A Secure Boot image**, `puredarwin-sb-...`, for machines that keep Secure Boot on. See
[Secure Boot](images/secure-boot.md) for what it does and doesn't check.

**The sources tarball**, `puredarwin-<release>-sources.tar.zst`, with its own `.sha256`.
It holds the exact source and patches of every GPL and LGPL component on all the release
images, each component once. A release doesn't go out without it.

**Release notes**, under [Release Notes](release-notes.md).

The release targets are:

| Target | Built from | Arch |
| --- | --- | --- |
| `full` | `image` | x86_64 |
| `minimal` | `image-minimal` | x86_64 |
| `wayland` | `image-wayland` | x86_64 |
| `nvidia-580` | `image-nvidia` | x86_64 |
| `arm64-virt-minimal` | `image-arm64-virt-minimal` | arm64 |
| `arm64-x13s` | `image-arm64-sc8280xp` | arm64 |

They are the `hydraJobs.release` jobs in `flake.nix`. A release is built from those jobs on a
maintainer's machine and kept private until it is announced, so nothing appears in a public
build cache early.

## How Releases Are Signed

Every release is signed with keys that live on hardware keys, never in a file:

* **The git tag and `SHA256SUMS`** are signed with a release signer's SSH key. The keys allowed
  to sign are in [`tools/release/allowed_signers`](https://github.com/PureDarwin/PureDarwin/blob/main/tools/release/allowed_signers).
* **The Secure Boot loaders** are signed with the key behind the certificate you enroll,
  `PUREDARWIN.cer`.

The maintainer signs with [pdkey](https://github.com/PureDarwin/pdkey), a small RP2350 signing
key PureDarwin wrote so every part of the chain can be audited. Other release signers may use a
YubiKey or a TPM. Either way you check a release the same way:

```
ssh-keygen -Y verify -n puredarwin-release -f allowed_signers -I release@puredarwin.org -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

The first command must print `Good "puredarwin-release" signature`. The release notes walk
through it step by step. For maintainers, `tools/release/README.md` describes how a release is
built and signed.

## Building a Release File Yourself

The release files are ordinary outputs of the flake, so you can build one locally:

```
nix build .#hydraJobs.release.wayland
ls result/
```

`result/` holds the `.img.zst`, its `.sha256` and a file called `name` with the release
name. To build the sources tarball, or check that a release would pass:

```
nix build .#hydraJobs.sources-tarball
nix build .#hydraJobs.release-gate
```

These are large builds. Read [Building](building.md) first.

## Which One to Use

* For a machine you want to use, take the newest maintenance release of the newest
  monthly release.
* To report a bug, say which release you used. If you can, check the unstable build too,
  because the bug may already be fixed.
* To work on PureDarwin, build from `main`. See [Getting Started](getting-started.md).
