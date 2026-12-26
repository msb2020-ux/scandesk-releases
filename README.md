# ScanDesk Desktop - beta test program

ScanDesk Desktop replaces PaperPort in a small medical office: scan, print-to-ScanDesk, file, find, clean up, annotate and send documents. Everything stays on your PC; nothing is uploaded. Source code is private; this page holds the installers.

**Current version: 0.14.19** (released 2026-12-26)

## Install (Windows 10/11, 64-bit)

1. **Trust the publisher (once per PC):** download [ScanDesk-Trust-Publisher.zip](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Trust-Publisher.zip), extract it, double-click `1-Trust-ScanDesk-Publisher.cmd` and approve the administrator prompt. This tells Windows that installers signed by "Mark Brown, MD" are trusted; without it SmartScreen shows a warning you can click through.
2. **Install:** download [ScanDesk-Setup.msi](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Setup.msi) and run it (one administrator prompt). Tick "Start ScanDesk Desktop now" at the end.
3. **Updates come by themselves:** ScanDesk checks this page at every start and offers new versions (Help > Check for updates does it on demand). Each package is verified against its checksum and signature before it installs.

## Sending feedback

Help > Copy logs for support writes the logs (file names and actions only, never document contents) to the diagnostics folder set in Options; send that folder, or describe what you saw and the version from Help > About.

## Release notes

## 0.14.19 - No more Windows Security question after an update (2026-12-26)
One fix on top of 0.14.18, which came two days earlier; what 0.14.18 brought is in the section below.

- **ScanDesk no longer asks to be allowed through Windows Security after every update.** On a PC where Windows'
  Controlled folder access (ransomware protection) is on, ScanDesk said after each update that it was not on the
  list of allowed programs and asked for administrator approval, although the installer had put it on that list
  seconds before. Windows shows that list only to administrators; ScanDesk could not read it and took that for
  "blocked". It now goes by the installer's own record when it cannot read the list, and asks at a start only when
  it is certain that it is blocked.
- Where that question does still come (ScanDesk really is missing from the list), it now says what to do without
  an administrator password: choose No. *Help > Allow ScanDesk through Windows Security* does it later.
- *Help > Allow ScanDesk through Windows Security* says what it knows when the list cannot be read, and offers to
  add ScanDesk again.

526 automated tests pass.