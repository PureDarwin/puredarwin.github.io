# How We Shipped PureDarwin 2026.12

December 15, 2026 - Jonathan McAvin ([Vali](https://github.com/Vali0004))

PureDarwin 2026.12 is out, and it's our first release in about eight years. This post is about
the part you don't see in the release notes: how it was built, signed and checked, and why
we spent so much of the last weeks on that instead of on features.

The goal of 2026.12 was a baseline: what PureDarwin's first release should be, and how we move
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

Our Hydra server builds every push, and its binary cache is public. That's great for testing
and bad for a release, because the images would be out before the announcement. So 2026.12 was
built locally, from one pinned commit on our private staging repository. The release files,
the signed tag and the draft GitHub release all stayed private until the release announcement
went up. Then one command pushed the tag and published the release.

The release was built from commit `24f00589e`, on December 12th, from 14:46 to 16:03 Eastern
time, on one machine. The `20261212.1945` in the file names is the commit's own time, in UTC.

## Signing With Firmware We Wrote Ourselves

Every release is signed: the git tag, `SHA256SUMS` (which lists every file), and the Secure
Boot loaders. The keys live on [pdkey](https://github.com/PureDarwin/pdkey), a USB signing key
built on the Raspberry Pi RP2350.

I could have used an existing HSM firmware, but I wanted something I understand all the way
down and that fits PureDarwin, so pdkey is ours. It is small on purpose. It holds two keys, an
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
PureDarwin loader is signed with our key. What it doesn't do yet is check the kernel and the
files the loader reads after that. So it lets PureDarwin boot where Secure Boot has to stay on,
but it isn't a security boundary yet. The docs say exactly that, because a Secure Boot image
that overstates what it protects is worse than none. A signed manifest that the loader checks
is planned.

## Testing Before Signing

Before signing, the release images went through our automated tests. They don't cover both
architectures the same way, so here is what ran where.

On x86_64:

* every app in our compatibility list installed and launched in a PureDarwin VM,
* every built-in app opened on the desktop and screenshotted,
* each image booted in a VM, and the Secure Boot image booted with our certificate and was refused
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
we don't have yet: SwiftUI, AppIntents, a VideoToolbox encoder, and JavaFX. Two of our own build
checks, `web-check` and `web-check-gl`, fail on a WebAssembly copy of Foundation that no image
uses. We shipped with that noted rather than rebuild and retest everything for it. The x86_64 app results are public on the
[compatibility site](https://cdn.lab004.dev/compat/), and it updates after every test run.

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

## AI-Assisted, With Someone Accountable

By AI-assisted I don't mean vibe-coded. None of PureDarwin was written on vibes: I still
review everything by hand, nothing lands that someone didn't design, read and test, and the
tooling can't push anything at all. Every push is mine.

We use AI assistance a lot more than we used to. On December 9th I said 60/40, meaning 60% by
hand and 40% AI-assisted, counting the commits up to then that involved AI in some way, and that
number overstates the AI share. None of those commits was written entirely by AI. I've also handed
more of the committing itself to the tooling,
so a commit counts as "involved AI" even when the change was mine or steered by me line by line.

The reason for that is the history, not the code. I used to land private work as one huge commit,
sometimes around 9,000 lines written over a month or two, which nobody could review or bisect. Now
the tooling splits work into one commit per component with a plain description of each, so the
history says what changed and why. That's better history, but it also means the count of commits
that touched AI says very little about who wrote what.

There's no single number that describes it, because it differs from commit to commit.
Historically, my commits have been somewhere between entirely by hand and about 70% by hand and
30% AI-assisted, and never past that. The push for this release is different. Release tooling,
infrastructure, docs and some new components, such as pdkey's firmware and the built-in browser,
were largely AI-written under
my design, review and testing. For those recent commits I can only give a rough ballpark, not a
figure I'd stand behind.

Most of the growth is in the work around the system rather than in its core: builds, test runs,
porting chores, release tooling and docs. Those are the repetitive parts, and handing them off is
what let a small team ship a release this size.

Across the project it varies by contributor, and I won't put a number on anyone else's work.
What doesn't vary is who is responsible. Every change still goes through review. The clean-room
rules apply to AI-assisted work exactly as they do to anyone else: no reading GPL sources or
Apple's closed SDK headers to write our own code. Where AI-assisted code touches an area GPL code
also covers, it has to show where it came from, such as public documentation, the hardware's own
behaviour or permissively licensed sources. If it can't, it goes. The rule above about evidence
applies most of all here. And signing, the keys and the final call on a release stay with a person.

I'm disclosing all of this because I'm not going to be dishonest about how PureDarwin was built.
It would have been easy to downplay our use of AI, deny it outright or simply never bring it up.
I'm not interested in doing that. I'd rather be criticised for telling the truth than praised for
something I misrepresented.

I understand that some people fundamentally disagree with the use of AI in software development,
and I don't expect everyone to agree with how I've handled it. Constructive criticism, security
audits and provenance concerns are welcome. If you want to help reduce our reliance on AI, I
welcome human-written contributions, too. Every pull request receives the same scrutiny,
regardless of how it was written.

I've spent over four years of my life working on PureDarwin because I didn't want to see this
project left for dead. I've spent countless hours stressing over things and trying to get them
right, and I simply can't do everything myself. There's only a small team behind PureDarwin. This
is how we shipped 2026.12, and I'm not going to pretend otherwise.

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
account and has traded a lot of email with me, Kevin gave us access to the Discord, and Tyson has
been someone I talk with often, about PureDarwin and plenty else.

## Thanks

Two people carried most of the work on staging with me, and this release wouldn't exist without
them.

**Tristan Ross** ([RossComputerGuy](https://github.com/RossComputerGuy)) did the compatibility
work that got Steam drawing its sign-in window and Electron apps running with it. That reached
into AppKit, Foundation, CoreServices, SystemConfiguration and libSystem, and brought Metal and
WindowServer work, OpenAL Soft with a CoreAudio backend, and a lot of the Nix packaging the
release is built with. Thank you for all of it, I appreciate your time and effort.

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

2026.12.1 is next, with fixes for what 2026.12 left open, and 2027.1 is likely to be the
usability and accessibility release, along with native Ladybird and Firefox ports. Like everything else here,
they ship when they work.
