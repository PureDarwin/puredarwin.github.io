# The Tools Behind a PureDarwin Release

December 18, 2026 - Jonathan McAvin ([Vali](https://github.com/Vali0004)) and PD-Team

![Every built-in app opened and screenshotted by appsweep on the 2026.12.1 release images](/img/news/2026/tools-behind-a-release/appsweep-collage-1.jpg)

A PureDarwin release is a handful of disk images and a signed checksum file. This post is about
everything behind them: the tools that build, test, sign and announce a release, and how you can
use the same tools yourself. Almost all of them live in the main repository or in this site's
repository, and none of them need anything only I have, apart from the signing key.

This is how I do it. Every maintainer on the PD-Team has their own setup and tools for the parts
they work on, and much of what's here was shaped by them.

## PureDarwin 2026.12.1

This post goes out with PureDarwin 2026.12.1. It started as a maintenance update and grew into a
mix of fixes and features, so it's a bigger update than a .1 usually is. The highlights:

* **Stability:** fixes for kernel hangs and panics found by using the system every day, a panic
  screen that shows what went wrong instead of freezing, and recovery when the GPU resets.
* **Hardware:** Realtek Wi-Fi (rtw88 and rtw89) that holds up under load, more Ethernet and
  NVMe controllers, audio on more AMD machines, and battery status.
* **Graphics:** multiple monitors and display modes, hardware video decoding, and a wallpaper
  pane in Settings.
* **Apps:** Ladybird is the new default browser, in place of the old built-in Web. More
  third-party apps run, including Alacritty and iTerm2, and command-line tools like `plutil`,
  `defaults` and `top` behave like they do on macOS.
* **Desktop:** selecting icons on the desktop by dragging is fast again, and Wi-Fi logs why a
  network couldn't be joined.

And the limitations, so nobody is surprised:

* Ladybird is new here and has rough edges. It can report that it quit unexpectedly on its first
  launch, and not every site works yet.
* On some AMD graphics setups, Finder draws its windows through a slower path to avoid a drawing
  glitch under the desktop selection. The real fix comes later.
* The arm64 virtual machine image shows nothing on screen after the firmware: use its serial
  console. Under KVM on some ARM hosts it can also panic after a few minutes. Both are known.
* Some Chromebook built-in keyboards can repeat or stick on Enter. We're looking into it.
* Apps can play audio but can't record it yet.
* App compatibility testing covers x86_64 only, so arm64 apps haven't had the same checks.

The full list is in the [2026.12.1 release notes](/handbook/release-notes/2026.12.html#2026121).

## One Command to Build Anything

Every part of PureDarwin, from the kernel to the desktop apps to the finished disk images, is a
Nix flake output. If you have Nix, you can build exactly what we ship:

```
nix build '.?submodules=1#image-wayland'
nix build '.?submodules=1#image-minimal'
nix build '.?submodules=1#image-arm64-virt-minimal'
```

The same goes for single pieces, for example `pd.x86_64.dock` or `pd.x86_64.ladybird`, which is
how I test a fix without rebuilding a whole image. Our Hydra builds `main` and serves a public
binary cache, so most of it comes down already built.

Nix also keeps us honest about licences. Every component carries its licence in its package
metadata, and the build collects them into each image and into the sources tarball that goes out
with a release. GPL and LGPL components have their source in that tarball by construction, not by
someone remembering to add it.

## Releases You Can Check

`tools/release/tag-release.sh` does the release itself, one step at a time: build every release
file at one commit, make a signed tag, open a private draft, sign the Secure Boot image, sign the
checksums, publish. Each step refuses to run if the one before it didn't happen, and the release
stays private until the announcement, so nothing shows up in a public cache early.

The release key lives on a signing stick running firmware I wrote. The signatures are plain
OpenSSH signatures, so you don't need any of our tools to check a download:

```
ssh-keygen -Y verify -n puredarwin-release -f allowed_signers -I release@puredarwin.org -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

`allowed_signers` is in the repository under `tools/release/` and on this site. The
[Releases](/handbook/releases.html) page has the details.

## Testing Before Signing

No release gets signed until its exact images pass the automated tests. The test run first
checks provenance: the images it boots must be byte for byte the ones inside the published
`.img.zst` files. Testing a rebuild that merely looks the same would prove nothing. Then:

* **compat-ci** (`tools/compat`) downloads real macOS apps, checks every symbol they import
  against what PureDarwin provides, then installs and launches each one in a PureDarwin VM and
  records what happened, with a screenshot. The results feed the public
  [compatibility site](https://cdn.lab004.dev/compat/).
* **appsweep** (`tools/appsweep`) boots an image, opens every built-in app in turn, screenshots
  it and builds a collage, and flags apps that show no window, burn CPU or crash. Given an older
  run as a baseline, it shows what changed.
* **Boot tests** start every image in QEMU, log in over the serial console and run a few checks,
  including that the Secure Boot image is refused without our certificate.

The rule for a release is simple: no regressions against the last one. Every run is compared with
the previous release's results, line by line.

The picture at the top of this post is one page of an appsweep run on the 2026.12.1 release images. Here is the other:

<a href="/img/news/2026/tools-behind-a-release/appsweep-collage-2.jpg" target="_blank">
    <img src="/img/news/2026/tools-behind-a-release/appsweep-collage-2_thumb.jpg" width="300" class="border mb-1" alt>
</a>

## Testing on Real Hardware

VMs only go so far. Graphics drivers, Wi-Fi and power management have to be tested on real
machines, so I keep a headless test bench: machines with their serial consoles wired up, GPUs
passed through to VMs, and an HDMI capture card so the test scripts can see the screen.

Two tools make a machine scriptable with nothing but a serial cable:

* **PDSerialHID** is a small kext that turns specially marked lines on the serial console into a
  keyboard and a pointer. `tools/pdserialhid/pdserialhid.py` drives it from the other end:
  `pdserialhid.py type hello key enter`, or `click 960 540 1920x1080`. A machine with no USB
  keyboard attached can be logged into and clicked through by a script.
* **pd-selftest** ships in the desktop images as `/usr/bin/pd-selftest`. It runs on the machine
  itself, checks the system, launches every installed app, and packs the results into one archive.

That last one is the tool I'd most like you to use. If PureDarwin runs on your hardware, run
`pd-selftest`, and attach the archive to an issue. Its records use the same format as
compat-ci's, so your machine's results can go straight into the same database. Every report like
that covers hardware I don't have.

## The Site and the News

This site has its own small tools too. **pdnews** creates news posts like this one: it writes the
page, adds it to the news index and the table of contents, and folds curly quotes and dashes
pasted from a word processor into plain ASCII. **pdimages** keeps the download list honest: it
hashes the files as they are actually served, so the checksums on the page match what you
download, not what a local build happened to produce.

## Use Them

None of this is special to PureDarwin's maintainers. If you're working on a driver, an app port or
a fix:

* build the one package you changed and test it before building an image,
* run appsweep with the last release as a baseline to catch regressions in the desktop,
* run compat-ci with `--only` on the app you care about,
* and run pd-selftest on your own hardware and send us the archive.

Each tool's usage is at the top of its source file, and the [Handbook](/handbook/) covers the
rest. If something in it doesn't work for you, that's a bug too, and I'd like to hear about it.
