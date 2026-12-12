# TODO before 2026.12 goes live

This branch (`staging-docs`) holds the 2026.12 docs and both release blog posts as drafts. Clear
every item here before `main` is fast-forwarded to it. Delete this file in the same push.

## Release notes (`src/handbook/release-notes/2026.12.md`)

- [ ] Line 7: the exact release date.
- [x] Line ~121: the sha256 checksums, one line per file, from the signed `SHA256SUMS`. Filled from the build, the `puredarwin-sb` line is still to add.
- [x] The file names in the download table, if the final pinned commit differs from the one they
      were written for (the names carry the commit's date, time and short hash).

## "PureDarwin 2026.12: A Fresh Start" (`src/news/PureDarwin-2026-12-A-Fresh-Start.md`)

- [ ] The date: drafted as December 13th. Set it to the actual release day (`_News.md` and the
      byline line in the post).
- [ ] Line ~89: the Snapdragon X Elite status at publication.
- [ ] A cover image. Joe makes it from the release build, Kev adds Hexley in the bottom right.

## "How We Shipped PureDarwin 2026.12" (`src/news/How-We-Shipped-PureDarwin-2026-12.md`)

- [ ] The date: drafted as December 15th, planned for two days after the release, or the 15th.
- [ ] Line ~30: what made it in from the video, audio, codecs, JIT and XWayland work.
- [x] Line ~40: the exact pinned commit and build time.
- [ ] Line ~96: anything else that ran on arm64 in the release tests.
- [x] Line ~99: the release test results, with actual counts, failures and known limitations.
- [ ] Line ~106: the list of what moved to 2026.12.1.
- [ ] Joe's thanks mentions rebasing his loader work onto the cleanup: keep it only if that landed.
- [ ] A cover image, if wanted.

## Front page and site

- [ ] The download button and release links point at
      `https://github.com/PureDarwin/PureDarwin/releases/tag/v2026.12`, which returns 404 until the
      release is published. Check they work after `publish`.
- [ ] `cdn.lab004.dev/compat/` has content (the first `site.py` run after the release tests).
- [ ] The front page's Wine and XWayland wording matches what actually shipped on the `wayland`
      image.
