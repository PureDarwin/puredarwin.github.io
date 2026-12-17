# How We Shipped PureDarwin 2026.12

December 16, 2026 - Jonathan McAvin ([Vali](https://github.com/Vali0004))

![Screenshots from the automated release tests of PureDarwin 2026.12: built-in apps and third-party apps
opened in a VM](/img/news/2026/news-cover-how-we-shipped-2026-12.jpg)

PureDarwin 2026.12 is out, and it's PureDarwin's first release in about eight years. This post is about
the part you don't see in the release notes: how it was built, signed and checked, and why
I spent so much of the last weeks on that instead of on features.

The goal of 2026.12 was a baseline: what PureDarwin's first release should be, and how I move
forward from it. It's still developer oriented, but a much more user-friendly machine. An everyday
user can probably use it, just not do as much as they should be able to yet.

## Why It Had to Be Right

The last time PureDarwin shipped something, the project was a different project. A first
release after that long only gets one chance to be trusted. If the images are broken, or the
download can't be verified, or a signing key leaks, nobody cares how good the code under it
is. So the rule for 2026.12 was simple: it ships when it works, not when a date says so.

## Freezing the Tree

For the last stretch, `main` was hard frozen. Only release blockers went in, plus fixes small
enough to check at a glance. Two examples:

* SuperTuxKart on the X13s ran out of file descriptors, with around 150 font files open. The
  cause was in Onyx2D: every font size opened its own copy of the font file. The fix, one shared
  font object per name, went in because a game shouldn't need `ulimit -n` to start.
* `coreaudiod` woke up one audio period before its deadline, so a late wakeup played as a short
  gap of silence. Three periods of slack fixed it for every app, not just the browser.

Bigger work, like video playback in the browser and JavaScriptCore's JIT, stayed on branches.
If it genuinely worked in time, it would ship. Neither was ready, so both are still on their
branches, and that's fine.

## Built Where Nobody Could See It

My Hydra server builds every push, and its binary cache is public. That's great for testing
and bad for a release, because the images would be out before the announcement. So 2026.12 was
built locally, from one pinned commit on my private staging repository. The release files,
the signed tag and the draft GitHub release all stayed private until the release announcement
went up. Then one command pushed the tag and published the release.

The release was built from commit `24f00589e`, on December 12th, from 14:46 to 16:03 Eastern
time, on one machine. The `20261212.1945` in the file names is the commit's own time, in UTC.

## Signing With Firmware I Wrote Myself

Every release is signed: the git tag, `SHA256SUMS` (which lists every file), and the Secure
Boot loaders. The keys live on [pdkey](https://github.com/PureDarwin/pdkey), a USB signing key
built on the Raspberry Pi RP2350.

I could have used an existing HSM firmware, but I wanted something I understand all the way
down and that fits PureDarwin, so pdkey is mine. It is small on purpose. It holds two keys, an
Ed25519 key for SSH signatures and an RSA-2048 key for Secure Boot, and it never gives them out.
The storage key sits in the chip's one-time-programmable memory, the stick wipes itself after
five wrong passphrases, and a counter burnt into OTP means restoring an old copy of its flash
buys no extra guesses. That last part assumes the chip's OTP protections hold. Someone with the
stick and the means to attack the chip physically is a different story, which matters most for the
A2 below. Secure boot on the chip itself means it only runs firmware I signed.

Two sticks hold the same keys: an A4 stepping as the primary and an older A2 as the backup,
since the A2 has known glitch attacks on its OTP. The release keys were made on an air-gapped
machine and imported into both sticks, and the temporary copies used for that were destroyed, so
the keys now exist only on the two sticks. Provisioning real hardware also turned up
things no simulator would have: a chip erratum on the A2 that blocks writing some lock rows
directly, and the A4's bootrom refusing to even read a lock it had just set. Both are written
down in pdkey's docs now.

To be clear about what that is worth: pdkey has had my own review and testing on real hardware,
not an independent security audit, and those aren't the same thing. That's exactly why it's
public. pdkey is MPL-2.0 or BSD-2-Clause, and I'd love for people to audit it. SECURITY.md says
how to report something privately.

## Secure Boot, Honestly

2026.12 has a Secure Boot image. It boots through a shim signed by Microsoft, and the
PureDarwin loader is signed with my key. What it doesn't do yet is check the kernel and the
files the loader reads after that. So it lets PureDarwin boot where Secure Boot has to stay on,
but it isn't a security boundary yet. The docs say exactly that, because a Secure Boot image
that overstates what it protects is worse than none. A signed manifest that the loader checks
is planned.

## Testing Before Signing

Before signing, the release images went through my automated tests. They don't cover both
architectures the same way, so here is what ran where.

On x86_64:

* every app in my compatibility list installed and launched in a PureDarwin VM,
* every built-in app opened on the desktop and screenshotted,
* each image booted in a VM, and the Secure Boot image booted with my certificate and was refused
  without it,
* the release's own fixes checked one by one.

On arm64:

* the QEMU image booted in a VM,
* the ThinkPad X13s image booted on the real machine, tested by hand.
* [Anything else that ran on arm64.]

App compatibility testing is x86_64 only for now, so an arm64 Mac app hasn't been through the
same checks. On x86_64, every image booted, the Secure Boot image refused to start unsigned and started with
Secure Boot off, pd-selftest passed with no failures and all 11 built-in apps launching, and 12
of the 16 apps in the compatibility test ran, the same as before. The four that don't need things
PureDarwin doesn't have yet: SwiftUI, AppIntents, a VideoToolbox encoder, and JavaFX. Two of my own build
checks, `web-check` and `web-check-gl`, fail on a WebAssembly copy of Foundation that no image
uses. I shipped with that noted rather than rebuild and retest everything for it. The x86_64 app results are public on the
[compatibility site](https://cdn.lab004.dev/compat/), and it updates after every test run.

Here is what that looks like. The app sweep opens every built-in app and takes a screenshot, and
the compatibility test does the same for third-party apps. These are from the run on the release
images:

<a href="/img/news/2026/how-we-shipped-2026-12/appsweep-collage-1.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/appsweep-collage-1_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/appsweep-collage-2.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/appsweep-collage-2_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-firefox.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-firefox_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-supertux.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-supertux_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-keepassxc.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-keepassxc_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-textmate.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-textmate_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-openttd.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-openttd_thumb.jpg" width="300" class="border mb-1" alt>
</a>
<a href="/img/news/2026/how-we-shipped-2026-12/compat-thonny.jpg" target="_blank">
    <img src="/img/news/2026/how-we-shipped-2026-12/compat-thonny_thumb.jpg" width="300" class="border mb-1" alt>
</a>

**A $40 bet that paid off.** In November, [operz](https://github.com/mamccollum) offered $40 to
move DTrace up the list. I'd put it near the bottom, since I'd never really needed it. Two days
before release, apps launched from the
Dock opened no window on real hardware. After an hour of chasing the GPU drivers, one DTrace script
found the cause in under a minute: every app the Dock started inherited hundreds of its open files
and hit the limit before drawing anything. Thanks, operz. You were right.

## What Didn't Make the Cut

The release had a date, and that date did its job: it stopped the scope from growing forever.
What it didn't do was decide whether unfinished work went in. Features that weren't done by the
freeze moved to a later release instead of being rushed to make it: video in the browser, the
JavaScript JIT, audio on AMD machines and fullscreen for apps among them. The
[tracker](https://puredarwin.org/tracker) has the full list.

The other half of that rule showed up two days before release. Testing Firefox on a laptop booted
from a USB stick, the whole desktop froze for up to a second at a time, mouse included, while
Firefox set up its profile. One app writing small files was stalling every other app on the same
disk, because the ext4 driver held its filesystem lock for the whole time a journal commit took to
reach the disk. That isn't a feature that can wait for the next release. A system that freezes when
one app is busy isn't releasable, so the release waited for the fix. The journal now commits on
its own thread, file lookups don't wait on writers at all, and on the same stick the worst stall
went from a third of a second to under a millisecond. The fix came with a crash test that throws
away and reorders unflushed disk writes at random, which the old code failed up to one time in
eight and the new code passes every time. A late showstopper isn't scope creep. It changes what
counts as releasable.

That's a rule I'll keep: a release has a deadline, the work inside it doesn't. When a date
matters more than the result, people and tools alike start cutting corners, with stubs that
pretend to work, failures nobody mentions, and shortcuts around licensing. Every piece of 2026.12
had to show it works, with screenshots, captured audio or measured numbers, and "it doesn't work
yet, here is where it stops" counted as a good report.

## How 2026.12 Went

A first release after eight years was always going to meet hardware and habits I hadn't tested
against. It did. In the days since, people have installed it on their own machines, recorded videos
of it and sent in what broke. Thank you, all of it helps. Here is an honest summary of what came
back.

The ones you'll most likely hit:

* On some Intel graphics, the menu bar is an empty strip after login, until you click in the top
  left corner. It's been reproduced on two machines, and the cause is still being narrowed down.
* In dark mode, text you type in Text Editor and in Lookout comes out black, and the old-style
  scroll bars stay light.
* A resolution picked in Settings didn't survive a reboot.
* On the arm64 images, `sudo` doesn't give you root, because the kernel was built without
  setuid support, and clang can compile but there's no linker to finish the job.
* Chrome 158 ran, Chrome 159 doesn't. Wine may have regressed since it was last tested, and the
  built-in browser was a late addition and it shows.
* The built-in browser, Web, can freeze at launch: no window, one core at full use. A toolbar
  update kept running forever, so the window never got drawn. That one is fixed in 2026.12.1.
* Booting from a USB stick is slow, and a busy app writing to it could make the whole desktop
  stutter.
* The MacPorts installer stops partway through.

Some of these are fixed already, and the rest are being worked on. The full list, with what's
fixed and where, is on the [tracker](https://puredarwin.org/tracker), which is a better count
than any number I could put here, because it keeps changing.

### Why I released anyway

None of the bugs above lose data, stop the system from booting, or break the trust the release
was built around: the images are signed, the downloads can be verified, and what the release
notes say works, works. That was the bar. A release isn't the point where a system has no bugs,
it's the point where it's solid enough to build on and honest about where it stops.

Holding 2026.12 back until it was perfect would have meant never shipping it. Most of the reports
above only exist because people could finally download something and try it on hardware I don't
own. That is worth more than another month of testing in VMs.

### The hotfix, and why it's late

The fixes above ship as a hotfix, 2026.12.1. It was meant to be out already, and it isn't, for a
few reasons. I lost power twice during the build and test runs, and each time that meant starting
the release builds and tests over from scratch. Every round of testing also turned up more bugs,
and each one raised the same question: ship now and follow up again, or fix it first.

In the end I decided the hotfix goes out once I feel I've ironed out everything covered in the news
posts and what community members have reported, not before. Putting out a hotfix that leaves half
of the known problems in place, and then another one a few days later, helps nobody. I'd rather
you install one update that fixes what you told me about.

### How I'll do better

* **More real hardware before a release.** My automated tests run in VMs, and several of these
  bugs only show up on real Intel graphics or a real USB stick. Release testing now includes
  machines from the community's hardware, not only mine.
* **Wider tests.** The release checklist now covers Wine, and arm64 gets the same basics x86_64
  does, such as `sudo` and building a program, instead of a boot test alone.
* **Fixes ship sooner.** That's what maintenance releases are for. 2026.12.1 carries the dark mode
  fixes, zero copy graphics and the other changes people asked for most, and it goes through the
  full release testing again before it's signed.
* **Reports go somewhere you can see.** Every report that's confirmed goes on the tracker, so you
  can check whether it's known and where it stands, instead of asking.

## How Releases Work From Now On

* A release every month, maintenance releases every one to two weeks as needed, and emergency
  releases when something can't wait.
* Releases are signed. Unstable builds of `main` are on Hydra as before, and they are not signed:
  pull requests are reviewed, but they don't get the full release testing.
* Only I add keys to the release signers list. The CI rejects changes to it from anyone else.

## The People Who Came Before

A project that sat quiet for this long still belongs to the people who built it. Over several
months I tracked down people from PureDarwin's earlier years, including Simon Peter (probonopd),
Ferdinand Klinzer (bart, hideout), Kevin Doyle (kevdoy) and Tyson Key (vmlemon), and made sure
their opinions were heard before decisions were made. Ferdinand handed over the project's Twitter
account and has traded a lot of email with me, Kevin gave me access to the Discord, and Tyson has
been someone I talk with often, about PureDarwin and plenty else.

## Thanks

Two people carried most of the work on staging with me, and this release wouldn't exist without
them.

**Tristan Ross** ([RossComputerGuy](https://github.com/RossComputerGuy)) did the compatibility
work that got Steam drawing its sign-in window and Electron apps running with it. That reached
into AppKit, Foundation, CoreServices, SystemConfiguration and libSystem, and brought Metal and
WindowServer work, OpenAL Soft with a CoreAudio backend, and a lot of the Nix packaging the
release is built with. Thank you for all of it, I appreciate your time and effort.

Since the release, Tristan has also brought PureDarwin up on the Snapdragon X Elite, on a Lenovo
Yoga Slim 7x. It has a board config, ramdisk and Argon desktop images, and all twelve cores boot.
That work is on `main` now, not in a release yet.

**Joseph Diragi** ([TheNightmanCodeth](https://github.com/TheNightmanCodeth)) made the ThinkPad X13s
one of this release's headline machines. He brought PureDarwin up on it, got Wi-Fi working, and
took the Adreno driver I first designed for the MSM8916 to the X13s's Adreno 690, with OpenGL
through freedreno and Vulkan through turnip. He has worked on xnu-loader too, and during the
release push he tested the X13s image on real hardware, wrote its booting instructions and rebased
his loader work onto the cleanup on short notice.

Beyond the code, Joe helped shape how the project is run, and he has been something of a mentor to
me: someone I can look to for help when I need it most. Thanks man, it means a lot. I know
you're busy and have a life. You've been a huge help, and I don't think this release would've
happened without
you and your help.

Others helped too, and their work is in the tree:

* [hariel1985](https://github.com/hariel1985) wrote PureDarwin's Bluetooth support: Bluetooth
  over USB, Bluetooth LE keyboards and mice on NimBLE, and the HID plumbing in IOKit that lets
  user space create input devices.
* [nyg](https://github.com/nyg) worked on the MacBook Pro and AMD graphics side, including a
  half-size mode for Retina panels and getting amdgpu to read its VBIOS.
* Luiz Ribeiro filled in missing libSystem pieces, such as the exception server routines and the
  ttyent functions.
* Jacky Mpoka cleaned up the build, improved `sw_vers` and fixed error handling in small tools.
* Chris Kearney contributed fixes too.
* [operz](https://github.com/mamccollum) funded DTrace, which found a release blocker in under a
  minute, as told above.

And thanks to everyone who installed 2026.12, recorded it, or sent in a bug report. A lot of what
2026.12.1 fixes, you found.

2026.12.1 is next, with fixes for what 2026.12 left open, and it goes through the same signing
and testing as 2026.12 did. 2027.1 is likely to be the
usability and accessibility release, along with native Ladybird and Firefox ports. Like everything else here,
they ship when they work.
