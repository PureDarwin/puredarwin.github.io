# Darwin's History

Darwin wasn't always source only. In its early years Apple put out installable Darwin
releases, as CD images you could boot and install. The old
PureDarwin wiki still lists the Apple binaries that came on two of them,
`darwinx86-602.iso` for Darwin 6 and `darwinx86-801.iso` for Darwin 8 (see
[Binary Drivers](../archive/about/BinaryDrivers.md)). Darwin 8 was the last release
Apple shipped that way. From Darwin 9 on, the binary parts that weren't open source,
such as the ACPI platform driver and the EFI boot loader, were only posted as separate
"roots" on Mac OS Forge. Today Apple publishes
Darwin as source code only.

## OpenDarwin

OpenDarwin was a community project that built and distributed Darwin outside Apple. It
announced its shutdown on 25 July 2006, saying it had "failed to achieve its goals in 4 years of
operation" and had become "a mere hosting facility for Mac OS X related projects". It named the
availability of sources, interaction with Apple, the difficulty of building and tracking the
sources, and a lack of interest from the community
([announcement](https://web.archive.org/web/20250421061049/https://docs.huihoo.com/darwin/opendarwin/)).
PureDarwin wouldn't exist if it hadn't closed. There's no formal link between
the two, but people have long called PureDarwin its informal successor, and we still
benefit from work that started there (see the old [About](../archive/about/_About.md)
page).

## The First PureDarwin

Groundwork for PureDarwin started in 2006, led by Simon Peter (probonopd), and the project
was formally founded in 2007. It started out on Darwin 9 sources (see [PureDarwin
Core](../archive/developers/PureDarwin%20Core.md)), with
[DarwinBuild](../archive/developers/Using%20DarwinBuild/DarwinBuild.md) and
[MacPorts](../archive/developers/Using%20MacPorts/Using-MacPorts.md) as its main tools. In December
2008 we released PureDarwin Xmas, a developer preview that ran as a virtual machine, with X11 and
Window Maker on top of Darwin 9, and it got a warm welcome
([news](../archive/news/PureDarwin%20Xmas%20Developer%20Preview%20receives%20warm%20welcome.md)).

The first PureDarwin systems were minimal ones. PureDarwin nano booted Darwin 9 to a shell, and in
2008 it ran on the Voodoo xnu kernel, a build of Apple's kernel for more PC hardware.

![A Dell PC showing Welcome to PureDarwin nano next to a text-art Hexley, June 2008](/img/handbook/history/nano-dell-2008-06-03.jpg)

*PureDarwin nano on a Dell PC on 3 June 2008, the first machine Tyson Key booted Nano on. Photo by
Tyson Key (vmlemon), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), from
[Flickr](https://www.flickr.com/photos/vmlemon/2547964522/).*

![PureDarwin nano in VMware with uname showing the Voodoo kernel, October 2008](/img/handbook/history/nano-voodoo-2008-10-06.jpg)

*PureDarwin nano in VMware on 6 October 2008, on Darwin 9.5.0 with the Voodoo kernel. Screenshot
by Tyson Key (vmlemon), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), from
[Flickr](https://www.flickr.com/photos/vmlemon/2918383259/).*

![Darwin loading its kexts from HFS+ on a PC, photographed on 18 November 2008](/img/handbook/history/boot-2008-11-18.jpg)

*Darwin loading its kexts on real hardware on 18 November 2008, a month before Xmas. Photo by
Tyson Key (vmlemon).*

![The PureDarwin Xmas desktop with Window Maker in QEMU](/img/handbook/history/xmas-2008-qemu.jpg)

*PureDarwin Xmas in QEMU, with Window Maker and its dock. Screenshot by Tyson Key (vmlemon).*

[PureDarwin Nano](../archive/users/PureDarwin-Nano.md), a minimal Darwin 9 system that boots to a
shell, followed in December 2009
([news](../archive/news/PureDarwin%20Nano%2020091226%20available%20for%20download.md)). Aladin
Quet (wonknu) did much of the Darwin 9 work behind it: building Darwin 9 with DarwinBuild,
[purity patches](../archive/news/Purity%20patches%20for%20IOKitUser,%20launchd,%20objc4.md) that
removed closed dependencies from IOKitUser, launchd and objc4, and, with Stuart Crook, the
[Darwin Package Manager](../archive/developers/The%20Darwin%20Package%20Manager.md) proposal. Along the
way contributors such as Rafirafi replaced the remaining closed binaries of Darwin 9 with open ones,
including a new [generic platform
expert](../archive/news/Generic%20platform%20kext%20for%20PureDarwin.md)
([news](../archive/news/New%20PureDarwin%201.3%20beta%20release.md)).

All of that work is kept in the [Archive](../archive/_Archive.md), along with the
[old news posts](../archive/news/_News.md).

### How It Started, as probonopd Remembers It

In December 2026, nearly 20 years on, probonopd talked about the project's beginnings on IRC. This
is what they remember, so some details may not be exactly right.

* Their interest in Darwin started with Apple's move from PowerPC to Intel. At almost the same
  moment OpenDarwin shut down. They thought the timing was bad, because they expected Intel to bring
  more interest in Darwin, and they never learned whether Apple wanted it closed out of worry about
  Hackintoshes, which happened anyway.
* In the early days they documented more than they coded, and spent much of their time chasing Apple
  people to find the missing pieces: Kevin Van Vechten (kvv) and William Siegrist (wms), who tried
  to help, and bbraun, who told them again and again that PureDarwin was a waste of time.
* Jordan Hubbard, FreeBSD co-founder and then Apple's director of UNIX, told them not to waste their
  time on Darwin and to hack on FreeBSD instead.
* Darwin then had only a closed source platform expert kext. Comparing its strings with Intel's
  ACPI reference implementation for FreeBSD, they found the strings matched almost completely.

They later left Darwin for about ten years on Linux, and went on to found helloSystem, a desktop on
FreeBSD.

## Moving House

The early project lived on Google Code and a Google Sites wiki. A SourceForge project followed
at the end of 2009 and hosted prebuilt MacPorts packages for Darwin 9.

By 2012 probono was busy with work and had little time for the project, while the website, code
and mailing list were still in probono's name alone. In August Daniel Bethe and Tyson Key set out to
reboot PureDarwin. They posted a plan for an open leadership group, wrote to probono asking for
shared access, and, when no answer came, asked Google to hand over the sites. They didn't want a
fork, though newcomers kept suggesting one. Meanwhile Tyson got Xmas booting on current QEMU with
`-cpu core2duo`, and Daniel announced on the QEMU mailing list that "we're rebooting the PureDarwin
project" ([qemu-discuss](https://lists.gnu.org/archive/html/qemu-discuss/2012-08/msg00054.html)).
On 1 September probono came back, gave the newcomers access to the site, and joined the discussion.
By mid-September the group had agreed to update Darwin 9 in place, and in November rafirafi's
Darwin 9.8 image, with rebuilt binary roots and working networking, was announced as "the first
completely pure release of PureDarwin". Activity faded again during 2013.

In December 2014, with the Google Code repository idle since May, Tyson Key moved the code to a
new [GitHub organisation](https://github.com/PureDarwin), crediting Daniel Bethe's push for change.
When Google announced in March 2015 that Google Code would close, the old downloads, Xmas and Nano
among them, followed in July 2015 to
[LegacyDownloads](https://github.com/PureDarwin/LegacyDownloads/releases), and the wiki was
converted to Markdown. That wiki is the [Archive](../archive/_Archive.md) on this site.

Every move cost something. Problems with hosting providers, Google Code and Google Sites among
them, and a server at Hetzner, lost work more than once, and much of the project's early history
survives only in pieces. The state of things in July 2015 is set out in the very first GitHub
issue, [#1](https://github.com/PureDarwin/PureDarwin/issues/1). Adam Baxter (voltagex) asked
whether the project was dead, and Tyson Key (vmlemon) explained that it wasn't, but that it was
moving house for the second time after losing its Hetzner hosting, had no budget for build
machines, and was struggling to keep up with Darwin releases Apple published only in part. That
same month Adam asked Rackspace's open source hosting program for space for the 300 to 500 MB
images and a backup Git server, but the program wasn't taking new projects. Later
that month MacStadium agreed to sponsor a build machine for a year, up to $100 a month, in
return for a thank-you on the site.

If you have old PureDarwin files, mail, IRC logs or builds, please get in touch, we
are collecting what is left for an archive.

## Darwin 15 to 17

From 2016 the work moved to newer Darwin releases. Contributors published SDKs for Darwin 15.6,
16.4 and 17 built only from Apple's open source releases, guides and scripts for building XNU
on its own, and patched kexts for ATA, PS/2 and the platform expert. Between 2017 and 2020 the
organisation gathered PureDarwin versions of the core libraries: libSystem, dyld, libobjc,
libdispatch, CoreFoundation, PureFoundation, launchd and XPC, and more. William Kent (wjk)
upgraded DarwinBuild, and his later CMake build work is the groundwork today's build still
stands on.

On July 1, 2018, Cliff Sekel (InSaneDarwin) released the [PureDarwin 17.4 test
build](../news/PD17-4-released.md), a bootable Darwin 17 virtual machine for developers and the
first bootable PureDarwin in years. Cliff led the project from then on, kept it alive through the
quiet years, and pressed Apple directly to open source the pieces Darwin was missing. In November
2024 he and KevDoy set out [a new direction](../news/A-New-Direction.md) with a graphical desktop
as the goal. Cliff passed away in November 2025 ([Remembering Cliff
Sekel](../news/Remembering-Cliff-Sekel.md)).

## PureDarwin Today

The goal hasn't changed: make Darwin usable on its own. What has changed is how much is
missing. In 2026 the project picked up again with a new bootloader,
[xnu-loader](https://github.com/PureDarwin/xnu-loader), and a Nix build in place of DarwinBuild.
A Darwin 20.5 development image came first ([The Road to 20.5.0](../news/The-Road-to-20-5-0.md)),
then work moved to Apple's current XNU, and [PureDarwin
2026.12](../news/PureDarwin-2026-12-A-Fresh-Start.md), based on Darwin 25.5, shipped on December
13, 2026, the first release with a graphical desktop since Xmas. Today's PureDarwin is built from
Apple's current Darwin source, with our own drivers in place of the binaries Apple used to ship.
The [Credits](credits.md) page lists what we've built on along the way.

## Timeline

| Date | Event |
|---|---|
| 2006 | Groundwork for PureDarwin starts, led by Simon Peter (probonopd) |
| 2007 | PureDarwin is formally founded |
| 2008-12-26 | PureDarwin Xmas developer preview, Darwin 9 with X11 and Window Maker |
| 2009-12-26 | PureDarwin Nano, a minimal Darwin 9 system |
| 2009-12-28 | SourceForge project created, MacPorts packages for Darwin 9 follow |
| 2014-12-07 | PureDarwin repository created on GitHub |
| 2015-07-17 | Google Code downloads moved to GitHub LegacyDownloads |
| 2016-2018 | SDKs for Darwin 15.6, 16.4 and 17, XNU build guides, core libraries |
| 2018-07-01 | PureDarwin 17.4 test build, by Cliff Sekel |
| 2024-11-03 | A New Direction, by KevDoy and Cliff Sekel |
| 2025-11 | Cliff Sekel passes away |
| 2026-03 | xnu-loader, the new bootloader |
| 2026-10-17 | Darwin 20.5 development image tagged |
| 2026-12-13 | PureDarwin 2026.12, based on Darwin 25.5 |

## Further Reading

* The [Archive](../archive/_Archive.md), the old PureDarwin wiki as it was.
* Rob Braun's [history of Darwin and the projects around it](https://web.archive.org/web/20250526110943/http://www.synack.net/~bbraun/writing/oshistory.html).
